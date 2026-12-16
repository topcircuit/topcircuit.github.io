---
title: "DHT11 and DHT22"
description: "Choose between the two sensors, then read temperature and humidity."
group: "Sensors"
order: 4
prose: true
shop: product/dht11-sensor-module
---
| | DHT11 | DHT22 |
|---|---|---|
| Temperature range | 0 to 50 °C | -40 to 80 °C |
| Temperature accuracy | ±2 °C | ±0.5 °C |
| Humidity accuracy | about ±5% | about ±2 to 5% |
| Fastest reading | once a second | once every 2 seconds |

DHT11 is enough for learning and a room display. Pick DHT22 for outdoor use or when half a degree matters.

## Wiring

Connect VCC to 5V (3.3V on ESP32), GND to GND and DATA to D2. A bare four-pin sensor also needs a 10k resistor between DATA and VCC. Most three-pin modules already have one.

Install the **DHT sensor library** by Adafruit from the Arduino Library Manager.

~~~cpp
#include <DHT.h>

DHT dht(2, DHT11);   // change to DHT22 if needed

void setup() {
  Serial.begin(9600);
  dht.begin();
}

void loop() {
  delay(2000);
  float t = dht.readTemperature();
  float h = dht.readHumidity();
  if (isnan(t) || isnan(h)) {
    Serial.println("Read failed");
    return;
  }
  Serial.print(t);
  Serial.print(" C  ");
  Serial.print(h);
  Serial.println(" %");
}
~~~

**Read failed** usually means a loose data wire, a missing pull-up resistor, or the wrong sensor type in the code.
