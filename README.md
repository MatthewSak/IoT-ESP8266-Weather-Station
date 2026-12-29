# ESP8266 weather station

[Engineering portfolio](https://github.com/MatthewSak/engineering-portfolio) · [Build photos and case study](https://matthewsakhno.com/iot-esp8266-weather-station/)

A USB-powered station that records temperature and relative humidity near a window. An ESP8266 reads a cabled AM2315 sensor over I²C and publishes both measurements to Adafruit IO.

![ESP8266 weather station with its cabled temperature and humidity probe near the window](https://matthewsakhno.com/wp-content/uploads/2021/09/PXL_20210911_185448271-1-1024x768.webp)

## Hardware and wiring

The cabled probe let me keep the ESP8266, wiring breakout, and USB power indoors while moving the sensor closer to the window.

| Sensor lead | ESP8266 pin |
|---|---|
| White | D1 |
| Yellow | D2 |

## Run the sketch

1. Set up the ESP8266 target in Arduino and install the Adafruit AM2315 and Adafruit IO Arduino libraries.
2. Provide your own Wi-Fi and Adafruit IO settings in a private local copy of [`config.h`](config.h).
3. Upload [`ESP8266Weather.ino`](ESP8266Weather.ino). The sketch publishes to the `Temperature_AM2315` and `Humidity_AM2315` feeds.

## Verification

I placed the probe at the window and checked that both Adafruit IO histories received readings. Separate feeds made it possible to see which measurement stopped updating if one failed.

## Engineering report and project files

[Engineering report (PDF)](docs/engineering-report.pdf) · [Report source (Markdown)](docs/engineering-report.md)

- [Validation files and setup evidence](validation/README.md)
