# Bring-up checklist

Test one board completely before finishing the others. Power the bare board first, and solder the ESP32 module only after the rails check out.

Voltages are to GND. Handy points: U2 pin 1 = +5V, pin 2 = GND, pin 5 = +3.3V.

## 1. Unpowered

- Diode bands, LED polarity and IC pin 1 marks match the silkscreen.
- +12V, +5V and +3.3V to GND climb into the kΩ range. A reading that stays under about 50Ω is a short: do not power the board.

## 2. Micro-USB only, no module

| Point | Expect | Measured on a Rev 1.0 board |
| --- | --- | --- |
| +5V | 4.6 to 4.95V | 4.94V |
| +3.3V | 3.25 to 3.35V | 3.31V |
| EN (module pad 3) | about 3.3V | 3.3V |

## 3. One fan at a time, no module, USB unplugged

The fan should run at **full speed**. That is the hardware fail-safe working.

| Point | Expect | Measured (FAN1 / FAN2) |
| --- | --- | --- |
| +12V rail | 11.8 to 12.1V | 12.01 / 12.07V |
| Buck output (D8 anode) | about 5.3V | 5.37 / 5.38V |
| +5V | about 5.0V | 5.11 / 5.17V |
| +3.3V | 3.25 to 3.35V | 3.31 / 3.31V |
| Fan sense (pad 39 / 38) | about 2.6V | 2.59 / 2.59V |
| Tach (pad 21 / 22), spinning | about 1.65V average | 1.65 / 1.65V |

The unloaded micro-USB VBUS pin can float to a few volts through D9's normal reverse leakage.

**Before soldering the module, probe every ESP32 pad. Nothing may read above 3.4V.**

## 4. Solder the ESP32 (U4) and J5

- Tin the center pad thin and flat, align the module, reflow with preheat below and hot air above, then drag-solder the edges.
- Check +3.3V to GND for shorts again before applying power.

## 5. Flash

A blank module boot-loops, so the computer keeps connecting and disconnecting it. To enter download mode, hold BOOT, tap RST, release BOOT. After the first flash over micro-USB, updates go over WiFi.
