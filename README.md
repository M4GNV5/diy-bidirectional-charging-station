# DIY Bidirectional Charging

The goal of this project is/was to use off-the-shelf hardware for building a bidirectional DC charging station.
A DC charging session is started with the car allowing to directly access the high voltage battery.
An off-the-shelf solar hybrid inverter is used, allowing to charge and discharge a the car battery.

### Demo
![](pictures/test-setup.jpg)

### Hardware

Hardware design files live in [hardware/](hardware/)

### Software

Software is based on the [Battery-Emulator](https://github.com/dalathegreat/Battery-Emulator) project and contributed upstream:
- https://github.com/dalathegreat/Battery-Emulator/pull/2460
- TODO: ESP32-C6 support PR

### Documentation
Documentation on the hardware as well as a guide on which parts are required will be made available [here](docs.md)
