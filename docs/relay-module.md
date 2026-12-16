---
title: "5V relay module"
description: "Switch a larger load from a small signal and handle active-low inputs."
group: "Motors and relays"
order: 7
prose: true
shop: product/1-channel-5v-relay-module
---
> **Mains voltage can kill.** Practise with a 12V lamp or fan. Leave 230V wiring to a qualified electrician, inside a closed and insulated box.

On the control side, connect VCC to 5V, GND to GND and IN to D7.

On the load side there are three terminals:

- **COM**: the supply you want to switch.
- **NO**: normally open. The load is off until the relay turns on. Use this one in most projects.
- **NC**: normally closed. The load is on until the relay turns on.

~~~cpp
const int RELAY = 7;
const int ON = LOW;      // many modules are active-low
const int OFF = HIGH;

void setup() {
  digitalWrite(RELAY, OFF);
  pinMode(RELAY, OUTPUT);
}

void loop() {
  digitalWrite(RELAY, ON);
  delay(2000);
  digitalWrite(RELAY, OFF);
  delay(2000);
}
~~~

If your relay works in reverse, swap the LOW and HIGH values at the top.

**ESP32 users:** a 5V active-low module may not switch off fully from a 3.3V pin. Choose a module that lists 3.3V input, or drive it through a transistor.
