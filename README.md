# AIoT Two-Way Intercom Doorbell

**English** · [Tiếng Việt](README.vi.md)

A battery-powered doorbell with two-way voice, custom-built for a family home: a weatherproof gate unit on a pillar, two indoor units, and a gateway that records every call, transcribes it and sends it to Telegram. A personal project, November–December 2026.

**Who did what:** I set the requirements, chose between design options, sourced the parts, soldered and assembled the units, took the measurements, ran the field tests and installed the system. The firmware, KiCad scripts, diagrams and documentation were written largely by an AI coding assistant (Claude) working from my requirements, logs and test results.

![System architecture](docs/images/system-architecture.png)

## What it does

- A visitor presses the bell at the gate, and both indoor units ring.
- Push-to-talk conversation in both directions, like a walkie-talkie. The gate unit decides who holds the floor.
- **Do-not-disturb mode:** the gate plays a pre-recorded reply and lets the visitor leave a voice message.
- The gateway sends a Telegram alert on every ring. After the call it sends the full audio and a speech-to-text transcript (Wit.ai, Vietnamese).
- **Health alerts on Telegram:** low battery, enclosure over-temperature, and gate unit silent for more than 13 hours.

## Hardware

| Unit | Board | Notes |
|---|---|---|
| Gate unit | ESP32-WROOM-32UE module + IPEX wire antenna, hand-wired on perfboard | 2×18650 in parallel, INMP441 I2S mic, MAX98357A I2S amp, 52 mm speaker, two stainless buttons, LED, NTC battery sensor. Deep-sleeps between rings |
| Living-room unit | ESP32 DevKitC | Mic, speaker, talk button, DND switch, volume knob. Also **relays** packets for the kitchen unit |
| Kitchen unit | ESP32 DevKitC | Same design, about 18 m from the gate |
| Gateway | ESP32-S3 N16R8 (8 MB PSRAM) | Bridges ESP-NOW to home Wi-Fi, records calls in PSRAM, hosts firmware updates |

**Enclosure:**
- Polycarbonate box (265×185×95 mm) mounted on the gate pillar.
- A hood of laser-cut 2.8 mm cast acrylic held by six stainless L-brackets. It was sized with a rain-angle study (30°/45°/60°) so the speaker grille stays dry.

**Schematics:** drawn in KiCad, generated from Python scripts.
- [Gate unit](docs/schematics/door-unit.pdf) and [indoor unit](docs/schematics/indoor-unit.pdf).
- The gate schematic is rev 1. The module was later swapped from WROOM-32E to the pin-compatible WROOM-32UE with an external antenna.

| Enclosure layout (side and front views, rain lines in red) | 3D assembly model (exploded view, three.js) |
|---|---|
| ![Enclosure layout](docs/images/enclosure-layout.png) | ![3D model](docs/images/door-unit-3d.png) |

*Figure labels are in Vietnamese.*

## Installed units

| Gate unit | Living-room unit | Kitchen unit |
|---|---|---|
| ![Gate unit](docs/photos/gate-unit.jpg) | ![Living-room unit](docs/photos/living-room-unit.jpg) | ![Kitchen unit](docs/photos/kitchen-unit.jpg) |

## Firmware and cloud

- **Arduino-ESP32 core 3.3, C++.**
- **Radio:** ESP-NOW v2 with encryption, on a fixed Wi-Fi channel shared with the router.
- **Audio:** 16 kHz capture, sent as 8-bit μ-law in 30 ms frames (about 33 packets/s per stream).
- **Relay routing for the kitchen:**
  - The direct gate-to-kitchen link was unusable, so the living-room unit forwards packets in both directions.
  - It works through a destination field and a routed flag in the packet header.
  - The routing rules are pure functions, unit-tested on a PC.
- **Call recording:** the gateway keeps a copy of every audio stream, up to 3 minutes in PSRAM. After the call it transcribes each turn and posts the WAV to Telegram.
- **Over-the-air updates:**
  - The gateway pulls a manifest and firmware images from a private GitHub repo and checks SHA-256.
  - It updates itself, then pushes new firmware to the other boards over ESP-NOW.
  - A board rolls back if the new image doesn't report healthy.
- **Remote diagnostics:** each Wi-Fi-connected board serves a password-protected log page from a RAM ring buffer, so tests can be watched from a laptop while the boards sit in different rooms.

## How it was tested

**Bench tests, before installation:**

| Test | What was checked | Result |
|---|---|---|
| H1 | Telegram delivery from the gateway | 3/3 |
| H4 | Mic and amp on two I2S ports at once | 20/20 |
| H5 | Sealed box in direct sun for 7 days | Peak 49.0 °C (limit 55 °C) |
| H6 | Gate board self-test: power rail, Wi-Fi scan with the speaker at full volume, no brown-out reset | 7/7 |
| H7 | Deep-sleep current of the gate unit | 92 µA, target ≤100 µA (measured with the original module) |
| H8 | Both indoor units: audio, buttons, DND | All pass |
| Host | Packet format, μ-law and relay routing (g++) | 38 tests pass |

**Field tests at the house:**

| Measurement | Before | After |
|---|---|---|
| Gate ↔ kitchen link (RSSI, delivery) | −94 to −97 dBm, 0% delivered | Relayed via the living room: 100% delivered |
| Gate → living room RSSI | −80 to −91 dBm (PCB antenna, old layout) | −56 to −72 dBm (WROOM-32UE + wire antenna) |
| Call audio at the gateway | — | 0% packet loss over several full calls (up to 3.5 min, 21 turns) |

## Status

- **In daily use since December 2026.**
- **Open items:**
  - The kitchen unit's mic sounds muffled. The recording shows it about 12–15 dB weaker above 500 Hz than the gate mic, so I suspect the mic's acoustic path, not the electronics.
  - Logging call history to Google Sheets is planned.
  - Sleep current still needs re-measuring with the new module.

## Lessons learned

1. **Radio range on paper isn't range through walls.** The kitchen link failed in the field, and the fix was architectural, not a stronger setting: relaying through the living room, plus an external antenna worth about 20 dB.
2. **ESP-NOW and Wi-Fi must share one channel.** Pinning the router to a fixed channel fixed "units don't ring" on day one.
3. **Isolate before concluding.**
   - The USB-UART adapter was blamed at first for a board that wouldn't flash.
   - Measuring each part on its own showed the real fault: the module's RX0 pin was shorted to 3V3 (about 4.5 Ω), most likely damaged by hot-air rework.
4. **Design for the order things power up.**
   - After a power cut, boards booted before the router and never brought their web pages back.
   - The fix, now deployed: network services retry quietly whenever the unit is idle.
5. **Acoustics matter as much as code.**
   - The gateway's call recording made the kitchen-mic problem measurable: a spectrum comparison instead of "it sounds echoey".
   - Enclosure layout decided whether the gate speaker survives rain.
6. **Keep logic testable off the device.** Writing the relay rules as pure functions allowed a 4-node simulation on a PC before the boards were ever reflashed.
7. **Model the mechanics before drilling.** Building a 3D model showed that the planned mounting brackets could not fit the 29.5 mm gap beside the box.
8. **Write things down.** A dated progress log and a written spec made it possible to debug across weeks and trips between the city and the house.

## Repository contents

```
docs/images/       architecture diagram, enclosure layout, 3D model render
docs/schematics/   KiCad schematics (PDF)
docs/photos/       photos of the installed units
```

Source code and build files are kept private. This repository is a project overview.
