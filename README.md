## ESP32-Temperature-Humidity-Monitor

## Project Overview
This project is a fully designed PCB-based environmental monitoring system built around the ESP32-DEVKIT-V1 microcontroller and DHT11 temperature and humidity sensor. The system displays real-time readings on a 16×2 WC1602A LCD and is architected with WiFi-ready expansion in mind for future cloud integration.
Designed as part of my PCB engineering portfolio to demonstrate end-to-end hardware design skills — from schematic capture through to routed PCB layout and 3D verification.

## Specifications

Parameter                          Value
* MCU                              ESP32-DEVKIT-V1 
* Sensor                           DHT11 (Temperature & Humidity)
* Display                          16×2 LCD WC1602A
* Power Input                      5V via J1 connector
* PCB Layers                       2-layer
* Total Pads                       70Track Segments, 130Nets, 32Unrouted, 0ERC Errors,0 DRC Errors 0

## ToolKiCad 8

## Design Highlights

* Pull-up resistor on DHT11 data line for reliable single-wire communication
* Potentiometer for LCD contrast adjustment
* Jumper bridges JP1 and JP2 for flexible LCD backlight configuration
* PWR_FLAG net tie components to suppress ERC power warnings
* WiFi-capable MCU with unused GPIO broken out for future expansion
* Mounting holes at all four corners for enclosure integration
* Ground plane on back copper layer for signal integrity and EMC


## Schematic Overview
* The design is organised into three functional blocks:
* Power Block — 5V input via J1, distributed to ESP32 VIN and LCD VDD with PWR_FLAG markers
* Processing Block — ESP32-DEVKIT-V1 handling DHT11 data acquisition on GPIO and LCD communication over parallel data bus
* Display Block — WC1602A 16×2 LCD with contrast pot, backlight jumper and full 8-bit data bus connection

## PCB Layout Notes

* 2-layer stackup: F.Cu (signal + power) / B.Cu (ground plane)
* 130 routed track segments across 32 nets
* Compact form factor with all components on top layer
* Four mounting holes for mechanical fixing
* 3D verified in KiCad 3D Viewer prior to Gerber generation


## Tools Used

* KiCad 8 — Schematic capture, PCB layout, 3D verification
* DHT11 — Digital temperature and humidity sensor
* ESP32-DEVKIT-V1 — WiFi-capable dual-core MCU
* WC1602A — 16×2 character LCD module

## What's Included

