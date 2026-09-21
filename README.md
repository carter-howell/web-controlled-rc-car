# Web-Controlled ESP32-CAM RC Car

Status: Working RC car / active improvements

I built this ESP32-CAM based RC vehicle to combine live video, browser control, gamepad input, DC motor driving, soldered wiring, power conversion, and a 3D-printed chassis.

![Web-controlled ESP32-CAM RC car](media/Main.jpg)

## Overview

My goal was to build a compact vehicle that could stream video and respond to remote input over WiFi. The project combines embedded networking, motor control, camera streaming, power-system integration, and mechanical iteration in one small platform.

## System Architecture

- Controller: AI Thinker ESP32-CAM
- Interface: browser-accessible control page with live video
- Input: web controls and Xbox controller support
- Motor driver: mini L298N module
- Power: 1S battery with charging and boost-converter board
- Mechanical: Tinkercad chassis design and Kobra 3 printed parts

## Hardware

The ESP32-CAM handles the video stream and control interface. I routed the motor outputs through the L298N driver, and the power system boosts the 1S battery voltage for the electronics and drive system. I soldered the wiring to protoboard with female connector pins so parts could be replaced during testing.

![RC car electronics parts](media/Parts1.png)

![Additional RC car parts and connectors](media/Parts2.png)

![Soldered electronics](media/Soldered.jpg)

## Build

I designed the chassis in Tinkercad and printed it on a Kobra 3. The build process focused on fitting the ESP32-CAM, motor driver, battery hardware, wiring, and printed mechanical parts into a compact vehicle.

## Firmware / Software

I used the ESP32-CAM to provide live video and receive control input. Future repo updates should include the firmware source, pin map, setup instructions, and any browser-control code that can be shared cleanly.

## Testing Status

The completed car drives under remote input while streaming live video from the ESP32-CAM. I tested the drive electronics, camera stream, control pins, web interface, and gamepad input together. More complete repo documentation should add measured range, control latency, battery runtime, motor current, and known limitations.

## What This Demonstrates

- ESP32-CAM video/control setup
- WiFi/browser-based embedded control
- DC motor direction control through an L298N driver
- Power conversion for a small mobile platform
- Soldered prototyping and replaceable connectors
- Mechanical iteration with 3D-printed parts

## Future Improvements

- Add firmware source and pin mapping.
- Add wiring diagram or block diagram.
- Add measured runtime, range, and latency.
- Document the browser-control interface.
- Add a short demo video or GIF.

## Portfolio

Portfolio page: [Web-Controlled RC Car](https://wchowellarchive.web.app/Projects/RCCar/RCCar.html)
