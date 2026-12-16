---
title: "Why your Arduino resets when the motor starts"
description: "Four power mistakes behind most robot problems, and how to fix them."
shop: category/robotics-motion
---
The robot works on USB, then restarts the moment its wheels turn. The code is usually fine. The supply voltage is dropping.

## 1. The motor runs from the Arduino

Motors and servos draw short bursts of high current. An SG90 can pull several hundred milliamps when it stalls, which is too much for the 5V pin alongside everything else. Give motors their own supply.

## 2. The grounds are not connected

With two supplies, join their negative sides. The control signal has no reference without a shared ground, and the motor will jitter or ignore you.

## 3. The battery cannot deliver the current

A 9V rectangular battery sags badly under a motor. Use AA cells or a protected lithium pack rated for the current you need.

## 4. There is nothing to absorb the spike

Place a 470 uF capacitor across the motor supply, close to the driver. Match its polarity and use a voltage rating above your supply.

## Wire it correctly

The [L298N guide](/docs/l298n/) shows the full connection with code. Motors, servos and drivers are in the [robotics section on TopCircuit](https://topcircuit.in/category/robotics-motion).
