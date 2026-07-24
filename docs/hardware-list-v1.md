# Hardware List v0.1

This document lists the hardware required for the first hand-wired, USB-powered prototype of the DIY Codex Controller.

The first version does not include a custom PCB, battery, charging circuit or underglow lighting.

## Main Controller

- 1× ESP32-S3 DevKitC-1 N16R8  
  Main microcontroller with 16 MB Flash and 8 MB PSRAM.

- 1× USB-C data cable  
  Used for power, programming and communication with the computer.

## Input Components

- 15× MX-compatible mechanical switches  
  Twelve switches are required and three are kept as spares.

- 11× 1U keycaps  
  Standard-sized keycaps for the agent and command buttons.

- 1× 2U keycap  
  Large keycap for the push-to-talk button.

- 1× 2U stabilizer  
  Keeps the large push-to-talk keycap stable.

- 1× KY-040 / EC11 rotary encoder module  
  Includes clockwise and counterclockwise rotation as well as a push switch.

- 1× mini analog PSP-style joystick with breakout board  
  Provides two analog axes for directional controls.

- 1× TTP223 capacitive touch sensor module  
  Used for layer switching and later connection controls.

## RGB Lighting

- 6× addressable WS2812B or SK6812 RGB LED modules  
  One LED for each agent status button.

- 1× 74AHCT125N level shifter in DIP-14 format  
  Converts the ESP32 data signal from 3.3 V to a reliable 5 V signal for the RGB LEDs.

- 1× DIP-14 IC socket  
  Allows the level shifter to be replaced without soldering it directly.

- 1× 330 Ω resistor  
  Installed between the level shifter output and the data input of the first RGB LED.

- 1× 1000 µF electrolytic capacitor, rated for at least 10 V  
  Stabilizes the 5 V RGB power supply during sudden current changes.

- 1× 100 nF ceramic capacitor  
  Installed directly across the power pins of the 74AHCT125N.

- 6× 100 nF ceramic capacitors  
  One per RGB LED if the selected LED modules do not already include them.

## Optional Layer Indicators

- 3× diffuse 3 mm or 5 mm LEDs  
  Used to display the currently active control layer.

- 3× 330 Ω resistors  
  One current-limiting resistor for each layer indicator LED.

## Wiring and Assembly Materials

- Several metres of AWG 26–28 signal wire  
  Used for GPIO, encoder, joystick and data connections.

- Several metres of AWG 22–24 power wire  
  Used for the 5 V and GND connections of the RGB LEDs.

- 1× heat-shrink tubing assortment  
  Used to insulate solder joints and exposed wires.

- 1–2× perfboards  
  Used for the level shifter, capacitors and power distribution.

- 2× female pin-header rows  
  Optional removable mounting for the ESP32 DevKit.

- Several JST connectors  
  Optional connectors for removable controls and lighting modules.

- Electronics solder  
  Used for all permanent electrical connections.

- Electronics flux  
  Helps create clean and reliable solder joints.

- Small cable ties or cable lacing  
  Used for organising the internal wiring.

## Mechanical Parts

- 1× 3D-printed switch plate  
  Holds the mechanical switches in the correct layout.

- 1× 3D-printed prototype enclosure  
  Protects the electronics and provides a usable desktop form.

- Several M3 screws  
  Used to assemble the enclosure.

- Several M3 spacers  
  Used to mount the ESP32 and perfboard.

- Several M3 heat-set threaded inserts  
  Provide durable screw threads inside the printed enclosure.

- 4× rubber feet  
  Prevent the controller from sliding on the desk.

## Minimum Parts for the First Test

The first electronics test only requires:

- ESP32-S3 DevKitC-1 N16R8
- 1× mechanical switch
- 1× KY-040 rotary encoder module
- 1× WS2812B RGB LED module
- 1× 74AHCT125N level shifter
- 1× 330 Ω resistor
- 1× 1000 µF electrolytic capacitor
- jumper wires
- breadboard or small perfboard