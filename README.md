# ESP8266 weather station with Adafruit IO

[Engineering report](docs/engineering-report.pdf) · [Validation photos](validation/README.md) · [Build photos and case study](https://matthewsakhno.com/iot-esp8266-weather-station/) · [Engineering portfolio](https://github.com/MatthewSak/engineering-portfolio)

A USB-powered station that records temperature and relative humidity near a window. An ESP8266 reads a cabled AM2315 sensor over I²C and publishes both measurements to Adafruit IO.

![ESP8266 weather station with its cabled temperature and humidity probe near the window](https://matthewsakhno.com/wp-content/uploads/2021/09/PXL_20210911_185448271-1-1024x768.webp)

## How samples reach Adafruit IO

```mermaid
flowchart TD
    probe["AM2315 temperature and humidity probe"] -->|I2C| esp["ESP8266 Arduino sketch"]
    esp -->|115200 baud| serial["Local serial monitor"]
    esp -->|Wi-Fi| aio["Adafruit IO"]
    aio --> temp["Temperature_AM2315 · degrees Celsius"]
    aio --> hum["Humidity_AM2315 · percent relative humidity"]
```

The sketch reads both values together, prints them to serial, and publishes them to separate feed histories. A two-second pause precedes the publish calls and a 15-minute delay follows them, so the next reading comes a little over 15 minutes later. [Sampling loop](ESP8266Weather.ino#L51-L73)

## Hardware and wiring

The cabled probe let me keep the ESP8266, wiring breakout, and USB power indoors while moving the sensor closer to the window.

| I²C signal | Probe lead in this build | ESP8266 board label |
|---|---|---|
| SCL (clock) | White | D1 |
| SDA (data) | Yellow | D2 |

Use the sensor and board pinouts to check power, ground, and the I²C pins on your hardware. Adafruit's wiring guide shows the I²C pull-ups for the controller's logic voltage. [Build wiring photo](validation/am2315-wiring.webp) · [Adafruit AM2315 wiring guide](https://learn.adafruit.com/am2315-encased-i2c-temperature-humidity-sensor/arduino-code)

## Run the sketch

1. Copy [`ESP8266Weather.ino`](ESP8266Weather.ino) and [`config.h`](config.h) into the same local `ESP8266Weather/` folder. Arduino expects the folder to match the sketch filename.
2. In the Arduino IDE, install the ESP8266 board package, select your ESP8266 board and port, then install **Adafruit AM2315** and **Adafruit IO Arduino** with their dependencies.
3. Set your Wi-Fi and Adafruit IO values in the local copy of `config.h` and keep that copy private. Prepare the two Adafruit IO feeds named `Temperature_AM2315` and `Humidity_AM2315`.
4. Open and upload `ESP8266Weather.ino`. Use Serial Monitor at **115200 baud** to see the connection status and sample values. Compare those values with the newest timestamps in the two feed histories.

## Verification

I placed the probe at the window and checked that both Adafruit IO histories received readings. To repeat that check, confirm the first sample in both feeds and look for the next update a little over 15 minutes later. The published test covered delivery from sensor to feed. Calibration, long-term uptime, and extended network outages were outside its scope. [Validation photos](validation/README.md)

The sketch compiled for the NodeMCU 1.0 target with ESP8266 Arduino core 3.1.2, Adafruit AM2315 2.2.3, and Adafruit IO Arduino 4.3.8.

The sketch adapts Todd Treece's Adafruit IO Publish Example. The original MIT notice is retained in the source. [Sketch header](ESP8266Weather.ino#L1-L13)

## Engineering report and project files

[Engineering report (PDF)](docs/engineering-report.pdf) · [Report source (Markdown)](docs/engineering-report.md)

- [Validation files and setup evidence](validation/README.md)
