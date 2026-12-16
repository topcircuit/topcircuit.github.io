---
title: "0.96 inch OLED over I2C"
description: "Show text on an SSD1306 display using two signal wires."
group: "Displays"
order: 5
prose: true
shop: product/096-oled-display
---
| OLED | Arduino UNO | ESP32 |
|---|---|---|
| VCC | 5V or 3.3V, see your module | 3.3V |
| GND | GND | GND |
| SDA | A4 | GPIO 21 |
| SCL | A5 | GPIO 22 |

Install **Adafruit SSD1306** and **Adafruit GFX** from the Library Manager.

~~~cpp
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

Adafruit_SSD1306 display(128, 64, &Wire, -1);

void setup() {
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    while (true);
  }
  display.clearDisplay();
  display.setTextSize(2);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(0, 20);
  display.print("TopCircuit");
  display.display();
}

void loop() {}
~~~

## Blank screen?

- Most modules use address 0x3C and some use 0x3D. Run the I2C scanner example to check.
- The pin order differs between modules. Read the labels before connecting power.
- Nothing appears until the code calls display.display().
- The library needs about 1 KB of RAM on a UNO, so large sketches can fail at startup.
