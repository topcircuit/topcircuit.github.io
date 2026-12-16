---
title: "Arduino UNO R3 pinout"
description: "Every UNO pin, what it does and which ones to keep free."
group: "Boards"
order: 1
prose: true
shop: pinouts/arduino-uno-r3
---
The UNO R3 uses an ATmega328P running at 16 MHz with 5V logic.

| Pins | Use | Good to know |
|---|---|---|
| D0, D1 | Serial RX, TX | Shared with USB. Leave them free while uploading. |
| D2, D3 | External interrupts | Good for encoders and fast buttons. |
| D3, D5, D6, D9, D10, D11 | PWM output | Use with analogWrite. |
| D10, D11, D12, D13 | SPI: SS, MOSI, MISO, SCK | D13 also drives the onboard LED. |
| A0 to A5 | Analog input, 10-bit | Reads 0 to 1023. Also work as digital pins. |
| A4, A5 | I2C: SDA, SCL | For OLED, LCD, MPU6050 and similar. |
| 5V, 3.3V, GND | Power out | The 3.3V pin supplies about 50 mA only. |
| VIN | Power in | 7 to 12V recommended. |

## Current limits

Keep each I/O pin at 20 mA or less. That is enough for an LED with a resistor. Motors, relays and pumps need a driver or module and their own supply.

## Check your board

~~~cpp
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(500);
  digitalWrite(LED_BUILTIN, LOW);
  delay(500);
}
~~~
