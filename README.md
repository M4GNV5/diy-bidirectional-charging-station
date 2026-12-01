# DIY Bidirectional Charging

The goal of this project is/was to use off-the-shelf hardware for building a bidirectional DC charging station.
A DC charging session is started with the car allowing to directly access the high voltage battery.
An off-the-shelf solar hybrid inverter is used, allowing to charge and discharge a the car battery.

### Demo
![](pictures/test-setup.jpg)

### Hardware

It consists of two PCBs, one carrying the communication components and one for handling precharge and high voltage.
The HV PCB is designed for carrying 32A when manufactured with 4.5oz/ft² copper allowing for around 11kW based on the battery voltage.
The LV PCB uses a chargebyte CME for charging communication and an ESP32 for running the main software communicating with the solar inverter. 
The [hardware files](hardware/) were created using EasyEDA, but human readable schematics were exported as PDF both for the [HV](hardware/hv/Schematic_SbidiHV_2026-12-01.pdf) as well as for the [LV](hardware/lv/Schematic_SbidiLV_2026-12-01.pdf) part.

### Software

Software is based on the [Battery-Emulator](https://github.com/dalathegreat/Battery-Emulator) project and contributed upstream:
- https://github.com/dalathegreat/Battery-Emulator/pull/2460
- TODO: ESP32-C6 support PR

### Documentation
Documentation on the hardware as well as a guide on which parts are required will be made available [here](docs.md)
