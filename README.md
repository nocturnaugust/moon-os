# Moon OS 🌙

Moon OS is an operating system I'm building from scratch — its own kernel, written in Rust, with a purple crescent-moon desktop. It runs on an HP Stream laptop (Intel Celeron N3060, 4 GB RAM).

## Design

Moon OS is a three-layer system. Everything runs sandboxed at user level, in ring-3 services — the kernel's job is to hand devices to userland drivers and keep the gates. Nothing sits in the kernel that doesn't have to be.

## What's working (Beta)

- Wi-Fi on the built-in Realtek chip, with a WPA2 supplicant written from scratch
- Graphical login and a real file system on its own data partition
- Moon Update: signed over-the-air system updates, applied on reboot
- A self-updating package manager — apps install as small signed downloads
- Apps: Terminal, Files, Settings, Browser, Task Manager, Notes, Packages
- Moon OS Server Edition: a headless build that boots to a shell

## In the works

- A clock that heals itself: if the laptop dies and forgets the date, Moon OS takes the time from the network when it boots — and leaves a good clock alone
- The next beta update: the Packages app finished properly, and Wi-Fi that hunts for your saved network from the moment it boots
- An SSH client, built from scratch like the rest

## Status

Personal project, in beta, under active development. Moon OS has a home on the web now: os.nocturn.lat tells the story, and at moon.nocturn.lat the Beta runs live in your browser — your own session, straight off my home server. No public release yet; it's still being built and tested on one laptop first.
