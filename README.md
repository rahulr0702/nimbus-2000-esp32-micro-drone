# Nimbus 2000 — ESP32-S3 Micro-Quadcopter (PCB design)

> **Status: design stage.** The schematic, PCB layout and fabrication files are complete. The board has **not yet been fabricated or flown**, and flight firmware has not been written yet.

A custom flight-controller board for a brushed-motor micro-quadcopter in an X-frame layout, built around the ESP32-S3.

![PCB render](hardware/renders/nimbus-2000-v1-Front-3D-Render.png)

## What's on the board
| Block | Parts | Schematic sheet |
|---|---|---|
| SoC | ESP32-S3-WROOM-1 | [SoC](hardware/schematics/nimbus-2000-v1-SoC-schematic.png) |
| IMU | MPU-6050 (6-axis gyro + accelerometer) | [IMU](hardware/schematics/nimbus-2000-v1-IMU-schematic.png) |
| Motor drivers | 4 × IRLML6344 N-MOSFET low-side switches with 1N4148W flyback diodes | [Motor drivers](hardware/schematics/nimbus-2000-v1-Motordrivers-schematic.png) |
| Battery & charging | 1S LiPo via JST-XH, TP4056 charger, SS34 Schottky, power switch | [Battery](hardware/schematics/nimbus-2000-v1-BatteryAndOnOff-schematic.png) |
| Regulation | 3.3 V LDO (MIC5219-3.3 / SPX3819-3.3) | [Power regulator](hardware/schematics/nimbus-2000-v1-PowerRegulator-schematic.png) |
| Programming & debug | USB-C, CH340K USB-UART, boot/reset buttons, status LEDs | [Programming](hardware/schematics/nimbus-2000-v1-ProgrammingCircuitsAndDebugLEDs-schematic.png) |
| Expansion | Headers for add-on sensor modules (time-of-flight distance, optical flow, barometer) | [Auxiliary modules](hardware/schematics/nimbus-2000-v1-AuxiliaryModules-schematic.png), [Expansion](hardware/schematics/nimbus-2000-v1-ExpansionConnector-schematic.png) |

Datasheets for the ESP32-S3, MPU-6050, MS5611 (barometer), PMW3901 (optical flow) and VL53L1X (time-of-flight) are in [`hardware/datasheet/`](hardware/datasheet/).

## Repository layout
```
hardware/
  kicad/        KiCad project (.kicad_sch, .kicad_pcb, .kicad_pro)
  schematics/   PNG export of each schematic sheet
  renders/      3D and copper/silkscreen renders
  NIMBUS_2000_V1_GERBER.zip   Fabrication outputs
  production.zip
  datasheet/
firmware/       Placeholder; flight firmware not started yet
```

## Open the design
1. Install KiCad (the project was created with KiCad; open it in the version you used).
2. Open `hardware/kicad/NIMBUS_2000_V1.kicad_pro`.

## Roadmap
- [ ] Order and assemble the PCB; bring up power, USB and the ESP32-S3
- [ ] Read the IMU over I2C; drive motors with PWM
- [ ] Attitude estimation and PID stabilisation
- [ ] Wi-Fi control link
- [ ] Add the expansion sensor modules

## Author
Rahul Ramachandran: B.E. Electronics & Communication Engineering, Saveetha University
