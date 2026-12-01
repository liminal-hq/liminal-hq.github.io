---
title: "Afterglow for ReactOS: remastering a desktop without forking it"
date: "2026-11-30"
slug: "afterglow-remaster"
excerpt: "How the Afterglow theme became a full remaster of ReactOS: a build that patches the official image, what it changes, what it doesn't yet prove, and the Quill remix that runs in a browser tab."
tags:
  - "Afterglow"
  - "ReactOS"
  - "Quill"
  - "v86"
  - "Rust"
draft: true
---

Afterglow started as a colour theme for the tools I live in: a terminal UI, VS Code, Midnight Commander and a few others. It's the soft orange, rose and purple that linger on the horizon after the sun goes down, set against a near-black sky. This month it grew a desktop. **Afterglow for ReactOS — unofficial remaster by Liminal HQ Labs** is ReactOS™ 0.4.16 with the Afterglow look applied from end to end, from the boot screen to the sound it makes when you empty the Recycle Bin.

> **Unofficial.** Afterglow for ReactOS is a Liminal HQ Labs project. It is not affiliated with, made, endorsed or supported by the ReactOS project. ReactOS is a trademark of the ReactOS project. Microsoft and Windows are trademarks of their owners.

## Why a desktop

Quill, my small word processor, has a Windows build. I wanted anyone to be able to try it without installing anything, which means a Windows-like system in a browser tab that I'm allowed to share. ReactOS is an open-source operating system built to run Windows programs, and it's licensed under the GPL, so it fits.

Quill ran fine on stock ReactOS, but it looked like a test machine. Afterglow already had a palette, so I asked: how much of a ReactOS desktop could wear it, without changing how ReactOS itself works?

The answer turned out to be most of it.

