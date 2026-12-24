# Stand-alone mode implementation plan

**Goal:** run the HeatMeister without any radio signal, with automatic fans, as
described in the approved design.

**Architecture:** one saved flag decides at power-on whether WiFi starts. The
button switches the flag or opens configuration mode. ΔT control is reused.

**Spec:** `docs/superpowers/specs/2026-12-24-standalone-mode-design.md`

**Files:** `heatmeister.yaml` (all behavior), `README.md` (how to use it).

**Method:** done in one session, followed by a review of the whole change.

## Review focus

Conditions most likely to cause trouble for a person using it:

1. Power cut right after a press: the new mode must already be saved.
2. "T out" breaks while running: the fan must stop, not use the last value.
3. Holding the button must not also count as a short press.
4. A press of 1 to 5 seconds must do nothing.
5. Configuration mode left unused: the device returns to the mode it had.

## Task 1: behavior test

- [x] Build `heatmeister.yaml` for ESPHome's `host` platform, outside the
      repository, with WiFi, the sensors and the pins replaced by test inputs.
- [x] Test every row of the design's table and the review focus above.
- [x] Run it on the current firmware. Expected: it fails.

## Task 2: stand-alone mode in `heatmeister.yaml`

- [x] `wifi`: `enable_on_boot: false`, `reboot_timeout: 0s`, restart from
      `on_connect` when in configuration mode. `api`: `reboot_timeout: 0s`.
- [x] `globals`: `standalone` (bool, saved, starts false).
- [x] `esphome.on_boot`: stand-alone selects ΔT and dims the LED, otherwise
      `wifi.enable`.
- [x] `script`: `save_standalone`, `toggle_standalone`, `configuration_mode`.
- [x] Button: up to 1 second toggles, 5 seconds opens configuration mode.
- [x] Fan `ALWAYS_OFF` and control strategy manual at power-on.
- [x] ΔT becomes unknown when a pipe sensor is missing.
- [x] Behavior test passes. `esphome config` and `esphome compile` pass.

## Task 3: README

- [x] Explain the button, the required sensors, updating and Home Assistant.
