# Awesome AI Hardware Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source projects that let AI agents sense, control, debug and build real hardware: microcontrollers, bench instruments, robots, drones, printers and the devices around you.

Most "AI + hardware" lists collect gadgets. This one collects **tools you can wire an agent into**: MCP servers, firmware, SDKs and simulators. Every entry is an open-source repository checked by hand to be live and not archived. 💤 marks a project with no commits in the past year: still useful, but check before you build on it.

## Contents

- [MCP Servers on Microcontrollers](#mcp-servers-on-microcontrollers)
- [Bench and Debugging](#bench-and-debugging)
- [Electronics Design and Simulation](#electronics-design-and-simulation)
- [Voice Devices and Companions](#voice-devices-and-companions)
- [Robotics](#robotics)
- [Drones](#drones)
- [3D Printing and Fabrication](#3d-printing-and-fabrication)
- [Smart Home](#smart-home)
- [Wearables](#wearables)
- [On-Device Inference](#on-device-inference)
- [Sensing and Edge ML](#sensing-and-edge-ml)
- [Related Lists](#related-lists)

## MCP Servers on Microcontrollers

Firmware and gateways that turn a board into something an agent can call.

- [ESP32-MCP Server](https://github.com/GordeLabs/esp32-mcp-server) - ESP32 firmware that exposes sensors and relays as MCP tools over Wi-Fi, flashed from the browser with no code.
- [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) - Popular ESP32 voice chatbot built on MCP, so the device both talks and exposes its own tools.
- [stackchan-mcp](https://github.com/kisaragi-mochi/stackchan-mcp) - Bridges any MCP client to a StackChan desk robot (M5Stack CoreS3 with servos and camera).
- [choturobo](https://github.com/vishalmysore/choturobo) - Drives Arduino and ESP32 robots from an agent through MCP. 💤
- [bus-mcp](https://github.com/Pan-Robotics/bus-mcp) - Exposes a Raspberry Pi's CAN, RS485, UART, I2C, SPI and GPIO buses to agents.
- [esp-mcp](https://github.com/horw/esp-mcp) - Wraps ESP-IDF build, flash and setup commands so an agent can drive ESP32 development.

## Bench and Debugging

Give an agent a serial console, a debug probe or a logic analyzer.

- [embedded-debugger-mcp](https://github.com/Adancurusul/embedded-debugger-mcp) - Debugs ARM Cortex-M, RISC-V and ESP32 targets through probe-rs or OpenOCD.
- [jlink-mcp](https://github.com/Klievan/jlink-mcp) - Flash, halt, step and stream RTT logs over SEGGER J-Link, OpenOCD and Black Magic probes.
- [stm32-gdb-mcp](https://github.com/Zeraissh/stm32-gdb-mcp) - STM32 debugging over GDB with HardFault triage, FreeRTOS awareness and SWO/RTT.
- [serialbot](https://github.com/jerry-token/serialbot) - Cross-platform serial monitor with a built-in MCP server for reading UART logs.
- [serial-mcp](https://github.com/qarnet/serial-mcp) - Small, dependable UART and USB-serial access for coding agents.
- [sigrok-mcp-server](https://github.com/KenosInc/sigrok-mcp-server) - Captures and decodes signals with any sigrok-supported logic analyzer.
- [tramuntana](https://github.com/controlpaths/tramuntana) - Open hardware debug tool (SPI, I2C, UART, scope, logic analyzer) designed for agents first.
- [embedded-debug-skill](https://github.com/notnameuse/embedded-debug-skill) - Agent skill for the full capture, fix, flash and verify loop on STM32 and FreeRTOS.

## Electronics Design and Simulation

Let an agent draw schematics, lay out boards and test firmware without a board.

- [KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server) - Lets an agent create and edit KiCad schematics and PCBs.
- [kicad-mcp](https://github.com/lamaalrajih/kicad-mcp) - Reads, analyzes and checks KiCad projects on Mac, Windows and Linux. 💤
- [ltspice-mcp](https://github.com/Cognitohazard/ltspice-mcp) - Designs and simulates SPICE circuits through LTspice and ngspice.
- [spicebridge](https://github.com/clanker-lover/spicebridge) - Gives an agent direct access to ngspice simulation.
- [labwired-core](https://github.com/w1ne/labwired-core) - Circuit and MCU firmware co-simulator for STM32, ESP32 and RP2040, built for CI and MCP.
- [peripheral-pretender](https://github.com/Clifford-Swartz/peripheral-pretender) - Renode digital twins of Microchip boards and MikroE Click modules, checked against real silicon.

## Voice Devices and Companions

Talking hardware with an LLM behind it.

- [xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) - Self-hosted backend for xiaozhi-esp32 devices.
- [ElatoAI](https://github.com/akdeb/ElatoAI) - Realtime voice AI on Arduino ESP32 for toys, desk companions and devices.
- [01](https://github.com/openinterpreter/01) - Open voice interface for desktop, mobile and ESP32 from the Open Interpreter team. 💤
- [livekit client-sdk-esp32](https://github.com/livekit/client-sdk-esp32) - Realtime audio, video and data for ESP32 over LiveKit.
- [pipecat-esp32](https://github.com/pipecat-ai/pipecat-esp32) - ESP32 client for Pipecat voice agent pipelines. 💤
- [Home Assistant Voice PE](https://github.com/esphome/home-assistant-voice-pe) - Firmware for the open Home Assistant voice satellite.
- [esp-sr](https://github.com/espressif/esp-sr) - Espressif's on-chip wake word and speech command recognition.
- [Wyoming](https://github.com/OHF-Voice/wyoming) - Peer-to-peer protocol that links mics, speech services and voice assistants.

## Robotics

- [LeRobot](https://github.com/huggingface/lerobot) - End-to-end learning for real robots, from data collection to policies.
- [openpi](https://github.com/Physical-Intelligence/openpi) - Open vision-language-action models for robot control.
- [DimOS](https://github.com/dimensionalOS/dimos) - Agentic operating system for humanoids, quadrupeds and drones driven in natural language.
- [ROSA](https://github.com/nasa-jpl/rosa) - NASA JPL's agent for inspecting and operating ROS 1 and ROS 2 robots in plain language.
- [ros-mcp-server](https://github.com/robotmcp/ros-mcp-server) - Connects MCP clients to any ROS robot.
- [ros2_mcp](https://github.com/wise-vision/ros2_mcp) - Lets agents see, understand and operate ROS 2 robots.
- [nav2_mcp_server](https://github.com/ajtudela/nav2_mcp_server) - Controls and monitors Nav2 navigation through MCP.
- [unitree-go2-mcp-server](https://github.com/lpigeon/unitree-go2-mcp-server) - Natural language control of the Unitree Go2 quadruped.
- [SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) - Low-cost open robot arm, the default hardware for LeRobot.
- [robot_MCP](https://github.com/IliaLarchenko/robot_MCP) - Minimal MCP server for driving an SO-ARM100. 💤
- [Reachy Mini](https://github.com/pollen-robotics/reachy_mini) - SDK for Pollen Robotics' open desktop robot.
- [bagel](https://github.com/Extelligence-ai/bagel) - Query robot, drone and IoT logs in plain English through MCP.

## Drones

- [mavlink-mcp](https://github.com/deepakpopli/mavlink-mcp) - Fly ArduPilot drones over MAVLink with missions, vision and safety gates; SITL first.
- [ardupilot-mcp](https://github.com/rmeadomavic/ardupilot-mcp) - Safety-gated MAVLink control of ArduPilot vehicles, simulator first.
- [mavlink-mcp (hieutachi)](https://github.com/hieutachi/mavlink-mcp) - Vendor-neutral PX4 and ArduPilot layer over MAVSDK with guardrails.

## 3D Printing and Fabrication

- [Kiln](https://github.com/codeofaxel/Kiln) - MCP server that takes an agent from idea to printed object.
- [mcp-3D-printer-server](https://github.com/DMontgomery40/mcp-3D-printer-server) - Controls and monitors OctoPrint, Klipper, Bambu, Prusa, Duet and more.
- [mcp-raker](https://github.com/lexfrei/mcp-raker) - Monitor and control Klipper printers through Moonraker.

## Smart Home

- [Home Assistant](https://github.com/home-assistant/core) - Local-first home automation with built-in LLM conversation agents and an MCP server integration.
- [ESPHome](https://github.com/esphome/esphome) - Config-driven firmware for ESP32, RP2040 and friends; the usual way sensors reach Home Assistant.
- [home-llm](https://github.com/acon96/home-llm) - Home Assistant integration and model for controlling a home with a local LLM.
- [hass-mcp](https://github.com/voska/hass-mcp) - Query and control Home Assistant from MCP clients.
- [home-assistant-vibecode-agent](https://github.com/Coolver/home-assistant-vibecode-agent) - Lets coding agents build and edit Home Assistant automations and dashboards.
- [xiaozhi-mcp-ha](https://github.com/mac8005/xiaozhi-mcp-ha) - Connects xiaozhi-esp32 devices to Home Assistant through MCP.
- [mesh-api](https://github.com/mr-tbot/mesh-api) - Off-grid AI router with an MCP server for Meshtastic and MeshCore radios.

## Wearables

- [Omi](https://github.com/BasedHardware/omi) - Open-source AI wearable and app that listens, transcribes and acts.
- [MentraOS](https://github.com/Mentra-Community/MentraOS) - Open smart glasses OS with captions, streaming and AI apps.
- [OpenVision](https://github.com/rayl15/OpenVision) - iOS app that connects Ray-Ban Meta glasses to several AI backends.

## On-Device Inference

Run the model on the device instead of in the cloud.

- [llama.cpp](https://github.com/ggml-org/llama.cpp) - LLM inference in C/C++, the standard for Raspberry Pi and SBC-class hardware.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Speech-to-text in C/C++ for small devices.
- [ExecuTorch](https://github.com/pytorch/executorch) - PyTorch models on mobile, embedded and edge targets.
- [TensorFlow Lite Micro](https://github.com/tensorflow/tflite-micro) - Run ML models on microcontrollers and DSPs.
- [ESP-DL](https://github.com/espressif/esp-dl) - Espressif's deep learning library for ESP32-S3 and ESP32-P4.
- [esp32-llm](https://github.com/DaveBben/esp32-llm) - A tiny LLM running entirely on an ESP32-S3. 💤
- [TinyEngine](https://github.com/mit-han-lab/tinyengine) - MIT's MCUNet inference and on-device training under 256 KB of memory. 💤

## Sensing and Edge ML

Turning raw sensor data into something an agent can reason about.

- [Thrumscope](https://github.com/GordeLabs/thrumscope) - Detects imbalance, misalignment, looseness, bearing wear and pipe flow from one cheap piezo or accelerometer.
- [Edge Impulse ESP32 firmware](https://github.com/edgeimpulse/firmware-espressif-esp32) - Collect data and run Edge Impulse models on ESP-EYE boards.

## Related Lists

- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - MCP servers of every kind.
- [Awesome Hardware AI Agents](https://github.com/ishandutta2007/Awesome-Hardware-AI-Agents) - Wearables, AI pendants and commercial hardware assistants.
- [Awesome Embedded](https://github.com/nhivp/Awesome-Embedded) - General embedded systems resources.
- [Awesome ESP](https://github.com/agucova/awesome-esp) - ESP8266 and ESP32 projects and libraries.

## Contributing

Suggestions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first; the short version is: open source, working, maintained, and something an agent can actually use.

