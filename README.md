# ESPHome Dual Fan Controller

An ESP32-S3 board that runs two Vivosun AeroZesh inline fans from Home Assistant. It replaces the E12 controller, plugs into the fan's own USB-C control port, and takes its power from the fan, so it needs no separate supply.

> **WARNING: the fan ports are not USB.** They use USB-C connectors but carry 12V. Never plug a computer, phone, charger or any USB device into FAN1 or FAN2, and never plug a fan into a real USB port. The micro-USB port is the only real USB port on the board.

## Features

- Independent speed control and RPM readback for two fans
- Runs from either fan's 12V, or from micro-USB on the bench
- Local control through ESPHome, with no cloud account
- Detects a fan that is unplugged or stalled, or a tripped port fuse, and shows it on a status LED for each fan
- RGB status LED for the Home Assistant connection
- Qwiic / STEMMA QT port for I2C sensors
- Resettable fuse on each supply input, and surge protection on the fan and programming ports

**Fail-safe:** a hardware pull-down leaves the fans at 100% if the ESP32 is unpowered, resetting or missing. The firmware also sets both fans to 100% after about 3 minutes without Home Assistant.

## Fan compatibility

| Fan | Status |
| --- | --- |
| Vivosun AeroZesh T4 | Tested |
| AeroZesh T6, T8, G4, G6, S8 | Untested. Expected to work because they use the same E12 controller |
| Vivosun A, D and P series | Not compatible (different connector) |
| AC Infinity and other brands | Not supported. A USB-C plug does not mean the same wiring |

If you try another model, please open an issue with the RPM you see against the fan's rated speed. Before connecting an unlisted fan, check its port with a meter against the table below.

### Port pinout (measured on a T4)

| Signal | USB-C pins | Behavior |
| --- | --- | --- |
| +12V | VBUS | About 12.3V, supplied by the fan |
| Speed | D+ (A6/B6) | Active-high PWM, about 3.08kHz. Pulled up to 12V inside the fan, so an open line means 100% |
| Tach | D- (A7/B7) | Open collector, 2 pulses per revolution. RPM = Hz x 30 |
| CC | A5/B5 | Ignored by the fan |

Extension cables must carry D+ and D-. With a charge-only cable the fan runs at 100%.

The T4 has a built-in minimum of about 550 RPM. It holds that speed from about 11% to 29% duty and speeds up above that, so the firmware maps the 1-100% slider to 30-100% duty.

## Repository layout

| Folder | Contents |
| --- | --- |
| `hardware/kicad` | KiCad 10 project |
| `hardware/fabrication-rev1.0` | The gerbers, BOM and placement (CPL) files used for the Rev 1.0 order |
| `hardware/schematic-rev1.0.pdf` | Schematic, all sheets |
| `firmware` | ESPHome configuration |
| `docs/bring-up.md` | Test steps and measured voltages for a new board |

## Building one

The board is 60 x 50mm, 2 layers, with every part on the top side.

1. Order from JLCPCB with the files in `hardware/fabrication-rev1.0`. Economic assembly works for every part in the BOM.
2. **Check every part's rotation in the JLCPCB viewer.** The exported rotations were wrong for some parts, including SOT-23 parts, and had to be corrected there. Compare pin 1 on U1 and U3 closely, because a reversed part still looks right.
3. Buy and solder the parts JLCPCB does not place:

| Ref | Part | Notes |
| --- | --- | --- |
| U4 | ESP32-S3-WROOM-1-N16R2 | Use the -1, not the -1U. N8 has the same footprint; set `flash_size` to match |
| J5 | 2-pin 2.54mm header and shunt | Shunt on = 4.7k I2C pull-ups connected |

4. Follow [docs/bring-up.md](docs/bring-up.md). Test the power rails **before** soldering U4.

JP1 and JP2 are open solder jumpers that connect a 27k CC pull-up. The T4 does not need them.

## Firmware

1. Copy `firmware/fan-controller.yaml` into your ESPHome configuration folder.
2. Add the entries from `firmware/secrets.example.yaml` to your `secrets.yaml`.
3. If you don't have an SHT41 sensor on the Qwiic port, delete the `sht4x` block.
4. Hold BOOT, tap RST, release BOOT, then install over micro-USB. Later updates go over WiFi.

| Function | GPIO | Function | GPIO |
| --- | --- | --- | --- |
| Fan 1 / 2 PWM (inverted) | 11 / 12 | Fan 1 / 2 LED | 47 / 48 |
| Fan 1 / 2 tach | 13 / 14 | RGB LED data | 21 |
| Fan 1 / 2 sense (ADC) | 1 / 2 | I2C SDA / SCL | 8 / 9 |

Two things to know if you write your own configuration:

- Give every `ledc` output the same frequency (3080Hz). Channels share hardware timers in pairs, and a mismatch silently corrupts the fan PWM.
- The RGB LED uses GRB order, although its datasheet says RGB.

### Fan status LEDs

| LED | Meaning |
| --- | --- |
| Solid | Running |
| Dim | Plugged in, turned off |
| Slow blink | Turned on, but not spinning |
| Fast blink | Port fuse tripped (detected only while the fan is spinning) |
| Off | Unplugged |

## Opening the KiCad files

A few footprints and 3D models came from EasyEDA/LCSC. The footprints are stored in the board file, so it opens and edits normally, but KiCad may warn about a missing `EasyEDA` library and leave out some 3D models.

## Disclaimer

This is a hobby project with no affiliation with Vivosun. The assembled board has not been certified for safety or emissions. Don't rely on it as your only protection against hazardous fumes. Build and use it at your own risk.

## License

[CC BY-NC-SA 4.0](LICENSE), copyright 2026 copperpour-labs. You may build, modify and share this for non-commercial use, with credit and under the same license.
