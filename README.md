# MinnowBoard LoRa Lure

LoRa lure for the MinnowBoard SBC based on Microchip's RN2903 module.

![RN2903 only](/minnow_prototype.jpg)
![RN2903 with sensors](/minnow_lora_sensors.jpg)
![Schematic Reference](/IMG_9297.jpeg)

## Overview

This project provides LoRa communication capabilities for the MinnowBoard SBC. There are 2 versions: a board with only the RN2903 module, and another version adding two sensors (BME280 and VEML7700).

![RN2903 with sensors](/IMG_9111.jpeg)

### Features

| Feature | Details |
|---------|---------|
| Transceiver | Microchip RN2903 915MHz LoRa module |
| Sensors (Optional) | BME280 + VEML7700 for environmental monitoring |
| Power | Supports MinnowBoard power distribution |

### Components Available

- **RN2903 only**: Basic LoRa transmitter/receiver
- **With sensors**: Adds Bosch BME280 and Vishay VEML7700 ambient light detection

## Schematics & Documentation

Full schematics available in the main branch. Sensor specifications:
- BME280 (Bosch): Temperature, humidity, pressure
- VEML7700 (Vishay): Ambient light detection 2.5-3.6V

## License

Released under the Creative Commons Attribution 4.0 License: https://creativecommons.org/licenses/by/4.0/
