# BTN-1 Home Assistant Blueprints

Home Assistant automation blueprints for the [Apollo Automation
BTN-1](https://apolloautomation.com/) macro deck, running its stock
firmware (`BTN-1_Minimal.yaml` package → `Core.yaml`).

- [**BTN-1 Bedroom Control Panel**](#btn-1-bedroom-control-panel) — one
  automation that pairs specific button presses with matching LED
  feedback.
- [**BTN-1 State-Based LED Feedback**](#btn-1-state-based-led-feedback) —
  a standalone blueprint that drives all four BTN-1 LEDs from entity
  state in one automation, with no button-press actions of its own.
  Pairs with [Apollo Automation's official BTN-1 button-action
  blueprint](https://github.com/ApolloAutomation/Blueprints/blob/main/BTN-1/BTN-1.yaml),
  which handles what each click type *does*.
- [**LED State Feedback**](#led-state-feedback) — the same state→color
  logic as above, but scoped to one LED per automation instance. Apply
  it once per LED instead of configuring all four at once; works with
  any RGB(W) light, not just a BTN-1.

## BTN-1 Bedroom Control Panel

One blueprint, one automation instance, covers all four buttons: what
each button press *does*, and what all four LEDs *show* — recomputed on
every relevant state change, not just on a press.

### What each button does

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

### Why `mode: parallel`

Button 4 waits for the goodnight script to finish before arming the
alarm. The script starting is itself a state change that matches one of
the LED-resync triggers, which re-triggers the same automation. Under
`mode: restart` that would cancel the in-progress wait before it ever
reaches the arm step. `parallel` lets multiple runs coexist: the
press-triggered run keeps waiting undisturbed, while a separate run
spawned by the script's own state change immediately shows the
"in-progress" LED pulse.

### Requirements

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

### Installation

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

## BTN-1 State-Based LED Feedback

A standalone blueprint that drives all four BTN-1 LEDs purely from
entity state — it contains no button-press logic at all. Use it on its
own, or alongside [Apollo Automation's official BTN-1 button-action
blueprint](https://github.com/ApolloAutomation/Blueprints/blob/main/BTN-1/BTN-1.yaml)
as a second, independent automation: that one handles what each click
type *does*, this one only handles what the LEDs *show*.

Each of the four LEDs gets its own collapsible input section — mirroring
the per-button layout of Apollo's own blueprint — containing:

- **Target Entities** — one or more entities to watch (a light, a
  switch, a `binary_sensor`, an `alarm_control_panel`, anything with a
  state). Leave this empty to skip that LED entirely; you don't need to
  wire up all four buttons.
- **On Color** / **On Brightness** — shown when every target entity is
  outside that LED's "off" state.
- **Mixed Color** — shown when some, but not all, target entities are
  outside that LED's "off" state (only relevant if you assign more than
  one entity to that LED).
- **Off State** — the state value that counts as "off" for this LED,
  default `off`. Lights, switches, and binary_sensors need no change
  here. Point a LED at an `alarm_control_panel` instead by setting its
  Off State to `disarmed`: any of that entity's other states (`armed_home`,
  `armed_away`, `pending`, `triggered`, …) then all read as "on" for
  that LED, with no separate handling needed for each one.

A shared **Off Color** / **Off Brightness** (dim rather than fully black,
so buttons stay visible at night) applies whenever an LED's targets are
all in its own off state.

### Why `mode: restart` (not `parallel`)

Unlike the combined Bedroom Control Panel blueprint, there's no
long-running wait step here that a resync could interrupt — every run
just recomputes all configured LEDs from current state and finishes.
`restart` is simpler and sufficient.

### Installation

1. In Home Assistant, go to **Settings → Automations & Scenes →
   Blueprints → Import Blueprint**, and paste the raw URL of
   [`blueprints/btn1_state_led_feedback.yaml`](blueprints/btn1_state_led_feedback.yaml)
   from this repo — or copy the file directly into
   `config/blueprints/automation/`.
2. Create a new automation from the blueprint.
3. For each LED you want to use, pick its light entity and one or more
   target entities to watch; leave unused LEDs' target entities empty.
4. Adjust the color/brightness inputs to taste.

## LED State Feedback

The single-LED version of the blueprint above: one automation instance
drives one LED from one or more target entities' state, using the same
off/mixed/on model and the same **Off State** input for non-binary
domains (e.g. `disarmed` for an `alarm_control_panel`).

Use this instead of BTN-1 State-Based LED Feedback when you'd rather
manage each LED as its own automation — for example, three separate
instances for a bedroom light, an "all lights" group, and an alarm
panel, instead of one automation configuring all four LEDs at once. Each
instance takes:

- **LED / Light Entity** — the light this instance controls.
- **Target Entities** — one or more entities whose combined state drives it.
- **Off State** (default `off`) — the state that counts as "off"; anything
  else counts as "on".
- **On Color** / **On Brightness**, **Off Color** / **Off Brightness**,
  **Mixed Color** (relevant only with more than one target entity).

Uses `mode: restart` for the same reason as BTN-1 State-Based LED
Feedback: no long-running step exists here that a resync could interrupt.

### Installation

1. In Home Assistant, go to **Settings → Automations & Scenes →
   Blueprints → Import Blueprint**, and paste the raw URL of
   [`blueprints/led_state_feedback.yaml`](blueprints/led_state_feedback.yaml)
   from this repo — or copy the file directly into
   `config/blueprints/automation/`.
2. Create one automation from the blueprint per LED you want to drive
   (e.g. once for a bedroom light, once for an alarm panel).
3. Fill in that LED's entity, its target entities, and adjust colors/
   brightness/off state to taste.

## License

MIT — see [LICENSE](LICENSE).
