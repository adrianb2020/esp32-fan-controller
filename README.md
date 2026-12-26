# ESP32 Fan Controller + PC power state/switch function

This project can control up to six 6-8 fans via ESPhome and Home Assistant  
If no Home Assistant is used, a web_server needs to be declared in ESPhome configuration

## Included files

- ESPhome configuration yaml file
- Home Assistant yaml automation file
- PCB for reference
- Schematic in svg file format

## Features

- 3 connectors for external DS18B20+ temperature sensors
- 1 connector for an I2C temperature sensor
- included Power State/Switch via MOCD207R2M optocoupler (reads computer state via power LED and can be turned on/off)  

## IMPORTANT !!!!!!!

- In the automation files find $\color{green}{\textsf{ temp: "{{ states('sensor.TEMP_NAME') | float(0) }}" }}$ and replace float(0) with float(100)
- In the event the sensor is unavailable the fan will go full 100% not 0% and cause overheating

### 🎬 Watch the YouTube video 👇

[![Watch the video](thumbnail.png)](https://youtu.be/DUz9HqbQou8)

## Schematic

![Schematic](Schematic.svg)

## Components from TME used in this project:
https://www.tme.com/

| Reference | Component | Manufacturer |
|:---|:---|:---|
| U2 U3 | SN74AHCT125DR Quadruple Bus Buffer SO14 | Texas Instruments |
| U4 | MOCD207R2M 2ch Optocoupler | Onsemi |
| C1 C2 C4 | GCJ188R71E104KA12D MLCC 1206 0.1uf 25V | Murata |
| C3 C5 | GRM31CR71C106KA12L MLCC 1206 10uF 16V | Murata |
| F1 | 0ZCH0075FF2G PTC 8V 750mA | Bel Fuse |
| LED1 | OSY51206C1E 1206 Yellow LED | Optosupply |
| LED2 | OSG51206C1E 1206 Green LED | Optosupply |
| LED3 | OSR51206C1E 1206 Red LED | Optosupply |
| R3 R7 R11 R13 R15 R17 |  33R 0.25W 1206 | Yageo |
| R1 R2 R8 R9 R10 R12 R14 | 4.7k 0.25W 1206 | Yageo |
| R5 R6 | 1k 0.25W 1206 | Yageo |
| R18 R19 | 2k2 0.25W 1206 | Yageo |
| R4 | 10k 0.25W 1206 | Yageo |
| J1 J2 | S4B-EH 2.5mm 1x4 / EHR-4 housing / SEH-001T-P0.6 pin | JST
| J7 | 2.54mm 2x4 male pin header | Connfly |
| J10 | 2.54mm 1x4 male pin header | Connfly |
| J14 J15 J16 | 2.54mm 1x3 male pin header | Connfly |
| J11 J12 J13 | DS1031-01-1*10P8BV31-3A 1.27mm 1x10 male pin header | Connfly |

## Components from Aliexpress used in this project:
https://www.aliexpress.com

| Reference | Component | Manufacturer |
|:---|:---|:---|
| U1 | ESP32 DevKit V1 | Generic |
| J3 J4 J5 J6 J8 J9 | KF2510 3+1P KK254 Style | Generic |







