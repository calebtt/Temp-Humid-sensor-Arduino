# Temp-Humid-sensor-Arduino

An Arduino temperature and humidity monitor with an OLED display and a relay that switches at a temperature you set with a rotary encoder.

## Hardware

Arduino Uno WiFi Rev2 (ATmega4809), with:

- SSD1306 OLED display (128x64) on the I2C bus
- DHT11 temperature and humidity sensor
- 1-channel 5 V relay module
- 5-pin rotary encoder

## Features

- The OLED shows temperature, humidity, and the current relay activation setting.
- Turning the rotary encoder sets the temperature at which the relay switches.

## Software

Arduino IDE sketch (`temphumid_main.ino` plus headers). Libraries it includes: Adafruit GFX, Adafruit SSD1306, DHT sensor library with the non-blocking DHT library, SimpleRotary, WiFiNINA, SD, SPI, and Wire. Install them from the Library Manager, then select the Uno WiFi Rev2 board and upload.

## Status

Small hobby project, with no tests and no wiring diagram yet. Pin assignments are in the source files.
