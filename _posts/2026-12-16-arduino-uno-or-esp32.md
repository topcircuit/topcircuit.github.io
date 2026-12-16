---
title: "Arduino UNO or ESP32: which board should you buy first?"
description: "A short way to choose, based on what you want to build."
shop: category/development-boards
---
Buy an **Arduino UNO** if you are learning electronics from zero. Buy an **ESP32** if your project needs Wi-Fi, Bluetooth or a phone connection.

| | Arduino UNO R3 | ESP32 DevKit V1 |
|---|---|---|
| Logic level | 5V | 3.3V |
| Speed | 16 MHz | up to 240 MHz |
| RAM | 2 KB | 520 KB |
| Wi-Fi and Bluetooth | No | Yes |
| Analog reading | 10-bit | 12-bit |

## Why the UNO is easier

Most beginner sensors, shields and tutorials assume 5V logic. You connect the part and it works. The UNO also forgives small wiring mistakes better than a 3.3V board does.

## When the ESP32 is worth it

A weather station you can open on your phone, a smart switch, or anything that sends data online needs a network. Adding Wi-Fi to a UNO takes a second module and more code, so starting with an ESP32 is simpler.

Before wiring 5V sensors to it, read the [ESP32 pinout guide](/docs/esp32-pinout/).

## A sensible first order

Get the board, a breadboard, jumper wires, a few LEDs with 220 ohm resistors and one sensor. The [HC-SR04](https://topcircuit.in/product/hc-sr04) is a good choice because you can see results right away. You can compare the [Arduino UNO R3](https://topcircuit.in/product/arduino-uno-r3) and [ESP32 DevKit V1](https://topcircuit.in/product/esp32-devkit-v1) on TopCircuit.
