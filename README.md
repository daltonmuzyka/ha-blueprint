# BTN-1 Bedroom Control Panel

A Home Assistant automation blueprint for the [Apollo Automation
BTN-1](https://apolloautomation.com/) macro deck, running its stock
firmware (`BTN-1_Minimal.yaml` package → `Core.yaml`). One blueprint, one
automation instance, covers all four buttons: what each button press
*does*, and what all four LEDs *show* — recomputed on every relevant
state change, not just on a press.

## What each button does

| Button | Action | LED |
|---|---|---|
| 1 | Bedroom light(s), mixed-aware on/off | Off / mixed / on; mirrors the first light's actual RGB color when fully on |
| 2 | All lights, mixed-aware on/off | Off / mixed / on |
| 3 | Adaptive Lighting sleep mode switch(es), mixed-aware on/off | Off / mixed / on, distinct purple/blue hue |
| 4 | Runs a goodnight script, waits (up to 30s) for it to finish, then arms the alarm in the chosen mode | Priority order: triggered (fast blink, full brightness) → pending (fast blink) → arming (slow pulse) → armed (solid blue) → goodnight running (slow pulse) → idle (dim red) |

Buttons 1–3 each take one or more entities directly in their input — **no
light/switch group helper entity is needed.** Each target is inspected
with `expand()` — if every selected entity is already on, the press turns
them all off; any other state (all off, or mixed when more than one
entity is selected) turns them all on first. A plain `toggle` would treat
"mixed" as "on" and turn everything off on the first press, which is
backwards from what's wanted here. Internally, all three buttons share
one toggle step and one LED-coloring loop — only their entity lists and
LED colors differ.

## Why `mode: parallel`

Button 4 waits for the goodnight script to finish before arming the
alarm. The script starting is itself a state change that matches one of
the LED-resync triggers, which re-triggers the same automation. Under
`mode: restart` that would cancel the in-progress wait before it ever
reaches the arm step. `parallel` lets multiple runs coexist: the
press-triggered run keeps waiting undisturbed, while a separate run
spawned by the script's own state change immediately shows the
"in-progress" LED pulse.

## Requirements

- **BTN-1 must stay awake.** It ships with a `deep_sleep` component whose
  `on_shutdown` action forces the LED off — a `switch.prevent_sleep`
  entity (on by default at first boot) blocks this. If the device is
  USB-powered and you want persistent LED state, verify
  `switch.prevent_sleep` is `on` in **Developer Tools → States**.
- **The goodnight action must be a script entity, not a scene.** The LED
  logic checks the script's own on/off state to detect "in progress" —
  scenes activate instantly and don't expose a running state.
- **No ESPHome changes needed.** Every BTN-1 LED already ships with
  `"Slow Pulse"` (1s smooth pulse) and `"Fast Blink"` (100ms fast pulse)
  effects, which this blueprint uses directly.
- Exact entity IDs (`event.*`, `light.*_light`, `binary_sensor.*_online`)
  depend on your device's slug — confirm them in **Developer Tools →
  States** before filling in the blueprint's inputs. Button press events
  fire `click` / `double_click` / `triple_click` / `hold` (not
  `single_click`).

## Installation

1. In Home Assistant, go to **Settings → Automations & Scenes →
   Blueprints → Import Blueprint**, and paste the raw URL of
   [`blueprints/btn1_bedroom_control_panel.yaml`](blueprints/btn1_bedroom_control_panel.yaml)
   from this repo — or copy the file directly into
   `config/blueprints/automation/`.
2. Create a new automation from the blueprint.
3. Fill in the entity inputs for all four buttons, their LEDs, the
   targets they control, and the alarm panel — using the entity IDs you
   confirmed in Developer Tools → States.
4. Adjust the color/brightness inputs to taste; the defaults are chosen
   to stay dim but visible at night.

## License

MIT — see [LICENSE](LICENSE).
