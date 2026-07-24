# Devlog 001 – Hardware Planning

## Date

24 July 2026

## Time Spent

4 hours

## Goal

The goal of this session was to plan the first hand-wired prototype of the DIY Codex Controller before purchasing parts or soldering anything.

The controller should provide physical controls and live RGB feedback for multiple Codex agents.

## Project Scope

The first prototype will be:

- based on an ESP32-S3 DevKitC-1 N16R8;
- powered through USB-C;
- hand-wired without a custom PCB;
- equipped with twelve mechanical buttons;
- equipped with a rotary encoder;
- equipped with a two-axis analog joystick;
- equipped with a capacitive touch sensor;
- equipped with six addressable RGB LEDs for agent status feedback.

Battery power, Bluetooth, underglow lighting and a custom PCB will be added in later revisions.

## Hardware Decisions

### Main Controller

I selected the ESP32-S3 DevKitC-1 N16R8 because it provides:

- native USB support;
- Bluetooth Low Energy and Wi-Fi;
- enough GPIO pins for direct button connections;
- 16 MB Flash;
- 8 MB PSRAM.

### Buttons

Each of the twelve buttons will use its own GPIO pin instead of a button matrix.

This makes the first prototype easier to wire, test and debug.

Each button will be connected between a GPIO pin and GND. The ESP32 will use its internal pull-up resistors.

### Rotary Encoder

A KY-040 module with an EC11 rotary encoder will be used.

It provides:

- clockwise rotation;
- counter-clockwise rotation;
- an integrated push switch.

### Joystick

A compact PSP-style two-axis analog joystick will be used.

Its X and Y outputs will be connected to two ADC-capable GPIO pins.

### Touch Sensor

A TTP223 capacitive touch module will be used for switching control layers.

### RGB Lighting

Six WS2812B-compatible addressable RGB LEDs will be used for the six agent buttons.

A 74AHCT125 level shifter will convert the ESP32's 3.3 V data signal into a reliable 5 V data signal for the LEDs.

## Power Design

The prototype will use two voltage rails:

- 3.3 V for the joystick, touch sensor and rotary encoder module;
- 5 V for the RGB LEDs and the 74AHCT125 level shifter.

All components share a common ground.

The RGB power rail includes:

- a 1000 µF electrolytic capacitor between 5 V and GND;
- a 100 nF ceramic capacitor close to the 74AHCT125;
- a 330 Ω resistor between the level shifter output and the first LED data input.

## GPIO Assignment

| Function | GPIO |
|---|---:|
| Agent button 1 | GPIO4 |
| Agent button 2 | GPIO5 |
| Agent button 3 | GPIO6 |
| Agent button 4 | GPIO7 |
| Agent button 5 | GPIO8 |
| Agent button 6 | GPIO9 |
| Fast Mode | GPIO10 |
| Approve | GPIO11 |
| Decline | GPIO12 |
| New or Fork Chat | GPIO13 |
| Push-to-talk | GPIO14 |
| Send | GPIO15 |
| Encoder CLK | GPIO16 |
| Encoder DT | GPIO17 |
| Encoder switch | GPIO18 |
| Joystick X | GPIO1 |
| Joystick Y | GPIO2 |
| RGB data | GPIO42 |
| Touch sensor output | GPIO47 |

## Work Completed

During this session I:

- defined the first hardware revision;
- selected the main modules;
- assigned GPIO pins;
- planned the 3.3 V and 5 V power rails;
- planned the common ground wiring;
- planned the button wiring;
- planned the rotary encoder wiring;
- planned the joystick wiring;
- planned the touch sensor wiring;
- planned the RGB data chain;
- added a level shifter and power stabilisation components;
- created a first wiring diagram;
- created a written wiring list;
- created an initial hardware list.

## Problems and Learning

At first, I was unsure how multiple components could share the same GND and power pins.

I learned that:

- all GND connections can be connected to the same electrical ground;
- each button remains individually detectable because every button has its own GPIO;
- 3.3 V can be distributed to several low-power modules;
- RGB LEDs need separate power and data connections;
- the RGB data signal does not provide power to the LEDs;
- the 74AHCT125 requires 5 V power to produce a reliable 5 V output signal;
- only the RGB data connection runs from DOUT to DIN;
- the 5 V and GND connections are distributed in parallel.

## Current Result

The first hardware design is complete enough to create a bill of materials and begin preparing the first minimal electronics test.

No hardware has been soldered or physically tested yet.

## Files Created

- `docs/hardware-list-v1.md`
- `docs/wiring-list-v1.md`
- `hardware/schematics/wiring-plan-v1.png`
- `devlogs/001-hardware-planning.md`

## Next Step

The next step is to verify the bill of materials and build a minimal test setup using:

- the ESP32-S3;
- one mechanical button;
- one rotary encoder;
- one RGB LED;
- the 74AHCT125 level shifter.

The complete controller will only be wired after each module has been tested individually.

## AI Usage

AI was used to:

- discuss the system architecture;
- explain the electrical connections;
- review the GPIO assignment;
- review the wiring plan;

I made the final hardware choices, created the wiring diagram and will assemble and test the physical prototype myself.



![Initial wiring plan](../hardware/schematics/wiring-plan-v0.1.png)