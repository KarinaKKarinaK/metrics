# Hardware: the helmet clip

A clip that straps through the rear vents of any delivery helmet. It streams 100 Hz accelerometer and gyroscope over Bluetooth to the phone, which forwards the same 6 second windows it would send from its own sensors. The server runs the same model on either source.

<p align="center">
  <img src="../hardware/exploded-view.png" alt="Exploded isometric view of the helmet clip" width="49%">
  <img src="../hardware/enclosure-blueprint.png" alt="Enclosure drawing, 60 x 35 x 22 mm" width="49%">
</p>
<p align="center"><sub>Left: exploded view, PLA lid with LED window and switch, ESP32, MPU-6050, LiPo, USB-C charger, PLA base with strap slots. Right: enclosure drawing, 60 x 35 x 22 mm, 1.6 mm walls, four M2 bosses.</sub></p>

| Part | Role | Cost |
|---|---|---:|
| ESP32 DevKit V1 | ESP-WROOM-32, Bluetooth LE to the phone, 100 Hz | HK$40 |
| GY-521 (MPU-6050) | Six-axis accelerometer and gyroscope, 16 g range | HK$15 |
| 500 mAh LiPo, 3.7 V | A full riding day on one charge | HK$25 |
| TP4056 USB-C module | Charging and battery protection | HK$10 |
| Slide switch, 5 mm LED, jumpers | Power, status light, wiring | HK$10 |
| PLA enclosure, two parts | About 25 g of filament | HK$5 |
| Elastic strap | 20 x 4 mm slots | HK$5 |
| **Total** | | **HK$110** |

<sub>Retail prices in Sham Shui Po, October 2026. At a thousand units the board and sensor roughly halve.</sub>

**Bluetooth protocol.** Service `6d657472-6963-7300-0000-000000000001`. A stream characteristic notifies 80 bytes, five frames of `uint32 t_ms, int16 ax ay az (milli-g), int16 gx gy gz (0.1 deg/s)`. An impact characteristic reads 1 for ten seconds after a resultant above 6 g. Firmware: [firmware/esp32_helmet](../firmware/esp32_helmet/esp32_helmet.ino).

**Phone first.** Riders on foot and bicycle already carry the sensor. The clip is the upgrade for motorbike riders and for platforms that want crash-grade data.

<details>
<summary>Earlier concept: custom PCB in a 34 mm puck (superseded)</summary>
<br>
<p align="center"><img src="../hardware/superseded-coin-sized-blueprint.png" alt="Superseded coin-sized blueprint" width="70%"></p>
An ESP32-C3 on a custom board. Smaller, but it needs a PCB run we could not do inside the sprint. Kept for the record.
</details>
