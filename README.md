# Rig Control

**Fans, water pump, AURA lighting and graphics card in one Windows app.** No account, no ads.

[**Download the latest version**](https://github.com/majo-gh/rig-control-releases/releases/latest) · [Website](https://rig-control.com) · [Help](https://rig-control.com/help/) · [Supported hardware](https://rig-control.com/hardware/)

![AURA tab: light zones, a 3D view of the case and the effects](images/aura.webp)

*The screenshots show version 1.41 in demo mode.*

## What it can do

### Cooling

- **Profiles for the whole PC:** Silent, Standard, Turbo and Maximum, or leave the fans to the UEFI.
- **A curve for every fan.** Drag its points with the mouse and choose which temperature the fan follows. A fixed speed works too.
- **Fan test.** The app measures the highest and lowest speed of a fan and finds where it stops and starts. From that it suggests Silent, Standard and Turbo curves made for that fan.
- **Case fans can stop** when the PC is cool.
- **Joined fans.** Drop one fan on another and they share a curve.
- **Memories.** Three for the whole cooling setup and three more for each fan.
- **Find.** Spins the chosen fan to maximum for 8 seconds, so you know which one it is, and you can give it a name.

![Cooling tab: fans, a curve and the result of a fan test](images/cooling.webp)

### Lighting

- **Every zone on its own, or all in sync:** the board, ARGB and RGB headers, the strip on the graphics card and its fans.
- **Effects:** Static, Breathing, Pulse, Comet, Rainbow, Spectrum, Magma, and Temperature, which changes colour with the heat of the processor.
- **Your case in the app.** Choose a 2D drawing, a 3D angled or a 3D straight view. The fans turn and their light falls into the case.
- **The ROG / HERO panel** on the board has effects of its own: Rain, Drizzle, Storm, Sparks, Stars and Neon.
- **Other brands** can be added through OpenRGB when it is running with its SDK Server turned on.

![Effects for the ROG / HERO panel and the 2D drawing of the case](images/panel.webp)

### Graphics card

- **Modes:** Default, OC, Silent and Custom.
- **Clocks and limits:** core and memory clock, power limit and temperature limit.
- **Fans:** automatic or with your own curve, with 0dB Fan below the temperature you choose.
- **Live readings:** temperatures, power draw, clocks, load, video memory and FPS.
- **Power detection.** The card's lights blink red when the card is short of power.

Nothing is written to the card until you choose a mode or change its fans. When you quit the app, the card returns to factory values.

![Graphics tab: readings, clocks and limits, and the fan curve](images/graphics.webp)

### Widgets

Two small windows on the desktop, one for temperatures and fans, one for the graphics card and FPS. You can join them into one, make them transparent, or shrink them to a single thin row that stays on top of a game.

![Both widgets and the thin row](images/widgets.webp)

### And also

- **Languages:** English, Czech, Slovak, German and Polish.
- **Nine colours of the app,** or one that follows the CPU temperature.
- **Alerts** with a sound when a fan or the pump stops, or when the processor or the graphics card gets too hot.
- **Hotkeys** for profiles, memories and widgets. They work in games too.
- **Updates.** The app looks for a new version once a day, checks the checksum of the installer and can install it for you.

## Safety

- The pump never drops below 50 %. If you have water cooling, check on the Cooling tab that **This is a pump** is ticked for the right header.
- At a critical CPU temperature, when a temperature reading is lost or when the pump stops, the fans run by the app go to 100 %.
- When you quit the app, the fans go back to the UEFI.

## Installation

1. Quit other apps that control fans or lights, such as FanControl or the app from your motherboard maker, and stop them from starting with Windows.
2. Download `RigControl-Instalace-….exe` from the [latest release](https://github.com/majo-gh/rig-control-releases/releases/latest) and run it. It needs administrator rights.
3. Start Rig Control and pick a profile on the Cooling tab. Until you do, the UEFI keeps controlling the fans.

The installer has no paid digital signature, so Windows may show a blue SmartScreen window. Continue with **More info** and **Run anyway**. Install new versions over the old one, your settings stay.

## Hardware

| | Tested | Should work, not tested |
|---|---|---|
| **System** | Windows 11 | 64-bit Windows 10 |
| **Motherboard** | ASUS ROG MAXIMUS Z790 HERO | Desktop boards with Nuvoton NCT67xx, NCT668x or ITE IT86xx, IT87xx chips |
| **Graphics card** | ASUS ROG STRIX GeForce RTX 3070 Ti | GeForce GTX 10 and 16, RTX 20, 30, 40 and 50 |
| **Lighting** | ASUS AURA on the board and the card above | Other ASUS AURA boards and GeForce cards, OpenRGB |

AMD Radeon cards are only monitored. Laptops and Intel Arc cards are not supported. The [full list](https://rig-control.com/hardware/) is on the website.

After installation, open Settings and the Hardware tab. For every part of your PC the app shows whether it can control it, and what to do if it can't.

![Settings, Hardware tab: support for each part of the PC](images/hardware.webp)

## Something does not work?

Click **Create report** in Settings on the Hardware tab. It saves a file to your desktop with details of the hardware and of how the app ran. It holds no personal information and is not sent anywhere by itself. Attach it to a [new issue](https://github.com/majo-gh/rig-control-releases/issues/new).

## About this repository

This repository holds the installers. The source code is not public.

Rig Control uses PawnIO (GPL 2.0), LibreHardwareMonitorLib (MPL 2.0), HidSharp (Apache 2.0), OpenRGB.NET (MIT), TraceEvent (MIT), Avalonia (MIT) and the Chakra Petch font (OFL). The full licences are in the `licence` folder after installation.

Rig Control is not a product of ASUS and is not affiliated with it. ASUS, ROG and AURA are trademarks of their owner.

© 2026 Martin Jonáš
