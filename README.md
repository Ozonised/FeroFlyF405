# FeroFlyF405
![FeroFlyF405.jpg](/FeroFlyF405.jpg)
FeroFlyF405 is an opensource flight controller based on STM32F405 and runs the open source flight controller firmware, [INAV](https://github.com/iNavFlight/inav).

FeroFlyF405 is designed to be an open hardware platform that enthusiasts and developers can study, modify, build, and use in their own projects.

For those interested in the design process, watch the [YouTube Playlist](https://www.youtube.com/playlist?list=PLJ0muOKm55iA).

## Hardware
* **Microcontroller:** STM32F405RGT6
* **IMU:** LSM6DSL 6-axis accelerometer and gyroscope
* **Barometer:** Infineon DPS368
* **CAN Transceiver:** SN65HVD230
* **USB Port:** Type-C
* **Firmware:** INAV
* **Power Input:** 6S input
* **Output current for 5V:** 2A recommended, 2.5A max

## Sponsor

A special thanks to **[NextPCB](https://www.nextpcb.com/?code=ozonised)** for sponsoring the FeroFlyF405 project and supporting the development of this open-source flight controller.

Get high quality PCBs for your project at an affordable rate from **[NextPCB](https://www.nextpcb.com/)**.

## Download
Grab the gerbers and kicad file for the latest stable version from the **[release](https://github.com/Ozonised/FeroFlyF405/releases)** tab.

## Connectivity

| Interface      | Quantity | Purpose                                             | Connector Type                            | Dedicated Solder Pads |
| -------------- | -------: | --------------------------------------------------- | ----------------------------------------- | :-------------------: |
| Motor outputs  |       11 | ESCs and other compatible timer-based outputs       | 3 pin 2.54 Vertical Male Headers          | ❌                    |
| CAN bus        |        1 | Compatible CAN peripherals                          | 4 pin JST-GH Right Angle                  | ❌                    |
| I2C            |        1 | External sensors and peripherals                    | 4 pin JST-GH Right Angle                  | ✅                    |
| UART           |        3 | Receivers, GPS, telemetry, and other serial devices | One 4 pin & Two 6 pin Right Angle JST GH  | ✅                    |
| SD Card        |        1 | Black Box logging                                   | Push-Push SD card connector               | ❌                    |
| Current sensor |        1 | External current-sensing module                     | 3 Pin Right Angle JST-GH                  | ❌                    |
| SBUS           |        1 | For non inverted SBUS                               | 3 pin 2.54 Vertical Male Headers          | ❌                    |
| Buzzer         |        1 | Buzzer output                                       | 2 Pin Right angle DF13 1.25               | ✅                    |

**Note:** 
* FeroFlyF405 follows the **Pixhawk connector and pinout standard** for its applicable peripheral interfaces and uses **JST-GH series connectors**. 
* Motor output capabilities depend on timer allocation, DMA availability, and firmware configuration. Not all outputs necessarily support every ESC protocol. Outputs S9 and S10 should be used for servos, as they don't have a dedicated DMA.

## Firmware

FeroFlyF405 runs [INAV](https://github.com/iNavFlight/inav), an open-source flight control firmware for multirotor, fixed-wing, and other UAV platforms.

FeroFlyF405 uses a board-specific INAV target to configure its MCU pins, sensors, timers, communication interfaces, and other hardware resources.

Useful links:
* [FeroFlyF405 Target & Binary](https://github.com/Ozonised/FeroFlyF405-INAV-files)
* [INAV source code](https://github.com/iNavFlight/inav)
* [INAV documentation](https://inavflight.github.io/)

## 3D-Printed Enclosure

The FeroFlyF405 enclosure consists of three 3D-printable parts:

* **Enclosure Top** (`FeroFlyF405 Enclosure-Top.stl`) — Upper section of the enclosure.
* **Enclosure Bottom** (`FeroFlyF405 Enclosure-Bottom.stl`) — Lower section of the enclosure.
* **LED Cap** (`FeroFlyF405 Enclosure-Led Cap.stl`) — Cover for the status and power LEDs, designed to be printed using translucent filament to allow the LED light to pass through.

### Printing Recommendations

* **Top and Bottom:** PETG filament is recommended for durability and heat resistance.
* **LED Cap:** Use translucent filament for better LED visibility.
* **Fasteners:** The enclosure uses 14mm M2 screws and 4mm M2 threaded inserts.

The STL files are provided so you can print and assemble the enclosure yourself.
