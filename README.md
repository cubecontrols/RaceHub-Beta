# Cube Controls Race Hub — Beta Downloads

This repository distributes beta binaries and instructions for **Phoenix, Astra and Vega**. Development source code, personal profiles and tester contact information are not included.

## Vega — plugin only, 4 December 2026

[Open the Vega plugin download](https://github.com/cubecontrols/RaceHub-Beta/releases/tag/vega-plugin-beta-2026-12-04).

Choose **CubeControls_RaceHub_Vega_Plugin_Beta_2026-12-04.zip** under Assets. This package contains only the two compiled plugin DLLs, English/Italian instructions, licence notice and checksums. **No firmware, development sources or personal settings are included.** A compatible existing Vega firmware is required for advanced features; this download does not update it.

Read **LEGGIMI.txt** or **README-FIRST.txt** after extraction. Fully exit SimHub and back up your plugin files and settings before copying both DLLs. The complete physical encoder speed/page test matrix remains open; report missed/duplicate inputs, particularly fast backwards rotation on the left front encoder. See this release's notes for its verification status and testing instructions.

## Phoenix and Astra — 27 November 2026

[Open the latest beta download](https://github.com/cubecontrols/RaceHub-Beta/releases/tag/beta-2026-11-27).

Under **Assets**, download **CubeControls_RaceHub_Beta_Phoenix_Astra_2026-11-27.zip**. No GitHub account is required. Do not select the automatically generated Source code archives: they contain only this download page.

The update includes new Phoenix firmware for normal four-encoder Dynamic Encoder pages and a separate native Automobilista 2 compatibility map, automatic AMS2 saved Primary/Secondary import, corrected ABS/TC SmartRing range and software-tested ERS modes. Other supported game profiles retain their configuration. Astra firmware is unchanged; Astra does not have Phoenix SmartRing rings. Vega firmware is not included.

AMS2 uses a 64-input compatibility map: six native encoders on page 1, two selected encoders on each of pages 2–6, clutch digital outputs 63/64, and analogue clutch retained. Separate short/long split is disabled only in AMS2. Fuel Mapping and anti-roll-bar numeric settings are not exported in the supported telemetry; their recognized assignments do not create a level display. Physical ERS testing remains open.

## Phoenix/Astra installation

Extract the ZIP and read **README-FIRST.txt** or **LEGGIMI-ITALIANO.md** before installing. Fully close the game and SimHub, including its tray process, and back up plugin files, wheel profiles and calibration. Copy both plugin DLLs. Use only the firmware for your own wheel model through its supported updater; do not mass erase. Phoenix requires the new firmware for the new routing features. Astra does not require a new flash merely to update this plugin.

Phoenix: disable the standard Phoenix lighting manager after updating and before using Race Hub Experimental, to avoid competing managers. In AMS2's main menu enable Project CARS 2 shared memory and restart the game. Read the included setup instructions and full test checklist.

## Phoenix/Astra verification and feedback

The plugin and Phoenix image match the installed/tested development checkpoint. Software build/regression checks passed. Physical tests confirmed automatic import, ABS/Brake Bias ring response and ten usable/two unused LEDs. ERS physical testing, exhaustive page/clutch combinations and individual flag scenarios remain open.

A local Microsoft Defender custom scan of this new ZIP completed without a relevant detection. File checksums and third-party notices are included. This does not guarantee a file is safe; report any security warning without disabling protection. Google Drive's earlier restriction/review concerned the previous archive and is not claimed resolved by this release.

Please report build, wheel model/variant, firmware, game/car, exact steps, expected and observed results. Report successful checks too. Do not publish personal information, contact lists or private device logs in issues.

[Previous beta — 25 November 2026](https://github.com/cubecontrols/RaceHub-Beta/releases/tag/beta-2026-11-25) remains available. No open-source licence to Cube Controls development code is granted by this binary download repository; third-party licence notices are supplied where applicable.
