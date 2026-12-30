---
title: "Projects"
showDate: false
showReadingTime: false
---

What I build on my own time, grouped by domain — featured work first, then the rest of the shelf.

## Featured

### Pico Ducky 🦆

![The Pico Ducky](pico-ducky.png)

A Rubber Ducky re-imagined on a Raspberry Pi Pico W, in C++: three injectable payloads, QWERTY/AZERTY switching, and payloads editable over USB without recompiling. Behind it sits a full **BadUSB attack chain** — plug it in, get a reverse shell on an always-on Azure VM.

**`C++` `Arduino-Pico` `USB HID` `BadUSB`**

[Code](https://github.com/MedAziz218/pico-ducky) · [Read the full write-up →](/posts/pico-ducky/)

### Stock-Manager 📦

![Stock-Manager main menu](stock-manager.png)

A friendly CLI that helps store owners manage their stock: enter and edit products, track levels, and keep a full history of every operation — all persisted to CSV. Built with a team, and it has a live demo site.

**`C` `Windows CLI` `CSV`**

[Code](https://github.com/MedAziz218/Stock-Manager) · [Live site](https://medaziz218.github.io/Stock-Manager/)

### php-authentication-system 🔐

![php-authentication-system screenshots](php-auth.png)

A PHP login and signup site with email verification — the most-starred project on my GitHub.

**`PHP` `Email verification`**

[Code](https://github.com/MedAziz218/php-authentication-system)

## Embedded Linux & Yocto

- **[jetson-image](https://github.com/MedAziz218/jetson-image)** — minimalist Ubuntu images for the NVIDIA Jetson family (Nano, Orin, Xavier), built with Podman and `just`. The official images are heavy; these save disk and memory on the boards. `Yocto-adjacent` `L4T 32.x–36.x`
- **[meta-stereolabs](https://github.com/MedAziz218/meta-stereolabs)** — a Yocto layer bringing Stereolabs ZED depth cameras to Jetson: ZED SDK, `pyzed`, and the ROS 2 wrapper on top of `meta-tegra`. `BitBake` `meta-tegra`
- **[linux-jammy-nvidia-tegra](https://github.com/MedAziz218/linux-jammy-nvidia-tegra)** — OE4T's Jetson kernel with a branch carrying **PREEMPT_RT** patches, for real-time experiments. `Linux kernel` `RT`
- **[yocto-from-scratch](https://github.com/MedAziz218/yocto-from-scratch)** — my structured path through Yocto, from the basics up.

## Robotics

- **[boujom3a-linefollower-robot](https://github.com/MedAziz218/boujom3a-linefollower-robot)** — the line-following robot I built and programmed to compete in the Esprit competition. `C++` `ESP32`
- **RoboCup scoreboards** — live score and ranking apps for the competitions hosted at ENSI: [robocup8-livescores](https://github.com/MedAziz218/robocup8-livescores), [robocup7-LiveScores](https://github.com/MedAziz218/robocup7-LiveScores), and [robocup-live-scoreboard](https://github.com/MedAziz218/robocup-live-scoreboard), built in Svelte/JavaScript to show match results and standings during events — with the goal of a general, configurable scoreboard for any competition.
- **[RTRobotControlUI](https://github.com/MedAziz218/RTRobotControlUI)** — real-time remote control of a robot with live camera streaming; the interface behind my Focus internship on WebRTC robot control. `Python` `WebRTC`
- **[MotionCanvas-LineFollowerAnimation](https://github.com/MedAziz218/MotionCanvas-LineFollowerAnimation)** — a motion-canvas animation visualizing the RoboCup line-follower challenge. `TypeScript`

## Firmware & microcontrollers

- **[FPGA-VHDL-Projects](https://github.com/MedAziz218/FPGA-VHDL-Projects)** — counters, shift registers, state machines, and VGA experiments in VHDL: simulated in ModelSim, synthesized in Quartus for a MAX10 DE10-Lite board.
- **[Encrypted-ESP32-Comms](https://github.com/MedAziz218/Encrypted-ESP32-Comms)** — encrypted communication over ESP32.
- **[esp-now-test](https://github.com/MedAziz218/esp-now-test)** — ESP-NOW wireless experiments in C++.

## Tools & experiments

- **[reelbox](https://github.com/MedAziz218/reelbox)** — a self-hosted reel inbox: drop a link in, get transcript, frames, on-screen text, and a summary out, stored as a folder any agent can read. `Python`
- **[rust_llm_server](https://github.com/MedAziz218/rust_llm_server)** — a small Rust HTTP server for local LLM model lifecycle, with [llm-engine-packages](https://github.com/MedAziz218/llm-engine-packages) hosting its engine archives. `Rust`
- **[cses-solutions](https://github.com/MedAziz218/cses-solutions)** — my solutions to the CSES Problem Set, with tooling for local testing. `Python`
- **[grpc-helloworld](https://github.com/MedAziz218/grpc-helloworld)** — gRPC hello-world in C++.