---
title: "ESP32 DevKit V1 pinout"
description: "Safe pins, boot pins and input-only pins on the 30-pin ESP32."
group: "Boards"
order: 2
prose: true
shop: pinouts/esp32-nodemcu
---
The ESP32 uses 3.3V logic. Its pins are not 5V tolerant, so a 5V sensor output needs a voltage divider or level shifter.

| GPIO | Use | Good to know |
|---|---|---|
| 21, 22 | I2C: SDA, SCL | Defaults in the Arduino Wire library. |
| 18, 19, 23, 5 | SPI: SCK, MISO, MOSI, CS | Default VSPI pins. |
| 25, 26 | DAC output | True analog output, 8-bit. |
| 34, 35, 36, 39 | Input only | No internal pull-up or pull-down. |
| 32 to 39 | ADC1 | Use these for analog reads when Wi-Fi is on. |
| 0, 2, 5, 12, 15 | Boot pins | A wrong level at reset can stop the board from starting. |
| 1, 3 | USB serial | Keep free for uploading and the Serial Monitor. |

> **Analog reads fail with Wi-Fi?** ADC2 pins cannot be read while Wi-Fi is active. Move the sensor to GPIO 32, 33, 34, 35, 36 or 39.

## Pins to pick first

For ordinary inputs and outputs, start with 13, 14, 16, 17, 18, 19, 21, 22, 23, 25, 26, 27, 32 and 33.

## Scan for Wi-Fi networks

~~~cpp
#include <WiFi.h>

void setup() {
  Serial.begin(115200);
  WiFi.mode(WIFI_STA);
  WiFi.disconnect();
}

void loop() {
  int n = WiFi.scanNetworks();
  for (int i = 0; i < n; i++) {
    Serial.print(WiFi.SSID(i));
    Serial.print("  ");
    Serial.println(WiFi.RSSI(i));
  }
  delay(5000);
}
~~~
