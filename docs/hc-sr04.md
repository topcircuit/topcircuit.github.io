---
title: "HC-SR04 ultrasonic sensor"
description: "Wire it, read distance in cm, and connect it safely to an ESP32."
group: "Sensors"
order: 3
prose: true
shop: product/hc-sr04
---
The HC-SR04 sends a burst of ultrasound and times the echo. It works from about 2 cm to 4 m.

| HC-SR04 | Arduino UNO |
|---|---|
| VCC | 5V |
| TRIG | D9 |
| ECHO | D10 |
| GND | GND |

~~~cpp
const int TRIG = 9;
const int ECHO = 10;

void setup() {
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  unsigned long us = pulseIn(ECHO, HIGH, 30000);
  if (us == 0) {
    Serial.println("No echo");
  } else {
    Serial.println(us * 0.0343 / 2);
  }
  delay(100);
}
~~~

Sound travels about 0.0343 cm per microsecond. The pulse covers the trip out and back, so the result is halved.

> **Using an ESP32?** ECHO outputs 5V. Put 1k between ECHO and the GPIO, and 2k from the GPIO to GND, to bring it down to about 3.3V.

## If readings jump around

- Soft or angled surfaces reflect sound poorly. Test against a flat wall first.
- Wait at least 60 ms between readings so old echoes fade.
- Check that the sensor ground and board ground are connected.
