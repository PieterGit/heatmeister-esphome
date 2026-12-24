# HeatMeister ESPHome
Unofficial ESPHome firmware for the HeatMeister by [SDR Engineering](https://www.sdr-engineering.nl/webshop/index.php?route=product/product&product_id=50).

I have no official affiliation whatsover with SDR Engineering, but I highly recommend their products. Go buy one!

<img width="666" height="817" alt="image" src="https://github.com/user-attachments/assets/ab466000-051a-43b2-b9eb-a1002785123e" />


### Why does this exist
- Although the original firmware is great, I prefer running open source firmware in my house.
- I like to play around with control strategies

## Getting started
1. Download the [latest release](https://github.com/wildekek/heatmeister-esphome/releases)
2. Use a USB-C cable to connect your HeatMeister to your PC
3. Open Chrome (or another browser that support WebSerial) and flash the firmware using [ESPHome WEB](https://web.esphome.io/)
4. Connect your WiFi to the "heatmeister" access point, password '12345678'
5. Fill in your WiFi credentials.

## Stand-alone mode
The HeatMeister can work without WiFi and without Home Assistant, like the stand-alone mode of the original firmware. This mode is only in this fork, not in the release linked above: build `heatmeister.yaml` with ESPHome 2026.9.0 or newer.

**Both pipe sensors, "T in" and "T out", are required.** The fan speed is based on the difference between them. If one is missing or broken, the fan stays off.

| Button | What happens |
|---|---|
| Short press (less than 1 second) | Stand-alone mode on: WiFi off, fan automatic (ΔT). The LED blinks twice and stays on dimmed. |
| Short press in stand-alone mode | WiFi on again. The LED blinks once. The fan stays automatic. |
| Hold for 5 seconds | Configuration mode: the "heatmeister" hotspot opens, the fan stops and the LED blinks slowly. After saving WiFi credentials that work, the device restarts online. |
| Short press in configuration mode, or 10 minutes without new credentials | The device restarts in the mode it had before. |

- After a power cut, stand-alone mode stays on and WiFi stays off. If the device was online, it starts with WiFi on, the control strategy on manual and the fan off.
- Bluetooth is not part of this firmware, so it is always off.
- In Home Assistant the device is unavailable in stand-alone mode. Nothing has to change there, but an automation that sets the fan or the control strategy when the device reconnects overrules the device.
- To update over WiFi, first press the button to go online.


### Flashing tip:
- The HeatMeister will only boot into bootloader mode when connected to USB. If you want to flash via OTA, you must connect a 12v power supply. The board seems very well engineered, but I recommend to never connect both USB and 12v at the same time.

> ## ⚠️ Warning 
> This firmware was reverse engineered without intricate knowledge of the board design nor consent of the creator. It may damage the board, void your waranty or cause unexpected behaviour. Do not compain to me, SDR Engineering or anyone else when you fry your hardware, flash this firmware at your own risk. I have been running for weeks it without issue though.