![Two desktops side by side. On the left, stock ReactOS 0.4.16 with its Nebula wallpaper (an earth-like planet and glowing rings in space), blue icons, a grey taskbar and the version text in the corner. On the right, the Afterglow remaster with a dusk wallpaper, warm folder icons, a near-black taskbar, a gold Start button and the Start menu open with an Afterglow banner down its side](/blog/afterglow-remaster/stock-and-afterglow-desktop.webp)
*Stock ReactOS 0.4.16 on the left and the Afterglow remaster on the right, both captured in an emulator and shown to illustrate what the remaster changes. ReactOS is free software, licensed mainly under the GNU GPL version 2 with some components under other licences; its default wallpaper, Nebula, is by \_twotime under [CC BY 1.0](https://creativecommons.org/licenses/by/1.0/). The ReactOS name is a trademark of the ReactOS project, which is not affiliated with and does not endorse this post or Afterglow.*

## Two repositories, one rule each

The work is split so each fact has one home.

- **[Afterglow](https://github.com/liminal-hq/afterglow-themes)** draws. Every picture is a vector master with a script that renders it to the exact pixel size and colour depth ReactOS expects. Release 0.4.0 brought the ReactOS desktop: a visual style, eight colour schemes (Dusk, Ember, Aurora and Graphite, each dark and light), 14 pointers and two animated ones, 20 wallpapers, the logon, boot and Start art and a 73-icon set. It ships no patched ReactOS file.
- **[ReactOS Liminal](https://github.com/liminal-hq-labs/reactos-liminal)** applies. Its `rl` command takes the official ReactOS 0.4.16 install ISO, checked by SHA-256, and turns it into a finished disk image with no hand step.

A build is a recipe, a TOML file where every input is pinned by hash: the ISO, the Afterglow commit, the screensavers commit and the result each patch is expected to produce. `rl verify` fails when any of them drifts.

## How a remaster is built

`rl install` boots the official disc in a private QEMU machine with no network and runs an unattended install. That takes three to five minutes with KVM. The result is cached as a "golden" disk that is only ever read.

`rl image` copies the golden disk and dresses the copy. The heart of it is a set of patchers, one per family of files. Each patcher reads a stock file, refuses it unless its SHA-256 is exactly the 0.4.16 file it was written for, swaps in Afterglow's art at the same size and format, and checks the result against a pinned sum. If a single byte differs going in or coming out, the build stops.

Where I could, the patched file is a copy under a new name, so the stock file stays on the disk and the way back is one setting:

- **The Start orb and menu banner** go into `agexplorer.exe`, a copy of Explorer. One registry value picks it as the shell.
- **The logon banner and bar** go into `agmsgina.dll`, a copy of the logon library, with the same kind of switch. Its text reads "for ReactOS · unofficial remaster", and none of our art uses the ReactOS logo.
- **The boot logo** goes into `agntoskr.exe`, a copy of the kernel. The boot menu's first entry, "ReactOS (Afterglow)", starts it, and the stock "ReactOS" entry stays one keypress down. The logo had to fit a 16-colour slot of 16,504 bytes; compressed, it takes 11,288.
- **The icons and dialog pictures** are written into copies of `shell32.dll` and the other system files that hold them. The latest round covers 177 icon groups and 66 bitmaps, from Control Panel and Folder Options to the Shut Down dialog and the card faces in the games. Where Afterglow has no art yet, ReactOS's own icon stays, and a coverage report lists each one with the reason.
- **The pointers** need a patched `user32.dll`, because ReactOS 0.4.16 doesn't load pointer schemes from the registry.

One fix was more detailed than I expected. On every cold boot the screen flashed ReactOS's stock blue for about half a second before the desktop appeared. No registry setting reaches that screen, because it's drawn from a colour table compiled into `win32k.sys`. The `afterglow.colours` patcher writes the Afterglow colours into that table. A test boots the image, captures frames every 20 milliseconds, and fails if the stock blue shows up.

After the patchers come the wallpapers (all 20, listed in Display Properties by name), the colour scheme and settings, English (Canada) regional defaults with 24-hour time, and a licence step. Every image carries `LICENSES/`, `NOTICE.txt` and `CHANGES.txt` at the root of the disk. `CHANGES.txt` lists each patched file with its hash before and after.

## Sound, savers and a fetch command

The remaster also has its own sound scheme. Its 18 files are synthesized by a small Python module from sine partials, envelopes and a seeded noise source, with no samples or recordings. Arriving sounds rise and leaving sounds fall. The whole set is 590 KB, and because the generator is deterministic, a test rebuilds the files and checks their hashes.

The screensavers come from [Afterglow Screensavers](https://github.com/liminal-hq-labs/afterglow-savers), built from source at a pinned commit: Ink, Twilight, Cracktro, Maze and a Collection that cycles through them. Each one is a small `no_std` Rust program that draws on the CPU, with no OpenGL. None is switched on by default; they're listed in Display Properties for you to pick.

![A small painted planet in orange, violet and cream, glowing against a dark starfield, with a sun to the right and a moon at the edge](/blog/afterglow-remaster/twilight-saver.webp)
*Afterglow Twilight running in the ReactOS guest.*

Then there's `afterfetch`, a neofetch-style command that prints an Afterglow sunset beside the system facts. It's an 8.5 KB Rust program with no C runtime, built when the image is built. Typing `neofetch` runs it too.

![A ReactOS command prompt in Afterglow colours showing afterfetch: a pixel sunset over water on the left and the OS, kernel, uptime, memory, display and shell on the right, with rows of colour swatches](/blog/afterglow-remaster/afterfetch.webp)
*`afterfetch` in the full image.*

## The honest limits

The remaster is a set of patched resources, not a fork. ReactOS Liminal changes no ReactOS source, and the code that draws windows, menus and buttons is ReactOS's own; Afterglow is a visual style it loads, plus pictures swapped into resources. Any source-level change would live in a separate folder under the GPL, but nothing has needed one yet.

Here is what is not proven yet:

- **Emulators only.** Every screenshot comes from QEMU or v86. Nothing has been run on a physical machine.
- **No release yet.** The build and release workflows are written but haven't been run for a release, and nothing has been published.
- **No install disc.** `rl iso` can rebuild the official disc with the licence files added. Without a themed Setup, though, that's a stock disc with a few text files on it, so it waits.
- **Licences to confirm.** The component licence table comes from ReactOS's own documentation and will be checked file by file against the 0.4.16 source before any release.
- **One build of ReactOS.** Each patcher accepts exactly one file. A new ReactOS release means new hashes, and a patcher that doesn't recognise its file refuses to run rather than guessing.

## The Quill remix, in a browser tab

The Quill remix is Quill's own recipe on top of ReactOS Liminal's compact image, which leaves out the web browser engine and the games. It adds Quill's 32-bit build, the Windows 3.x build running under WineVDM, a demo letter, a wallpaper named Quill Afterglow, Print to PDF, and one more saver, Quill Ghostwriter: a document that writes itself.

![The Afterglow desktop at 1024 by 768: the Quill Afterglow wallpaper at dusk, Quill open on a letter that begins "Hi, this is Quill", the Start menu open with a navy "Afterglow" banner down its side and warm icons for Programs, Documents, Settings, Search, Help and Support, Run, Log Off and Shut Down, a near-black taskbar with a gold Start button and the tray at the right](/blog/afterglow-remaster/afterglow-desktop.webp)
*The Quill remix as a visitor sees it: Quill open on its demo letter over the Quill Afterglow wallpaper, with the Start menu open. Captured from the demo page in an emulator at 1024 by 768.*

It runs in [v86](https://github.com/copy/v86), an x86 emulator in JavaScript and WebAssembly. The disk is split into 512 compressed parts that the page fetches as the guest reads them: 53 MB in all, most of the parts empty. A 14.6 MB saved state brings the desktop back with Quill already open. In the latest headless check, that restore took 0.33 seconds.

![The Quill on ReactOS web page: a short introduction, buttons for Start, Full screen, Reset, Stop, Sound and Microphone, a clipboard status chip, buttons to shut down the PC and insert the Host Link Kit CD, and below them the Afterglow desktop with Quill open on a letter that begins "Hi, this is Quill"](/blog/afterglow-remaster/quill-remix-demo-page.webp)
*The demo page running locally, with the saved desktop restored.*

**Sound.** v86 has no sound card that ReactOS can drive, so the page adds one: a model of an Intel AC'97 card, registered from the page, with ReactOS's own `ac97.sys` driving it. v86 itself is unchanged. On a fresh machine, ReactOS took 30 to 60 seconds after the desktop appeared to install the card's driver. The image now carries the registry state that install would write, captured from a real first boot in v86 rather than written by hand, so the card is ready straight away. Sound starts at 70 percent and the microphone stays off until you turn it on; nothing it hears leaves the tab.

**The host link.** VMware Tools and VirtualBox Guest Additions connect a guest to its hypervisor. [v86 Host Link](https://github.com/liminal-hq-labs/v86-host-link) does the same from the browser's side, over nothing but the guest's first serial port. The page and a small helper in the guest, `HOSTLINK.EXE`, exchange checksummed packets. The first job is a shared clipboard for plain text, formatted text and pictures. Copy in ReactOS and it lands on your computer's clipboard; paste on the page and it lands in the guest.

![Notepad in the Afterglow remaster with one line pasted in from the web page: café, an em dash, a smiley face, 5 and a euro sign](/blog/afterglow-remaster/clipboard-paste.webp)
*Text pasted from the page into Notepad, accents and symbols intact.*

The **Host Link Kit** is a CD the page can insert. Its setup installs the helper, its modules and a tray tool. With the kit installed, the page can read the guest's sound card state and volume, play a test sound, show system information and the helper's log, and ask the PC to shut down. The tray icon shows whether the link is up.

![The Afterglow taskbar tray at eight times size: a speaker, a power plug, a network icon, a green connector plug that marks the host link, the EN language indicator and the clock](/blog/afterglow-remaster/tray-icons.webp)
*The tray at eight times size. The green plug is the host link, connected.*

Everything stays in the tab. In the checks, the page made no requests outside its own address, and the clipboard is forgotten when you stop the machine.

## Licensing and credit

ReactOS Liminal's code, recipes and docs are Apache-2.0 or MIT, at your option, and so are Afterglow's art, the screensavers, the sounds and the host link. ReactOS keeps its own licences: mostly GPL-2.0-or-later, with LGPL for the parts that come from Wine and a long list of third-party components. A built image says so in its `NOTICE.txt`, ships the licence texts, and points to the corresponding source by tag and commit.

None of this exists without other people's work. [ReactOS](https://reactos.org/) is decades of patient effort to build an open Windows-compatible system, and this project only dresses what they made. [v86](https://github.com/copy/v86) runs it in the browser. [WineVDM](https://github.com/otya128/winevdm) runs the 16-bit Quill inside it. QEMU builds every image. Quill's DOS demo, a separate page, runs FreeDOS through [js-dos](https://js-dos.com/).

## What's next

- **Setup theming**, so the installer wears Afterglow too. That's what the install disc is waiting for.
- **The first ReactOS Liminal release**: disk parts, checksums, the build manifest, the licences page and the source.
- **The Quill demo going public** at labs.liminalhq.ca/quill/, after a look in real browsers. It's coming, but it isn't live yet.
- **Host link guests beyond ReactOS**: Windows 95 to XP, Linux and Windows 3.x.

Until then, the remaster lives in its repositories, where every step from the official ISO to the finished image is code you can read and rebuild.
