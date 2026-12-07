<p align="center">
  <img src="stuff/WilderESP%20logo.svg" alt="WilderESP Logo" width="220">
</p>
 
<h3 align="center">A Free & Open-Source Long-Range Messenger for the Wilderness</h3>
 
<p align="center">
  <strong>Stay connected. Explore further.</strong>
</p>
 
<p align="center">
  <img src="https://img.shields.io/badge/Status-Work%20In%20Progress-orange" alt="Work in Progress">
  <img src="https://img.shields.io/badge/Hardware-ESP32%20%2B%20LoRa-blue" alt="ESP32 and LoRa">
  <img src="https://img.shields.io/badge/License-To%20be%20chosen-lightgrey" alt="License to be chosen">
</p>
 
---
 
## 🌍 About
 
**WilderESP** is a free and open-source device for sending short text messages and sharing your location over long distances, in places where mobile coverage doesn't reach.
 
It is built around the **ESP32** microcontroller and **LoRa** radio, aiming to be accessible, portable and affordable for hikers, campers and anyone exploring remote areas.
 
> **⚠️ Work in progress.** This project is in its early stages. Features, hardware designs and software will change, and nothing here has been field-tested yet.
 
> **Not a rescue device.** WilderESP is a messenger, not an emergency system. It only reaches other devices within radio range, cannot contact emergency services, and is not a substitute for a personal locator beacon (PLB) or satellite messenger.
 
## ✨ Project Goals
 
- 📡 **Long-range messaging**: short text messages between devices over LoRa.
- 📍 **Location sharing**: send your GPS position along with messages.
- 🌲 **Wilderness use**: designed for hiking, camping and remote exploration.
- 📱 **Optional SMS**: with a cellular modem and SIM, send ordinary text messages while in mobile coverage. Messages between WilderESP devices always travel over the radio.
- 🔓 **Open source**: free to use, modify and contribute to.
- 🔋 **Portable**: compact, battery-powered hardware.
 
## 🔧 Hardware
 
Current test hardware (915 MHz, for New Zealand, Australia and the US; use 868 MHz parts in Europe):
 
| Component | Description |
|---|---|
| LilyGO T-Beam | ESP32, SX1262 LoRa, GPS (NEO-6M), SMA antenna. The carried device with location |
| Heltec WiFi LoRa 32 V3 (×2) | ESP32-S3, SX1262 LoRa, OLED. Extra nodes for link testing |
| Power | 18650 Li-ion cell (T-Beam), single-cell LiPo with SH1.25 connector (Heltec) |
| Enclosure | Waterproof case (planned) |
 
Hardware choices may change as testing progresses.
 
## 📡 Communication
 
WilderESP uses **LoRa**, which trades speed for range and suits short text messages. Typical real-world range depends heavily on terrain:
 
| Situation | Rough range |
|---|---|
| Dense bush or town | a few hundred metres to ~2 km |
| Open or rolling country | ~3-10 km |
| Ridge to ridge, clear line of sight | 10-30+ km |
 
These are estimates, not measurements. Real figures will be recorded here after testing. Range depends on antennas, height, settings and applicable radio regulations in your region.
 
Early testing will use [Meshtastic](https://meshtastic.org) firmware to measure real-world range before custom firmware is written.
 
## 🚧 Development Status
 
- [x] Project concept and README
- [x] Radio chosen (LoRa, 915 MHz)
- [ ] Hardware ordered and received (in progress)
- [ ] First range tests with Meshtastic
- [ ] GPS location sharing
- [ ] Custom firmware (send and receive messages)
- [ ] Optional SMS sending (cellular modem, only when in coverage)
- [ ] Battery and power management
- [ ] Waterproof enclosure
- [ ] Field testing in open ground, hills and bush
 
A progress page with the same roadmap is also published separately.
 
*Repository structure may change as development progresses.*
 
## 🤝 Contributing
 
Contributions and suggestions are welcome, whether you're into embedded development, electronics, radio, or hardware design. Feel free to open an issue or submit a pull request.
 
## ❤️ Support the Project
 
WilderESP is free and open source. If you'd like to help with parts and testing costs, you can send Bitcoin (BTC) or Monero (XMR). It's voluntary and doesn't buy features or support.
 
[**Support WilderESP**](bitcoin:bc1q9e46xrrehh94eft8l6zgdyfqfqpahcylafju0s?label=WilderESP)
 
**Bitcoin (BTC) address:**
 
```
bc1q9e46xrrehh94eft8l6zgdyfqfqpahcylafju0s
```
 
**Monero (XMR) address:**
 
```
884Gbgsx6uy6dqFh1AjKupfeFzcqqDX4SBAYZuHPP49JVVcT6sg4x779SUxu5pn6Ey8tVD2BNyiJs6pzzCGuoo3GKdQqUoB
```
 
## 📄 License
 
A license has not been chosen yet. Until one is added, the code is not licensed for reuse. Candidates: MIT or Apache-2.0 for software, and CERN-OHL for hardware designs.
 
<p align="center">
  <strong>WilderESP</strong><br>
  Built for the wilderness. Designed to keep you in touch.
</p>
 
