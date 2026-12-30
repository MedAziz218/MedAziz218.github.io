---
title: "Projects"
showDate: false
showReadingTime: false
---

A selection from my public [GitHub repositories](https://github.com/MedAziz218?tab=repositories), grouped by what they are.

## Embedded Linux & Yocto

### Minimalist Jetson images

[jetson-image](https://github.com/MedAziz218/jetson-image) — Ubuntu-based images stripped down for the NVIDIA Jetson family (Nano, Orin Nano, AGX Orin, Xavier NX), built with Podman and `just`. The official images are heavy; these exist to save disk and memory on the boards. Supports Ubuntu 20.04/22.04/24.04 across L4T 32.x–36.x.

### meta-stereolabs

[Yocto layer](https://github.com/MedAziz218/meta-stereolabs) providing recipes for Stereolabs ZED depth cameras on Jetson: ZED SDK, `pyzed`, and the ZED ROS 2 wrapper, on top of `meta-tegra`.

### Yocto learning & real-time kernels

- [yocto-from-scratch](https://github.com/MedAziz218/yocto-from-scratch) — my structured path through Yocto, from the basics up.
- [linux-jammy-nvidia-tegra](https://github.com/MedAziz218/linux-jammy-nvidia-tegra) — OE4T's Jetson kernel with a branch carrying PREEMPT_RT patches, for real-time experiments.

## Robotics

### Boujomaa line follower

[boujom3a-linefollower-robot](https://github.com/MedAziz218/boujom3a-linefollower-robot) — the line-following robot I built and programmed to compete in the Esprit competition.

### RoboCup scoreboards

Live score and ranking apps for the RoboCup competitions hosted at ENSI: [robocup8-livescores](https://github.com/MedAziz218/robocup8-livescores), [robocup7-LiveScores](https://github.com/MedAziz218/robocup7-LiveScores), and [robocup-live-scoreboard](https://github.com/MedAziz218/robocup-live-scoreboard) — built in Svelte/JavaScript to show match results and standings during events, and to generalize into a configurable scoreboard for any competition.

Related: a [MotionCanvas animation](https://github.com/MedAziz218/MotionCanvas-LineFollowerAnimation) visualizing the line-follower challenge, and [RTRobotControlUI](https://github.com/MedAziz218/RTRobotControlUI), a real-time remote-control interface with live camera streaming for a robot.

## Firmware & microcontrollers

### Pico Ducky

[pico-ducky](https://github.com/MedAziz218/pico-ducky) — a Rubber Ducky re-imagined on a Raspberry Pi Pico W, in C++. Three injectable payloads, QWERTY/AZERTY switching, and payloads editable over USB without recompiling. Built for a cybersecurity class; it grows into a full BadUSB reverse-shell attack. Read the [full story here](/posts/pico-ducky/).

### FPGA & VHDL

[FPGA-VHDL-Projects](https://github.com/MedAziz218/FPGA-VHDL-Projects) — counters, shift registers, state machines, and VGA experiments in VHDL, simulated in ModelSim and synthesized with Quartus for a MAX10 DE10-Lite board.

### More hardware experiments

- [Encrypted-ESP32-Comms](https://github.com/MedAziz218/Encrypted-ESP32-Comms) — encrypted communication over ESP32.
- [esp-now-test](https://github.com/MedAziz218/esp-now-test) — ESP-NOW wireless experiments in C++.

## Tools & experiments

- [reelbox](https://github.com/MedAziz218/reelbox) — a self-hosted reel inbox: drop a link in, get transcript, frames, on-screen text, and a summary out, stored as a folder any agent can read.
- [rust_llm_server](https://github.com/MedAziz218/rust_llm_server) — a small Rust HTTP server for local LLM model lifecycle, with [llm-engine-packages](https://github.com/MedAziz218/llm-engine-packages) hosting its engine archives.
- [cses-solutions](https://github.com/MedAziz218/cses-solutions) — my solutions to the CSES Problem Set, with tooling for local testing.
- [grpc-helloworld](https://github.com/MedAziz218/grpc-helloworld) — gRPC hello-world in C++.