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

A *Rubber Ducky* is the famous "malicious USB" tool: plug it into a machine and it types pre-written commands at superhuman speed. The idea behind my version was simple — build one from a **Raspberry Pi Pico W**, which can act as a programmable USB HID device, and make it do more than type: when plugged in, it should open a **reverse shell** back to a machine I control.

This post walks through the design, the attack scenario, and the two problems that forced the most interesting decisions.

## The BadUSB idea

USB devices can be reprogrammed to impersonate other devices. A *BadUSB* exploits this: a device disguised as an ordinary peripheral — a keyboard, say — quietly executes commands on whatever it is plugged into. The Rubber Ducky, the Flipper Zero, and the Pico Ducky all live in this category.

The attack model matters: BadUSB needs **physical access**. Anyone who can plug something into a machine for a few seconds owns that machine's keyboard, and therefore its trust.

## Why the Pico W, and why C++

The Pico W was the obvious choice because the RP2040 can enumerate as a USB HID device — the microcontroller *is* the keyboard, no host driver needed.

The software choice was less obvious. MicroPython is the usual way to program a Pico, but after benchmarking payload injection I moved to C++ with the Arduino-Pico core:

| Framework | Time to inject a 259-character payload |
|---|---|
| MicroPython | ~5 seconds |
| Arduino / C++ | ~2 seconds |

That difference is the point: five seconds is long enough for someone to glance over and wonder; two is not. C++ also made the custom behavior below — multiple payloads, layout switching, an editable config file — much easier to implement.

## What it can do

The firmware ([source on GitHub](https://github.com/MedAziz218/pico-ducky)) supports:

- **Up to 3 payloads**, selectable by how many times you press the BOOTSEL button: short press fires payload 1, double press payload 2, triple press payload 3.
- **QWERTY and AZERTY layouts**, switched with a long press.
- **Editing payloads without recompiling.** A short-then-long press drops the Pico into setup mode: it mounts as a USB flash drive with a `config.txt` you can edit on any machine, then unplug and go.

![Pico Ducky injecting a payload](demo.gif)

Injection works by typing into the victim's *Run Command* window (Win+R): quiet, and it works over whatever happens to be on screen — but it assumes Run isn't disabled by policy, and it doesn't solve keyboard layout. That's problem two.

## The full attack: a reverse shell from the cloud

Typing commands is nice, but the real goal was persistent access. The chain looks like this:

1. Gain physical access to the victim machine.
2. Plug in the Pico Ducky; it injects its payload in under two seconds.
3. The payload downloads and executes the **CHIMERA** reverse-shell script, which punches a shell out to a listener — no inbound ports needed, so firewalls rarely object.
4. The listener is an **Azure VM** with a static IP, always on.
5. From anywhere, SSH into the Azure VM and use the shell it holds on the victim.

Pull the ducky out and walk away — everything after step 2 runs by itself. BadUSB is a real attack, though: use it only on hardware you own or are authorized to test.

## Two problems worth writing about

**The attacker's IP keeps changing.** A reverse shell needs a stable address to call home, and a laptop on hotel Wi-Fi doesn't have one — hence the VM. The setup-mode flash drive is the fallback for the rare case the payload itself must change.

**The victim's keyboard layout is unknown.** A ducky that types `calc` on an AZERTY machine types something else entirely, and the Pico cannot detect the host's layout. The fix is hardware-cheap: a long press toggles QWERTY ↔ AZERTY on the device itself, at the cost of one button gesture before the attack.

## Testing

During development I used harmless payloads — one changes the desktop wallpaper, one opens the calculator — so every failed flash was obvious without side effects. The final attack chain was validated end-to-end in virtual machines — never on a machine I didn't own.

## Takeaways

- A $4 microcontroller plus 200 lines of C++ reproduces most of what a $200 Rubber Ducky does.
- The benchmark decided the architecture: 5s vs 2s is the difference between a trick and a tool.
- The hard parts were never the HID typing — they were *where the shell calls home* and *what language the victim thinks in*.

The full report, schematic, and code are in the [pico-ducky repository](https://github.com/MedAziz218/pico-ducky).