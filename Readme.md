# REAPER JSFX MIDI Tools 🎹

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![REAPER](https://img.shields.io/badge/REAPER-JSFX-23a938.svg)
![Author](https://img.shields.io/badge/Author-Martín_Alfredo_Dumont-blue.svg)
![GitHub Profile](https://img.shields.io/badge/GitHub-martdumo-181717.svg?logo=github)

A collection of custom, highly optimized JSFX MIDI plugins for Cockos REAPER. These tools are designed to solve specific MIDI workflow issues, improve live performance feel, and expand routing capabilities.

## 📦 Included Plugins

### 1. Smart Delayed Note Release (`Smart_Note_Release.jsfx`)
A MIDI utility that creates a natural release tail for MIDI instruments without relying on the VST's internal release. 

**How it works:**
Instead of sending a `NOTE OFF` immediately when you release a key, it holds the message for a user-defined time (in milliseconds). 
If a new `NOTE ON` for the **same note** is received during this hold time, the script smartly sends the pending `NOTE OFF` immediately and lets the new `NOTE ON` pass.

**Why is this useful?**
- Prevents "hanging notes" (MIDI stuck notes).
- Avoids weird overlaps and fake polyphony bugs.
- Cleans up the voice state *before* a retrigger.
- Makes instruments (especially pianos, strings, pads, and synth leads) feel much more human, with a natural release, short sustain, and smooth legato.

### 2. CC64 to Kick Trigger (`CC64_to_Kick_Trigger.jsfx`)
Converts Continuous Controller (CC) messages—like a Sustain Pedal (CC 64)—into MIDI Notes (e.g., a Kick Drum on note 36).

**The Auto-Kill Feature (Why it's necessary):**
In the MIDI protocol, a standard note requires **two** distinct signals to function correctly: a `NOTE ON` (to start sounding) and a `NOTE OFF` (to stop). 
However, a sustain pedal or a CC controller only sends an absolute value (a trigger state: pressed or not pressed), not a duration. 
If we simply map a CC to a `NOTE ON`, the sampler or synth will play the note and hold it infinitely. 
This script includes a built-in timer (Auto-Kill) that automatically generates and sends the missing `NOTE OFF` message after a customizable number of milliseconds, ensuring your kick drum (or any mapped note) behaves perfectly without hanging.

## 🛠️ Installation

1. Open REAPER.
2. In the top menu, go to **Options** > **Show REAPER resource path in explorer/finder...**
3. Navigate into the `Effects` folder.
4. *(Recommended)* Create a subfolder named `midi` (if it doesn't exist) to keep things tidy.
5. Drop the `.jsfx` files from this repository into that folder.
6. Go back to REAPER, open the FX Browser, right-click anywhere in the list, and select **Scan for new plugins** (or press `F5`).
7. You can now find them in the FX Browser by searching for their names!

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

Created by **Martín Alfredo Dumont** ([@martdumo](https://github.com/martdumo)).