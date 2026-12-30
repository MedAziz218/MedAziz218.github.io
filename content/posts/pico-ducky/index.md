---
title: "Pico Ducky: a BadUSB rubber ducky on a Pico W"
slug: pico-ducky
date: 2026-12-30
draft: false
summary: "Building my own Rubber Ducky from a Raspberry Pi Pico W: USB HID injection, a reverse shell attack, and the problems that shaped the design."
tags: ["Raspberry Pi Pico", "C++", "Cybersecurity", "USB HID"]
categories: ["Project notes"]
feature: feature.png
---

![The Pico Ducky wired up and ready](feature.png)

A *Rubber Ducky* is the famous "malicious USB" tool: plug it into a machine and it types pre-written commands at superhuman speed. My version is built on a Raspberry Pi Pico W, which can act as a programmable USB HID device. The goal was to make it do more than type: when plugged in, it should open a reverse shell back to a machine I control.

## The BadUSB idea

USB devices can be reprogrammed to impersonate other devices. A *BadUSB* exploits this: a device disguised as an ordinary peripheral (a keyboard, say) quietly runs commands on whatever it is plugged into. The Rubber Ducky, the Flipper Zero and the Pico Ducky all live in this category.

The attack model matters: BadUSB needs physical access. Anyone who can plug something into a machine for a few seconds owns that machine's keyboard, which is most of its trust.

## Why the Pico W, and why C++

The Pico W was the obvious choice because the RP2040 can enumerate as a USB HID device. The microcontroller is the keyboard; no host driver needed.

The software choice was less obvious. I started in MicroPython, the usual way to program a Pico, and it was too slow: about five seconds to inject a 259-character payload. So I moved to C++ with the Arduino-Pico core:

| Framework | Time to inject a 259-character payload |
|---|---|
| MicroPython | ~5 seconds |
| Arduino / C++ | ~2 seconds |

C++ also made the custom behavior below (multiple payloads, layout switching, an editable config file) easier to implement. It also arrived with a surprise: the Pico turned out to be too fast for some hosts, which is its own fight, below.

## What it can do

The firmware ([source on GitHub](https://github.com/MedAziz218/pico-ducky)) supports:

- Up to 3 payloads, selectable by how many times you press the BOOTSEL button: short press fires payload 1, double press payload 2, triple press payload 3.
- QWERTY and AZERTY layouts, switched with a long press.
- Editing payloads without recompiling. A short-then-long press drops the Pico into setup mode: it mounts as a USB flash drive with a `config.txt` you can edit on any machine, then unplug and go.

![Pico Ducky injecting a payload](demo.gif)

Injection works by typing into the victim's Run Command window (Win+R). It's quiet and works over whatever is on screen, but it assumes Run isn't disabled by policy, and it doesn't solve keyboard layout, which is its own fight, below.

## The full attack: a reverse shell from the cloud

Typing commands is nice, but the real goal was persistent access. The chain looks like this:

1. Gain physical access to the victim machine.
2. Plug in the Pico Ducky; it injects its payload in under two seconds.
3. The payload downloads and executes the CHIMERA reverse-shell script, which punches a shell out to a listener. No inbound ports needed, so firewalls rarely object.
4. The listener is an Azure VM with a static IP, always on.
5. From anywhere, SSH into the Azure VM and use the shell it holds on the victim.

After that the ducky is out and everything runs by itself. BadUSB is a real attack though, so use it only on hardware you own or are authorized to test.

## What took the most time

Not the attack chain, and not the cloud listener. My project report files the changing-IP problem under "difficulties faced", and it is a real one. But what ate the most time was making the Pico behave as a keyboard in the first place: one that types on the right layout, never drops a character, and doubles as a flash drive when you need to edit it.

**The layout.** A USB HID keyboard doesn't send characters, it sends scancodes, and the character-to-scancode mapping lives in the device. The firmware carries two ASCII-to-keycode tables (QWERTY with numpad, and French/AZERTY with numpad), and a long press switches between them. The Pico cannot ask the host which layout it's using, so both tables have to be right, punctuation and numpad included.

**The speed.** Two ways to be wrong. MicroPython's ~5 seconds is long enough for someone to look over and wonder what happened. C++ ran the other way: at raw speed the victim machine dropped keystrokes mid-payload. The shipped firmware sits between the two errors: a per-key delay tuned by hand until a 259-character payload went through intact, which is what the ~2 seconds in the table above measures. Fast enough to look superhuman, slow enough that nothing is lost.

**The mass storage trick.** Editing a payload by recompiling and reflashing is a miserable loop, so the firmware can also show up as a USB flash drive (the setup mode above). Getting that same $4 chip to play two USB personalities (HID keyboard and mass storage) and switch between them without confusing the host took real time. There's a whole `msc.ino` in the repo for it.

## The other problem

**The attacker's IP keeps changing.** A reverse shell needs a stable address to call home, and a laptop on hotel Wi-Fi doesn't have one. That's what the VM is for. The setup-mode flash drive is the fallback for the rare case the payload itself must change.

## Testing

During development I used harmless payloads (one changes the desktop wallpaper, one opens the calculator), so a failed flash was obvious without side effects. The final attack chain was validated end to end in virtual machines; I never tested it on a machine I didn't own.

## Takeaways

- A $4 microcontroller plus 200 lines of C++ reproduces most of what a $200 Rubber Ducky does.
- I started in MicroPython (too slow) and then throttled C++ (too fast). The shipped speed sits between the two errors.
- The hard part was never the idea or the cloud. It was making a $4 chip type every character, on any layout, without dropping one, and to double as a flash drive when you need to edit it.

The full report, schematic and code are in the [pico-ducky repository](https://github.com/MedAziz218/pico-ducky).