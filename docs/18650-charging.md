---
title: "Charging 18650 cells with a TP4056"
description: "Wire a charger correctly and avoid the mistakes that damage cells."
group: "Power"
order: 8
prose: true
shop: product/tp4056-charging-module
---
The TP4056 charges **one** lithium-ion cell to 4.2V from a 5V supply.

| TP4056 terminal | Connect to |
|---|---|
| USB or IN+, IN- | 5V supply |
| B+, B- | Cell positive, cell negative |
| OUT+, OUT- | Your circuit (protected boards only) |

Most boards are set to charge at about 1A. That suits a cell of 2000 mAh or more. For smaller cells, change the programming resistor to lower the current.

> **Stop using a cell** that is swollen, dented, hot at rest, leaking or below 2.5V. Do not try to recover it.

## Rules worth following

- Check polarity with a multimeter before connecting. Reverse polarity destroys the board instantly.
- Choose the version with OUT terminals. It adds over-discharge and short-circuit protection.
- Do not charge cells in series with one TP4056. A 2S or 3S pack needs a matching BMS and charger.
- Do not solder directly to a cell. Use a holder or spot-welded tabs.
- Charge on a surface that cannot burn, and stay nearby.

## Powering a 3.3V or 5V board

A cell moves between 4.2V full and about 3V empty. Use a boost converter for a steady 5V, or a low-dropout or buck-boost regulator for 3.3V.
