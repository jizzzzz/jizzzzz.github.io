---
layout: post
title: "A Windows keyboard and mouse on a Raspberry Pi under Wayland, without VNC"
description: "How PiLink shares a PC's keyboard, mouse, clipboard and files with a Raspberry Pi: input through the kernel's uinput so any Wayland compositor works, a packet format that cannot lose or stick keys on Wi-Fi, and pairing with a code and a fingerprint."
date: 2026-12-10
---

Raspberry Pi OS now runs Wayland by default. That is a problem for the classic way of using one keyboard and mouse
across a PC and a Pi: software KVMs in the Synergy family were built around X11, where any program can inject input.
Under Wayland the compositor decides who may type, and each compositor has its own answer.

[PiLink](https://github.com/jizzzzz/pilink) side-steps that question. With the Windows app,
[Pi Remote](https://github.com/jizzzzz/PiRemote), you push the PC's mouse past the screen edge and it carries on
across the Pi's own desktop, the keyboard follows, and copied text and files move both ways. This post covers the
three design decisions that made it work.

## 1. Inject input below the display server

The Pi side creates a virtual keyboard and mouse with the kernel's `/dev/uinput`. To the system it looks like a USB
keyboard was plugged in, so the events go through the normal input stack:

- any Wayland compositor (labwc on Raspberry Pi OS, wayfire, sway, GNOME, KDE) receives them with no portal or
  protocol extension;
- X11 and the text console work the same way;
- there is nothing compositor-specific to maintain.

The cost is a permission: the user needs write access to `/dev/uinput`. The installer adds a udev rule with sudo,
and only if the user can't already create input devices. Everything else runs as a normal user service.

## 2. Make lost packets harmless

Input runs over UDP, because a mouse that waits for a TCP retransmit feels broken. Wi-Fi loses packets, and the
classic failure on a lossy link is a key that went down but never came back up: a stuck Shift or a repeating
letter. Each input packet therefore carries the **whole state**, not only what changed:

```
pointer x, y        absolute, 0..65535
wheel totals        running totals, so a lost packet loses no scroll
buttons             what is held right now
last 8 key events   each with a sequence number
keys held down      up to 16 evdev codes
```

The Pi applies key events whose sequence number it hasn't applied yet, then corrects its state against the
held-keys list. A dropped packet costs nothing, because the next one repeats it. While sharing is active the PC sends
at least every 250 ms, and if the Pi hears nothing for 3 seconds it releases every key and button. A PC that crashes
or walks out of Wi-Fi range cannot leave a key held down on the Pi.

## 3. Pair once, then stay silent to everyone else

Something that types into your desktop has to be locked down:

- **Pairing:** the Pi shows a 4-digit code, you type it on the PC, then both screens show the same fingerprint
  (like `7F3A-92C1-0B8E-D45F`) and you confirm on both sides. Three wrong codes lock pairing for a minute.
- **Every connection** starts with a mutual Ed25519 handshake. Traffic is encrypted with ChaCha20-Poly1305 with
  replay protection, and keys rotate every 2 minutes.
- **Once a PC is paired, the Pi does not answer** anything it hasn't paired with: a stranger probing port 4260 gets no reply to discovery or handshakes.
- **No fixed IP:** the PC finds the Pi by IPv6 link-local multicast and IPv4 broadcast, and the connection follows
  the device's key, not its address. A DHCP change is not a reconfiguration.

The protocol is [documented](https://github.com/jizzzzz/pilink/blob/main/docs/PROTOCOL.md) with test vectors, so
writing a client for macOS or Linux does not require reading the Windows code.

## What it doesn't do

- The PC side is Windows only for now.
- The clipboard is text only (up to 1 MiB). On X11 it goes PC to Pi only; on Wayland it goes both ways.
- Nothing is streamed: you look at the Pi's own monitor. To reach a Pi you can't see, use a remote desktop tool.

There is a fuller [comparison with Deskflow, Input Leap, RustDesk, Raspberry Pi Connect and
others](https://jizzzzz.github.io/PiRemote/comparison.html).

## Try it

1. On Windows, run the [installer](https://github.com/jizzzzz/PiRemote/releases/latest). It needs no admin rights.
2. On the Pi:

   ```sh
   git clone https://github.com/jizzzzz/pilink && cd pilink && ./install.sh
   ```

3. Click **Find devices**, then **Pair**, on the PC.

Both sides are MIT licensed. If something doesn't work on your Pi or desktop, say so in the
[discussion](https://github.com/jizzzzz/PiRemote/discussions/1) or [open an issue](https://github.com/jizzzzz/pilink/issues).
Reports from compositors other than labwc are especially useful.

<small>Parts of PiLink and this post were written with AI assistance (Claude Code) and reviewed by me.</small>
