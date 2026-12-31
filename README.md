<div align="center">

<img src="logo/BimmerDeck.png" width="120" alt="BimmerDeck">

# BimmerDeck

Gauges, trips and diagnosis on the screen of your BMW with CIC HIGH

**English** | [Русский](README.ru.md)

<img src="docs/gif/track-en.gif" width="100%" alt="Track gauges">
<img src="docs/gif/dynamics-en.gif" width="49%" alt="Dynamics">
<img src="docs/gif/dpf-en.gif" width="49%" alt="Particulate filter">

</div>

> **You install and use BimmerDeck entirely at your own risk.**

## Download

**[Download for Windows](../../raw/main/BimmerDeck.zip)**: one program for all versions, you choose the version in the list.

| Version | Archive for the USB stick, without Windows |
|---|---|
| **1.14.7, stable** | [zip](../../raw/main/BimmerDeck-1.14.7-USB.zip) |
| **1.18.2, test** | [zip](../../raw/main/BimmerDeck-1.18.2-USB.zip) |
| **1.15.1, previous test, CFW 0.12.0** | [zip](../../raw/main/BimmerDeck-1.15.1-USB.zip) |

**You need:** CIC with the wide 8.8" screen and `REMOTE_HMI` coded active.

## Works on

| Car | Body | Engine | Year |
|---|---|---|---|
| **BMW 320d** | E91 | N47D20C | 2012 |
| **BMW 320d** | E90 | N47 | 2010 |
| **BMW 320i** | F30 | N20 | 2012 |
| **BMW 520d** | E61 | N47 | 2010 |
| **BMW M5** | E60 | S85 | 2008 |
| **BMW 530xd** | F11 | N57 | 2011 |
| **BMW 530d** | F10 | N57 | 2010 |
| **BMW 525d** | F10 | N47 | 2012 |
| **BMW 740xd** | F01 | N57 | — |
| **BMW X5 3.0sd** | E70 | M57 | 2008 |
| **BMW X5 40d** | E70 | N57D30B | 2012 |
| **BMW Z4 35is** | E89 | N54 | 2013 |

**[Add your car](../../issues/new?template=a-1-works-en.yml)**

## Features

- Power, torque, boost, temperatures
- Consumption, range, trips and refuelling
- Particulate filter, intake and EGR
- Read and clear faults
- Performance timer
- Dynamics, injectors, battery and alternator
- xDrive for all-wheel-drive cars (xDrive can be switched off until the ignition is switched off)
- Export of trips and logs to the stick
- CarPlay and Android Auto, the RADIO button switches between CarPlay and BimmerDeck
- Strobe for closed areas

**New in the test version:** If the engine data disappears while driving, the program no longer keeps CFW from opening the connection again, so the data should come back by itself. Dynamics now knows the DSC units of the whole E series: E60, E70, E84, E89, E90 xDrive, M3 and M5. Oil temperature is hidden when the car has no sensor for it. EGR health is also there on the F01 740xd and no longer complains without a reason on the F11. The first turns next to CarPlay should be faster.

**Switching xDrive off, test version only:** now also on the F series and while driving. This has not been tried in a car yet. With xDrive off, stability control and ABS may work worse and the DSC lamp may come on. Try it for the first time standing still, in a closed area. The same button switches it on again, and so does switching the ignition off.

**Earlier in the test versions:** The strobe on the E60 and E61 also finds the rings on the outputs of the daytime running lights, and engine data should stay on the screen while the strobe is open. If a pattern needs the low beam and it is off, the program asks for it, on every car. BACK stops at the main screen and no longer leaves BimmerDeck, MENU does. Boost on the Z4 35is should no longer disappear under acceleration. If the engine reports only zeros, the Injectors screen says so. The stick checks its files before installing and names the reason if it cannot install. Also since 1.15: an EGR health screen for diesels: requested and actual valve position over the last minute, the first turn to the particulate filter screen no longer takes a second, the rows of the vehicle status open the right screens, clock and date on every screen (24-hour, 12-hour or hidden, see the settings) and a first try of the strobe for the E60 and E61. CFW 0.12.5: it finds the way to the engine on the E60 and E61 by itself, gives the menu entry an id that 2009 CICs show, and opens the connection again when a control unit stops answering. The stick updates the older CFW 0.12.0 by itself. No CIC restart after the second BACK press, more readings for engines of the E and F series, settings after 1 second, export of trips and logs, the RADIO button works as in 1.14.7 again.

**CarPlay and Android Auto:** everything installs with one program, you tick what you want. CarPlay works by cable or by Wi-Fi with an RTL8821CU USB adapter, Android Auto by cable. When another program is on the screen, only the music goes on and video does not load the CIC. They need your own certificate files (without them you can install BimmerDeck alone): put them into the `certificates` folder next to the program, the names are listed inside.

<details>
<summary><b>All screens</b></summary>

<img src="docs/gif/menu-en.gif" width="49%" alt="Main menu">
<img src="docs/gif/dials-en.gif" width="49%" alt="Sport gauges">
<img src="docs/gif/sensors-en.gif" width="49%" alt="Sensors">
<img src="docs/gif/ready-en.gif" width="49%" alt="Engine readiness">
<img src="docs/gif/trip-en.gif" width="49%" alt="Trip">
<img src="docs/gif/fuel-en.gif" width="49%" alt="Refuelling">
<img src="docs/gif/egr-en.gif" width="49%" alt="Intake and EGR">
<img src="docs/gif/state-en.gif" width="49%" alt="Vehicle status">
<img src="docs/gif/faults-en.gif" width="49%" alt="Fault memory">
<img src="docs/gif/timer-en.gif" width="49%" alt="Performance timer">
<img src="docs/gif/battery-en.gif" width="49%" alt="Battery">
<img src="docs/gif/injectors-en.gif" width="49%" alt="Injectors">
<img src="docs/gif/xdrive-en.gif" width="49%" alt="xDrive">
<img src="docs/gif/strobe-en.gif" width="49%" alt="Strobe">
<img src="docs/gif/editor-en.gif" width="49%" alt="Own strobe pattern">
<img src="docs/gif/settings-en.gif" width="49%" alt="Settings">

The values in the pictures are examples.

</details>

## Installation

1. Run the program and choose a USB stick. **Everything on it will be erased.**
2. While parked, switch the ignition on, wait for the CIC to start and insert the stick.
3. After the restart open "Vehicle information", "BimmerDeck".

Without Windows: unpack the archive to an empty FAT32 stick.

While CarPlay is installed, saving the logs can take a few minutes and the progress bar stands still. Wait for it to finish and do not pull out the stick.

After installing, check the camera and parking display while parked first.

<details>
<summary><b>Controls</b></summary>

- **Turn:** next screen or item
- **Press:** open
- **Hold for 1 second:** settings (2 seconds in 1.14.7)
- **Left or BACK:** go back

</details>

<details>
<summary><b>Remove</b></summary>

Insert a stick prepared from the archive and choose "More", "Remove BimmerDeck". Close the menu of the stick before driving.

</details>

<details>
<summary><b>Strobe: read before use</b></summary>

- Do not use it on public roads.
- Choose the right headlight type first. "Bi-xenon with LED bulbs" only if the factory ballasts have been removed.
- FRM3 and FRM II with index 0E60 are supported.
- Any input stops the flashing.
- Before driving, check while parked that the stalk switches the high beam on. If a headlight stays on, switch the ignition off.

</details>

## Feedback

[Suggest an idea](../../issues/new?template=a-2-idea-en.yml) | [Report a problem](../../issues/new?template=a-3-bug-en.yml)

[Support the project](https://ko-fi.com/bimmerdeck)
