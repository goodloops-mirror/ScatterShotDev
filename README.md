# ScatterShot

An 8-slot sample instrument by GoodLoops. Point it at your own sample folders, search, or let chance fill the slots, then shape each one.

ScatterShot can be used free of charge; a licence removes the free version's time limit.

**This repository holds no source code.** It is the place for downloads, problem reports and ideas.

![The mixer: eight slots, each with its search term, pitch, gain, equaliser, drive, distortion, envelope, pan and level](screenshot.png)

## What it does

- Eight slots with one sample each, played by MIDI notes you can choose or teach it
- Keys mode: one slot across the whole keyboard, with tuning by ear, pitch wheel and sustain pedal
- Search across your sample folders, even large collections, with a search term per slot
- Random loading, for one slot or all eight, with locks for the ones you want to keep
- Per slot: gain, pitch with fine tuning, envelope with one-shot or gate, 4-band EQ, overdrive, distortion, pan, level and choke groups
- Separate outputs, copy and paste between slots, undo and redo
- Back and forward through the samples each slot has held
- Reverse: play a slot's sample backwards, between the start and end you set
- Passing a project on: collect the samples of a Logic, Bitwig, Reaper or BlazarCore project into one folder, and find them again on another computer
- A manual, installed with the plug-in and opened from its Settings page
- Presets that work on macOS and Linux, sorted into folders as you like, one of which new instances can start with
- Eight built-in presets that fill in the search terms, to get going quickly
- MIDI learn: control the knobs, switches and buttons from your own controller

No samples are included. Presets refer to your files and never contain them.

## Free version and licence

**Your projects are always safe with ScatterShot.** The free version has every feature for 30 minutes after your host loads it. After that, loading and randomising samples, stepping through a slot's history, presets, copying between slots, tuning, reversing and collecting samples are switched off until host restart. So that you cannot lose a sample, clearing a slot is off too. Everything you have made keeps playing exactly as it sounded, and your projects open, save and bounce as before: no noise, no silence, no interruptions. A licence removes the limit. New features work the same way: all of them for the first 30 minutes, and some only with a licence after that. Projects that use them keep playing correctly with or without a licence.

Licences are sold at [good-loops.com/scattershot](https://www.good-loops.com/scattershot). To enter one, open **Settings** → **About** → **Licence**, then type your name and key, or paste the text of your `.license` file and press **Activate**. It is checked on your computer, without going online, and works on all computers you use.

## Requirements

| System | Formats |
|---|---|
| macOS 13 or newer, Apple Silicon or Intel | CLAP, VST3, Audio Unit |
| Linux x86_64 with glibc 2.39 or newer, such as Debian 13 or Linux Mint 22 | CLAP, VST3 |

There is no Windows version.

## Download and install

Releases are listed on this repository's [Releases page](https://github.com/goodloops-mirror/ScatterShotDev/releases).

**macOS:** open the `.pkg` and follow the installer. It installs the CLAP plug-in, the VST3 and the Audio Unit, as you choose, for all users, so you are asked for an administrator's password.

**Linux:** unpack the archive, open a terminal in the unpacked folder and run `sh install.sh`. The CLAP is installed in `~/.clap` and the VST3 in `~/.vst3`.

Then restart your host or rescan its plug-ins.

To remove ScatterShot from a Mac, delete `ScatterShot.clap` in `/Library/Audio/Plug-Ins/CLAP`, `ScatterShot.vst3` in `/Library/Audio/Plug-Ins/VST3`, `ScatterShot.component` in `/Library/Audio/Plug-Ins/Components`, and the folder `/Library/Application Support/GoodLoops`.

## First steps

When you start for the first time, a small card in a corner of the window leads you through the first steps and ticks each one off. **Skip** closes it, and **First steps** on the About page brings it back.

Open **Browser**, add a folder of samples, and load files with a double-click or by dragging them onto a slot. The slots start on MIDI notes 36 to 43 (C1 to G1); change them on the **Settings** page. A right click on a slot opens its menu.

With your samples added, pick a built-in preset such as **GM Set** from the preset menu at the top and press **Random into all slots**.

To use a controller, press **MIDI Learn**, click a control and move a knob on your controller. **Settings** → **MIDI list** shows what is assigned.

## Problems and ideas

In the plug-in, **Settings** → **About** has buttons that fill in your version, system and host. Or [open an issue](https://github.com/goodloops-mirror/ScatterShotDev/issues). You need a GitHub account. For a problem, say:

- the ScatterShot version
- your system and its version, and on Linux whether you use X11 or Wayland
- your host and its version, and whether you use the CLAP, the VST3 or the Audio Unit
- what you did, what you expected and what happened

**Issues are public.** Crash reports and screenshots can show your user name, folder names and sample names: look through them and remove what you do not want to share.

## Terms

Copyright (C) 2026 Hans Hafner. All rights reserved.

- You may use ScatterShot free of charge, with the free version's limit, also for commercial music.
- A licence is for one person, on all computers they use. Its key may not be passed on.
- You may pass on the releases, unchanged and with all their files.
- You may not sell ScatterShot, change or reverse engineer it, or get around its limit, except where the law allows it.
- It comes without any warranty, as far as the law permits.

The full terms are in `LICENSE` in each download. ScatterShot contains work by others under their own licences: see `THIRD-PARTY-NOTICES.txt`.
