---
title: Topics
description: Plain explanations of the ideas behind common electronics projects.
prose: true
shop: shop
---
## Microcontrollers

A microcontroller reads inputs, runs your code and sets outputs. Arduino boards are the simplest to learn on. ESP32 and ESP8266 add Wi-Fi.

Read: [UNO pinout](/docs/arduino-uno-pinout/), [ESP32 pinout](/docs/esp32-pinout/), [UNO or ESP32](/blog/arduino-uno-or-esp32/). Shop: [development boards](https://topcircuit.in/category/development-boards).

## I2C and SPI

Both connect chips to a board. I2C uses two wires and gives each device an address, so several can share the bus. SPI uses more wires and is faster, which suits TFT screens and SD cards.

Read: [OLED over I2C](/docs/oled-i2c/). Shop: [displays and LEDs](https://topcircuit.in/category/displays-leds).

## PWM

PWM switches a pin on and off very quickly. The share of time spent on sets the brightness of an LED or the speed of a motor.

Build: [LED dimmer](https://topcircuit.in/projects/potentiometer-led-dimmer-pwm).

## Sensors

Digital sensors send a value or a simple yes or no. Analog sensors send a voltage, which the board converts to a number. Low-cost gas sensors need time to warm up and calibration, so do not depend on them as safety alarms.

Read: [HC-SR04](/docs/hc-sr04/), [DHT11 and DHT22](/docs/dht11-dht22/). Shop: [sensors](https://topcircuit.in/category/sensors).

## Motors

- **DC motor:** continuous rotation. Needs a driver such as the L298N.
- **Servo:** moves to an angle and holds it.
- **Stepper:** moves in exact steps. Used in printers and CNC machines.
- **BLDC:** high speed and efficiency. Needs an ESC.

Read: [L298N guide](/docs/l298n/), [why your Arduino resets](/blog/motor-power-mistakes/). Shop: [robotics and motion](https://topcircuit.in/category/robotics-motion).

## Relays

A relay is a switch controlled by a small signal. It keeps the control side separate from the load.

Read: [5V relay guide](/docs/relay-module/). Shop: [relays and switches](https://topcircuit.in/category/relays-switches).

## Batteries and BMS

A lithium-ion cell is 3.7V nominal and 4.2V when full. Cells in series raise the voltage, and cells in parallel raise the capacity. A BMS protects a pack from overcharge, over-discharge and short circuits.

Read: [charging 18650 cells](/docs/18650-charging/). Shop: [power and battery](https://topcircuit.in/category/power-supply-battery), [lithium-ion battery packs](https://topcircuit.in/lithium-ion-battery).

## Logic levels

A 5V signal can damage a 3.3V pin. Check both sides before you connect them.

Read: [mixing 3.3V and 5V](/blog/3v3-and-5v-logic/).
