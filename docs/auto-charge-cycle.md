# Auto Charge Cycle – battery-friendly charging automation

This optional extra for [ESP-FBot](https://github.com/Ylianst/ESP-FBot) keeps a power station that stays plugged into mains power cycling between two user-defined levels, instead of sitting at 100%. After a configurable number of cycles it does one full charge to 100%, then starts cycling again. Everything is done in YAML with standard ESPHome components. No changes to the component itself are needed.

It works by rewriting the device's own **Charge Max** (`threshold_charge`) setting. While charging, Charge Max is set to *Auto Max*. Once that level is reached, Charge Max is lowered to *Auto Min*, so the unit stops charging and the load runs from the battery. When the battery falls to Auto Min, the unit charges again.

```mermaid
flowchart TD
  A["<b>1. Charging</b><br/>Charge Max = Auto Max"]
  B["<b>2. Discharging</b><br/>Charge Max = Auto Min"]
  C{"Cycles completed<br/>= N ?"}
  D["<b>3. Full charge</b><br/>Charge Max = 100%"]

  A -->|"battery reaches Auto Max"| B
  B -->|"battery reaches Auto Min<br/>(cycle +1)"| C
  C -->|"No, or N = 0"| A
  C -->|"Yes"| D
  D -->|"battery reaches 99%<br/>(cycle counter reset)"| B
```

> [!NOTE]
> Tested on an **AFERIY P210 (3840 Wh)** with an ESP32-S3 (M5Stack AtomS3 Lite), ESP-IDF framework and `web_server` version 3. Other models that expose `threshold_charge` / `threshold_discharge` should behave the same way, but this has not been verified.

## Features

- On/off switch for the automation. When it is switched off, Charge Max goes back to Auto Max, so it isn't left at a low value.
- Auto Max, Auto Min and the number of cycles before a full charge can all be edited in the web UI or Home Assistant, and are kept after a reboot.
- Cycle and full-charge counters are kept after a reboot, and there is a reset button.
- A status text sensor, e.g. `Discharging to 30% (now 91%) - 0 done, no full charge` or `Discharging to 30% (now 64%) - cycle 2/5`.
- **Safety link:** Auto Min is always kept at least 5% above the device's **Discharge Min**, so the cycle never takes the battery down to the level where the unit shuts its outputs off.
- **Throttled writes:** Charge Max is written at most once every 65 s, and only when it needs to change.
- After a reboot or a settings change, the current phase (charging or discharging) is worked out from the current Charge Max value and the state of charge.
- All controls are shown together in their own web-UI group, *Auto Charge Cycle*.

## Web UI

This is how the *Auto Charge Cycle* group looks on the ESPHome web server (v3, dark theme):

![Auto Charge Cycle group in the ESPHome web UI](images/auto-charge-cycle-webui.png)

| Entity | Type | Description |
|---|---|---|
| Auto Charge Cycle | switch | Turns the automation on or off (default ON) |
| Auto Max (stop charging at) | number, 50–99 % | Upper level of the cycle (default 95) |
| Auto Min (restart charging at) | number, 10–90 % | Lower level of the cycle (default 30); always at least Discharge Min + 5 |
| Auto Cycle State | text sensor | Current phase, target, SoC and cycle progress |
| Cycles before Full Charge (0 = never) | number, 0–100 | Number of Max/Min cycles before one charge to 100% |
| Cycles Completed | sensor | Cycles completed since the last full charge |
| Full Charges Completed | sensor | Total number of full charges done |
| Reset Cycle Counters | button | Sets both counters to zero |

## What to add to your YAML

Start from one of the example files (e.g. `example-m5atom-full.yaml`) and add the blocks below. If a top-level section such as `sensor:` or `switch:` already exists, add the new entries to it rather than creating a second one.

### 1. Give the required fbot entities an `id`

The automation reads and writes four fbot entities by `id`. In `example-m5atom-full.yaml`, Charge Max and Discharge Min have no `id`, and the connected sensor uses `id: connected`. Either add the ids shown below, or change the ids in the lambdas to match your own.

```yaml
binary_sensor:
  - platform: fbot
    fbot_id: my_fbot
    connected:
      name: "Connected"
      id: fbot_connected          # used by the auto cycle

sensor:
  - platform: fbot
    fbot_id: my_fbot
    battery_level:
      name: "Battery"
      id: battery_percent         # used by the auto cycle

number:
  - platform: fbot
    fbot_id: my_fbot
    threshold_charge:
      name: "Charge Max"
      id: charge_max              # the auto cycle writes this value
      min_value: 10
      max_value: 100
      step: 1
    threshold_discharge:
      name: "Discharge Min"
      id: discharge_min           # used as the safety floor
      min_value: 0
      max_value: 50
      step: 1
```

### 2. Web-server sorting group (optional, recommended)

```yaml
web_server:
  port: 80
  version: 3
  sorting_groups:
    - id: sg_auto
      name: "Auto Charge Cycle"
      sorting_weight: -10
```

If you leave this out, remove the `web_server:` / `sorting_group_id` lines from the blocks below.

### 3. Persistent counters

```yaml
globals:
  - id: cycle_count
    type: int
    restore_value: true
    initial_value: '0'
  - id: cycle_discharging
    type: bool
    restore_value: true
    initial_value: 'false'
  - id: full_count
    type: int
    restore_value: true
    initial_value: '0'
```

### 4. Counter sensors and status text

```yaml
sensor:
  # ... existing fbot sensors ...
  - platform: template
    name: "Cycles Completed"
    id: cycles_completed
    lambda: 'return (float) id(cycle_count);'
    accuracy_decimals: 0
    state_class: measurement
    update_interval: 5s
    web_server:
      sorting_group_id: sg_auto
      sorting_weight: 6

  - platform: template
    name: "Full Charges Completed"
    id: full_charges_completed
    lambda: 'return (float) id(full_count);'
    accuracy_decimals: 0
    state_class: total_increasing
    update_interval: 5s
    web_server:
      sorting_group_id: sg_auto
      sorting_weight: 7

text_sensor:
  - platform: template
    name: "Auto Cycle State"
    id: auto_state
    update_interval: never
    web_server:
      sorting_group_id: sg_auto
      sorting_weight: 4
```

### 5. Enable switch

```yaml
switch:
  # ... existing fbot switches ...
  - platform: template
    name: "Auto Charge Cycle"
    id: auto_cycle
    optimistic: true
    restore_mode: RESTORE_DEFAULT_ON
    web_server:
      sorting_group_id: sg_auto
      sorting_weight: 1
    on_turn_off:
      - lambda: |-
          // Don't leave Charge Max at Auto Min when the automation is disabled
          if (id(fbot_connected).state && !std::isnan(id(auto_upper).state)) {
            ESP_LOGW("auto", "Auto cycle disabled -> Charge Max set to %.0f%%", id(auto_upper).state);
            auto call = id(charge_max).make_call();
            call.set_value(id(auto_upper).state);
            call.perform();
          }
```

### 6. Setpoints

```yaml
number:
  # ... existing fbot numbers (with id: charge_max / discharge_min) ...
  - platform: template
    name: "Auto Max (stop charging at)"
    id: auto_upper
    min_value: 50
    max_value: 99            # 100% may never be reported -> cycle would stall
    step: 1
    initial_value: 95
    optimistic: true
    restore_value: true
    mode: box
    unit_of_measurement: "%"
    web_server:
      sorting_group_id: sg_auto
      sorting_weight: 2
    on_value:
      - lambda: |-
          if (x - id(auto_lower).state < 5.0f) {
            ESP_LOGW("auto", "Max %.0f%% too close to Min %.0f%% - keep at least 5%% gap", x, id(auto_lower).state);
          }

  - platform: template
    name: "Auto Min (restart charging at)"
    id: auto_lower
    min_value: 10            # Charge Max accepts 10-100%
    max_value: 90
    step: 1
    initial_value: 30
    optimistic: true
    restore_value: true
    mode: box
    unit_of_measurement: "%"
    web_server:
      sorting_group_id: sg_auto
      sorting_weight: 3
    on_value:
      - lambda: |-
          if (id(auto_upper).state - x < 5.0f) {
            ESP_LOGW("auto", "Min %.0f%% too close to Max %.0f%% - keep at least 5%% gap", x, id(auto_upper).state);
          }

  - platform: template
    name: "Cycles before Full Charge (0 = never)"
    id: cycles_to_run
    min_value: 0
    max_value: 100
    step: 1
    initial_value: 0
    optimistic: true
    restore_value: true
    mode: box
    web_server:
      sorting_group_id: sg_auto
      sorting_weight: 5
```

### 7. Reset button

```yaml
button:
  - platform: template
    name: "Reset Cycle Counters"
    id: reset_cycles
    web_server:
      sorting_group_id: sg_auto
      sorting_weight: 8
    on_press:
      - lambda: |-
          id(cycle_count) = 0;
          id(full_count) = 0;
          id(cycle_discharging) = false;
          ESP_LOGW("auto", "Cycle counters reset");
```

### 8. Safety link (every 5 s)

Keeps the setpoints consistent with each other and with the device's Discharge Min.

```yaml
interval:
  # Link: keep Auto Min above Discharge Min (avoids the unit's shutdown), and Auto Max above Auto Min
  - interval: 5s
    then:
      - lambda: |-
          if (std::isnan(id(auto_lower).state) || std::isnan(id(auto_upper).state)) return;

          // Saved Auto Max above the limit (e.g. 100 from an older config) -> clamp to 99
          if (id(auto_upper).state > 99.0f) {
            ESP_LOGW("auto", "Auto Max %.0f%% above 99%% -> set to 99%%", id(auto_upper).state);
            auto c = id(auto_upper).make_call();
            c.set_value(99.0f);
            c.perform();
            return;
          }

          if (!id(discharge_min).has_state() || std::isnan(id(discharge_min).state)) return;
          const float dm = id(discharge_min).state;
          const float floor_lo = (dm + 5.0f < 10.0f) ? 10.0f : dm + 5.0f;  // Charge Max minimum is 10

          if (id(auto_lower).state < floor_lo) {
            float new_lo = floor_lo;
            if (new_lo > 90.0f) new_lo = 90.0f;                 // Auto Min max_value
            ESP_LOGW("auto", "Discharge Min %.0f%% -> Auto Min raised %.0f%% => %.0f%%",
                     dm, id(auto_lower).state, new_lo);
            auto c = id(auto_lower).make_call();
            c.set_value(new_lo);
            c.perform();
          }

          if (id(auto_upper).state < id(auto_lower).state + 5.0f) {
            float new_up = id(auto_lower).state + 5.0f;
            if (new_up > 99.0f) new_up = 99.0f;                 // Auto Max max_value
            ESP_LOGW("auto", "Auto Max raised %.0f%% => %.0f%% (keep 5%% above Auto Min)",
                     id(auto_upper).state, new_up);
            auto c = id(auto_upper).make_call();
            c.set_value(new_up);
            c.perform();
          }
```

### 9. Main cycle logic (every 30 s)

Add this as a second entry under the same `interval:` section.

```yaml
  # Auto charge cycle: N cycles between Auto Max and Auto Min, then one full charge to 100%, repeat
  - interval: 30s
    then:
      - lambda: |-
          static uint32_t last_write_ms = 0;
          const float FULL      = 100.0f;  // Charge Max during full charge
          const float FULL_DONE = 99.0f;   // SoC at which the full charge counts as done
          const int goal = (int) id(cycles_to_run).state;   // 0 = never do a full charge
          std::string st;

          if (!id(auto_cycle).state) {
            st = "Disabled";
          } else if (!id(fbot_connected).state) {
            st = "Waiting: not connected";
          } else if (!id(battery_percent).has_state() || std::isnan(id(battery_percent).state) ||
                     !id(charge_max).has_state()      || std::isnan(id(charge_max).state)) {
            st = "Waiting: no data";
          } else {
            const float soc = id(battery_percent).state;
            const float cur = id(charge_max).state;
            const float up  = id(auto_upper).state;
            const float lo  = id(auto_lower).state;
            float target = cur;
            bool write_ok = true;

            if (up - lo < 5.0f) {
              st = "Error: Min must be at least 5% below Max";
              write_ok = false;
            } else if (id(discharge_min).has_state() && !std::isnan(id(discharge_min).state) &&
                       id(discharge_min).state >= lo) {
              st = "Error: Discharge Min must be below Auto Min";
              write_ok = false;
            } else if (goal > 0 && id(cycle_count) >= goal) {
              // ---- Full charge phase ----
              if (soc >= FULL_DONE) {
                id(full_count) += 1;
                id(cycle_count) = 0;
                id(cycle_discharging) = true;
                target = lo;
                ESP_LOGW("auto", "Full charge %d done - restarting cycles", id(full_count));
                st = str_sprintf("Full charge done - discharging to %.0f%% (now %.0f%%) - cycle 1/%d",
                                 lo, soc, goal);
              } else {
                target = FULL;
                st = str_sprintf("Full charge to 100%% (now %.0f%%) after %d cycles", soc, goal);
              }
            } else {
              // ---- Normal cycling phase ----
              const bool at_up = fabsf(cur - up) < 0.5f;
              const bool at_lo = fabsf(cur - lo) < 0.5f;
              bool charging = at_up || (!at_lo && cur > (up + lo) / 2.0f);
              if (soc >= up)      charging = false;
              else if (soc <= lo) charging = true;

              // Cycle complete: was discharging and reached Auto Min
              if (charging && id(cycle_discharging) && soc <= lo) {
                id(cycle_count) += 1;
                ESP_LOGW("auto", "Cycle %d completed", id(cycle_count));
              }
              id(cycle_discharging) = !charging;

              if (goal > 0 && id(cycle_count) >= goal) {
                target = FULL;
                st = str_sprintf("Cycle %d/%d done - full charge to 100%% (now %.0f%%)",
                                 id(cycle_count), goal, soc);
              } else {
                target = charging ? up : lo;
                const std::string cyc = goal > 0
                    ? str_sprintf("cycle %d/%d", id(cycle_count) + 1, goal)
                    : str_sprintf("%d done, no full charge", id(cycle_count));
                st = str_sprintf("%s to %.0f%% (now %.0f%%) - %s",
                                 charging ? "Charging" : "Discharging", target, soc, cyc.c_str());
              }
            }

            // Write Charge Max only when needed, at most once every 65 s
            if (write_ok && fabsf(cur - target) >= 0.5f) {
              const uint32_t now = millis();
              if (last_write_ms == 0 || now - last_write_ms > 65000) {
                ESP_LOGW("auto", "SoC %.0f%% -> Charge Max %.0f%% => %.0f%%", soc, cur, target);
                auto call = id(charge_max).make_call();
                call.set_value(target);
                call.perform();
                last_write_ms = now;
              }
            }
          }

          if (id(auto_state).state != st) id(auto_state).publish_state(st);
```

## Design notes

| Choice | Reason |
|---|---|
| Auto Max limited to 99% | Some units never report 100%. With a target of 100%, the cycle could stay in the charging phase forever. |
| Full charge counts as done at 99% SoC | Same reason. Charge Max is still set to 100%, so the unit itself finishes the charge. |
| Auto Min ≥ max(Discharge Min + 5, 10) | If the battery reaches Discharge Min, the unit shuts its outputs off. 10% is the lowest value Charge Max accepts. |
| Auto Max ≥ Auto Min + 5 | Prevents very short cycles. To lower both values, lower Auto Min first; otherwise the link raises Auto Max again within 5 s. |
| At least 65 s between writes | Gives the 30 s settings poll time to report the new Charge Max before the loop checks it again, so the same value isn't written repeatedly over BLE. |
| Phase worked out from Charge Max | The phase isn't stored separately, so after a reboot or an edit the loop continues from the device's current state. |
| `logger: level: WARN` with `ESP_LOGW` messages | Cycle events still appear in the log while routine polling output is filtered out. |

## Limitations

> [!WARNING]
> **Mains power is required.** The cycle can only stop the battery from going below Auto Min if AC input is present when Charge Max is raised. If a smart plug is used to cut mains power, leave it permanently on while the automation is enabled.
>
> **Saved values are restored as they were.** New limits don't change values that were already saved. The only exception is Auto Max, which is lowered to 99 automatically if it was saved as 100. After updating, check the values on the web page.
>
> **Battery life:** this automation only manages the setpoints. Any effect on battery life depends on the cell chemistry and the BMS, and has not been measured.

*Contributed by Edgar Nina as a suggested extra for the ESP-FBot documentation.*
