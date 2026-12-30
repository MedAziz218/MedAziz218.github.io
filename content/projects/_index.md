---
title: "Projects"
showDate: false
showReadingTime: false
---

Things I build on my own time, grouped by what they are. One gets the top slot because I like it the most.

## Featured

### Pico Ducky 🦆

![The Pico Ducky](pico-ducky.png)

A Rubber Ducky clone on a Raspberry Pi Pico W, written in C++. It holds up to three payloads, switches between QWERTY and AZERTY, and you can edit payloads over USB without recompiling. It also does a full BadUSB attack: plug it in and it opens a reverse shell to an Azure VM I keep running.

`C++` `Arduino-Pico` `USB HID` `BadUSB`

[Code](https://github.com/MedAziz218/pico-ducky) · [Read the write-up →](/posts/pico-ducky/)

## Embedded Linux & Yocto

- **[meta-stereolabs](https://github.com/MedAziz218/meta-stereolabs)**: Yocto layer for Stereolabs ZED stereo cameras on Jetson boards (ZED SDK, pyzed, and the ZED ROS 2 wrapper on top of meta-tegra). `BitBake` `Yocto` `ROS 2`
- **[jetson-image](https://github.com/MedAziz218/jetson-image)** (fork): minimalist Ubuntu images for Jetson boards, built with Podman and just. The official images are heavy, so these save disk and memory on the board. `Yocto` `L4T 32.x-36.x`
- **[linux-jammy-nvidia-tegra](https://github.com/MedAziz218/linux-jammy-nvidia-tegra)**: OE4T's Jetson kernel with a branch carrying PREEMPT_RT patches, for real-time experiments. `Linux kernel` `RT`
- **[yocto-from-scratch](https://github.com/MedAziz218/yocto-from-scratch)**: my notes and exercises going through Yocto from the basics up.

## Robotics

- **[boujom3a-linefollower-robot](https://github.com/MedAziz218/boujom3a-linefollower-robot)**: the line-following robot I built and programmed for the Esprit competition. `C++` `ESP32`
- **RoboCup scoreboards**: live scoreboards for the RoboCup events at ENSI, built in Svelte: [robocup8-livescores](https://github.com/MedAziz218/robocup8-livescores), [robocup7-LiveScores](https://github.com/MedAziz218/robocup7-LiveScores), [robocup-live-scoreboard](https://github.com/MedAziz218/robocup-live-scoreboard).
- **[RTRobotControlUI](https://github.com/MedAziz218/RTRobotControlUI)**: remote control of a robot with live camera streaming; the interface from my Focus internship on WebRTC robot control. `Python` `WebRTC`
- **[MotionCanvas-LineFollowerAnimation](https://github.com/MedAziz218/MotionCanvas-LineFollowerAnimation)**: a motion-canvas animation of the RoboCup line-follower challenge. `TypeScript`

## Firmware & microcontrollers

- **[FPGA-VHDL-Projects](https://github.com/MedAziz218/FPGA-VHDL-Projects)**: counters, shift registers, state machines and VGA experiments in VHDL, simulated in ModelSim and synthesized for a MAX10 DE10-Lite board.
- **[Encrypted-ESP32-Comms](https://github.com/MedAziz218/Encrypted-ESP32-Comms)**: encrypted communication over ESP32.
- **[esp-now-test](https://github.com/MedAziz218/esp-now-test)**: ESP-NOW wireless experiments in C++.

## Tools & experiments

- **[Stock-Manager](https://github.com/MedAziz218/Stock-Manager)**: a CLI that helps store owners manage stock: products, levels and a history of every operation, persisted to CSV. Built with a team. [Live site](https://medaziz218.github.io/Stock-Manager/). `C`
- **[reelbox](https://github.com/MedAziz218/reelbox)**: self-hosted inbox for saved reels: link in, and you get a folder with the transcript, on-screen text, frames and a summary. [Read the write-up →](/posts/reelbox/) `Python`
- **[rust_llm_server](https://github.com/MedAziz218/rust_llm_server)**: a small Rust HTTP server that manages local LLM models; [llm-engine-packages](https://github.com/MedAziz218/llm-engine-packages) hosts its engine archives. `Rust`
- **[cses-solutions](https://github.com/MedAziz218/cses-solutions)**: my solutions to the CSES Problem Set, with tooling for local testing. `Python`
- **[php-authentication-system](https://github.com/MedAziz218/php-authentication-system)**: PHP login and signup with email verification; the most-starred repo on my GitHub. `PHP`