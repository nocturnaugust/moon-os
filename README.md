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

- Moving the desktop itself into userland (moondesk)
- An SSH client, built from scratch like the rest

## Status

Personal project, in beta, under active development. No downloads yet — it's being built and tested on one laptop first.
