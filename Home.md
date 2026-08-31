# 🌿 Bosch Indego Mower — Home Assistant Integration

**Full control, real-time monitoring, and smart automation for your Bosch Indego robotic lawn mower — directly inside Home Assistant.**

[![Version](https://img.shields.io/badge/version-6.0.0-6C63FF?style=for-the-badge&logo=semver&logoColor=white)](https://github.com/sander1988/Indego/releases)
[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5?style=for-the-badge&logo=homeassistantcommunitystore&logoColor=white)](https://hacs.xyz/)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025%2B-41BDF5?style=for-the-badge&logo=home-assistant&logoColor=white)](https://www.home-assistant.io/)
[![Discord](https://img.shields.io/discord/123456789?style=for-the-badge&label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/dein-einladungys-code)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue?style=for-the-badge)](https://github.com/sander1988/Indego/blob/develop/LICENSE)

**Repository:** [`sander1988/Indego`](https://github.com/sander1988/Indego) · **Community:** [Discord Server](https://discord.gg/...)

---

## 📖 Wiki Contents

| Page | What you'll find there |
|---|---|
| [[Installation]] | HACS and manual install options |
| [[Authentication]] | Browser-extension OAuth setup |
| [[Configuration]] | Adding the integration & optional settings |
| [[Entities Reference\|Entities-Reference]] | Every sensor, binary sensor, switch, button & native entity |
| [[Services & Control\|Services-and-Control]] | YAML service calls for commands, calendar slots, alerts |
| [[Advanced Features\|Advanced-Features]] | Camera streaming, stuck detection, polling, OAuth, energy dashboard |
| [[Troubleshooting\|Troubleshooting]] | Debug logging & common issue fixes |
| [[Supported Models\|Supported-Models]] | Full list of compatible Indego models |
| [[Credits & Changelog\|Credits-and-Changelog]] | Contributors and v6.0.0 release notes |

> 💡 Use the sidebar on the right to jump between pages at any time.

---

## 🚀 Feature Overview

| Area | Capabilities |
|---|---|
| 🎮 **Control** | Start, Pause, Dock, manage schedules |
| 📡 **Monitoring** | Real-time status, battery, position, alerts |
| 🗺️ **Map** | Visual SVG map with live mower position (streaming while moving) |
| 🌦️ **SmartMowing** | Automatic schedule optimisation based on weather |
| 🚨 **Alerts** | Full alert management with action buttons and complete error list |
| 📅 **Calendar Slots** | Configure mowing time slots via service |
| 🌍 **Multi-language** | 12+ languages (DE, EN, NL, FR, ES, IT, DA, NO, PL, SV, SK, etc.) |
| 🏷️ **Native Entities** | Lawn Mower and Vacuum entities for seamless integration |
| 🔁 **Multiple Mowers** | Support for several Indego devices in one HA instance |
| ☁️ **Service Monitoring** | Bosch Cloud API availability with HTTP 5xx error tracking |
| 🔋 **Advanced Battery Info** | Voltage, temperature, cycles, discharge (Wh) |
| 📶 **Smart Offline Detection** | 3-tier system (error codes, timeout, successful updates) |
| 🧱 **Adaptive Stuck Detection** | Activity-based timeouts with grace period |
| 🕵️ **Custom User Agent** | Configurable to bypass Bosch restrictions |
| 🔢 **Session Tracking** | Counter for completed mowing sessions |
| ☀️ **Weather Entity** | SmartMowing forecast from Bosch API |
| 📊 **Network Diagnostics** | Connection status, signal parameters, link data |
| 🔒 **Security & PIN Management** | PIN locks, operation sensitivity, safety toggles |
| ⚡ **Energy Dashboard** | Battery discharge sensor with `total_increasing` / `device_class: energy` |
| 📹 **Dynamic Camera Stream** | Camera shows "Streaming" when mower is actively moving |
| 📈 **Long-term Statistics** | State-class support for historical charts |

---

### 🌿 Happy mowing!

*Documentation last updated for version 6.0.0*
