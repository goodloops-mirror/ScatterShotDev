# ScatterShot

An 8-slot sample instrument by GoodLoops. Point it at your own sample folders, search, or let chance fill the slots, then shape each one.

ScatterShot is free to use. It is still before version 1.0, so expect rough edges and keep copies of projects that matter.

**This repository holds no source code.** It is the place for downloads, problem reports and ideas.

![The mixer: eight slots, each with its sample, search term, pitch, gain, equaliser, drive, distortion, pan and level](screenshot.png)

## What it does

- Eight slots with one sample each, played by MIDI notes you can choose or teach it
- Search across your sample folders, even large collections, with a search term per slot
- Random loading, for one slot or all eight, with locks for the ones you want to keep
- Per slot: gain, pitch, 4-band EQ, overdrive, distortion, pan, level and choke groups
- Separate outputs, copy and paste between slots, undo and redo
- Presets that work on macOS and Linux

No samples are included. Presets refer to your files and never contain them.

## Requirements

| System | Formats |
|---|---|
| macOS 13 or newer, Apple Silicon | CLAP, Audio Unit |
| Linux x86_64 with glibc 2.39 or newer, such as Debian 13 or Linux Mint 22 | CLAP |

There is no Windows version and no Intel Mac version.

## Download and install

Releases are listed on this repository's [Releases page](https://github.com/goodloops-mirror/ScatterShotDev/releases). Until 1.0, each is marked as a pre-release.

Unpack the file for your system, open a terminal in the unpacked folder and run:

```bash
sh install.sh
```

Then restart your host or rescan its plug-ins.

- **macOS:** both plug-ins are installed for all users, so you are asked for an administrator's password. Run the script without `sudo`.
- **Linux:** the CLAP is installed in `~/.clap`.

### macOS says it cannot verify ScatterShot

The builds are not yet signed with an Apple Developer ID or notarised, so macOS may refuse to load a downloaded copy. If it does, and you got it from here, open Terminal after installing and run:

```bash
sudo xattr -dr com.apple.quarantine /Library/Audio/Plug-Ins/CLAP/ScatterShot.clap /Library/Audio/Plug-Ins/Components/ScatterShot.component
```

It asks for your password and removes the "downloaded from the internet" mark from the two ScatterShot plug-ins, and from nothing else. Then restart your host.

## First steps

When you start for the first time, a small card in a corner of the window leads you through the first steps and ticks each one off. **Skip** closes it, and **First steps** on the About page brings it back.

Open **Browser**, add a folder of samples, and load files with a double-click or by dragging them onto a slot. The slots start on MIDI notes 36 to 43 (C1 to G1); change them on the **Settings** page. A right click on a slot opens its menu.

## Problems and ideas

In the plug-in, **Settings** → **About** has buttons that fill in your version, system and host. Or [open an issue](https://github.com/goodloops-mirror/ScatterShotDev/issues). You need a GitHub account. For a problem, say:

- the ScatterShot version
- your system and its version, and on Linux whether you use X11 or Wayland
- your host and its version, and whether you use the CLAP or the Audio Unit
- what you did, what you expected and what happened

**Issues are public.** Crash reports and screenshots can show your user name, folder names and sample names: look through them and remove what you do not want to share.

## Terms

Copyright (C) 2026 Hans Hafner. All rights reserved.

- You may use ScatterShot free of charge, also for commercial music.
- You may pass on the free releases, unchanged and with all their files.
- You may not sell ScatterShot, nor change or reverse engineer it, except where the law allows it.
- It comes without any warranty, as far as the law permits.

A later paid version may have other terms. ScatterShot contains work by others under their own licences: see `THIRD-PARTY-NOTICES.txt` in each download.
