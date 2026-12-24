# Stand-alone mode

Status: approved and built. Not yet tested on a real device.

## Why

The HeatMeister should be able to run without any radio signal, even when the
home WiFi is available. The fans keep working automatically, without Home
Assistant. It should behave as much as possible like the stand-alone mode
("zelfstandige modus") of the original SDR firmware.

## How it behaves

| Action or event | Result |
|---|---|
| Short press, online | Stand-alone: WiFi off, fan control on ΔT. LED blinks twice, then stays on dimmed. |
| Short press, stand-alone | Online: WiFi on, LED blinks once. Fan control stays on ΔT. |
| Hold 5 seconds, any mode | Configuration mode: LED blinks slowly, fan off, "heatmeister" hotspot on. |
| New WiFi saved and connected | The device restarts online. |
| Short press, or 10 minutes, in configuration mode | The device restarts in the mode it had before. |
| Power cut or reset in stand-alone | Stays stand-alone. WiFi is never started, fan control on ΔT. |
| Power cut or reset online | Online, fan control on manual, fan off. |

- Stand-alone lasts until the button is used. There is no timer.
- A new installation starts online.
- **Both pipe sensors, "T in" and "T out", are required.** ΔT compares them. If
  one is missing or broken, the fan stays off. The README will say this.
- ΔT uses only the sensors on the device, nothing from Home Assistant.
- Nothing has to change in Home Assistant. The device is "unavailable" there
  while it is stand-alone, and it cannot be updated over WiFi.

## Radio

- WiFi: the firmware no longer starts WiFi by itself at power-on. It starts it
  only when the device is online or in configuration mode. Going stand-alone
  stops the WiFi module.
- Bluetooth: not part of this firmware, so it is never on.
- ESPHome restarts a device after 15 minutes without WiFi or Home Assistant.
  Both restarts are turned off. When online, WiFi keeps trying to reconnect.

## Approaches

1. **Remember the mode and start WiFi only when needed (chosen).** No signal at
   all in stand-alone, also not at power-on.
2. Start WiFi at power-on and switch it off right after. Simpler, but sends a
   signal at every power-on.
3. Separate firmware without WiFi. No signal, but switching needs a USB cable.

Duration: until the next press (chosen) or 8 hours. The original has no timer.

## Different from the original

- The original picks its mode on the hotspot page. ESPHome's page can only set
  WiFi, so the short press is an addition.
- SDR does not publish its fan calculation. This uses the existing ΔT mode:
  water in at least 30 °C and at least 2 °C warmer than water out.
- No room thermostat, boost, cooling or heat pump defrost.

## Calls made while writing this

- Only the button switches to stand-alone, not Home Assistant, because Home
  Assistant could not switch it back.
- Online after a power cut means manual with the fan off, as asked earlier.
- The mode is saved immediately on a press. ESPHome normally waits up to a
  minute, so a power cut right after a press would lose it.
- A press between 1 and 5 seconds does nothing, to avoid mistakes.

## Risks

- The button is assumed to be the one on GPIO3 that the firmware already reads.
  Check: "Button" in Home Assistant changes when it is pressed.
- ESPHome has no ready-made action to open the hotspot on request. It needs a
  small workaround that must be tested on a device.
- ESPHome's safe mode, its recovery after repeated failed starts, will have no
  WiFi. Recovery then needs USB, with the 12V disconnected.

## Checks

- `esphome config` and `esphome compile` pass.
- On a real device: each row of the table above, and a WiFi scan with a phone
  that shows no "heatmeister" hotspot in stand-alone.
