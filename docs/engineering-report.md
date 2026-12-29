# ESP8266 Weather Station with Adafruit IO

**Matthew Sakhno · Engineering report**

## Objective

Record temperature and relative humidity near a window while keeping the controller and USB power indoors. The station uses a cabled AM2315 sensor and a small ESP8266 board. Both measurements reach a browser dashboard without requiring a local logging server.

## Architecture

| Layer | Implementation |
|---|---|
| Sensor | AM2315 temperature and humidity probe connected over I²C. The wiring in this build uses white to D1 and yellow to D2. Verify the cable and pinout on your particular hardware before powering it. |
| Controller | The ESP8266 reads both channels, prints the sample in °C and percentage relative humidity to the serial console, and connects to Wi-Fi through the Adafruit IO library. |
| Transport | The firmware sends each measurement to its own Adafruit IO feed. A delay of 900,000 milliseconds follows publication, so the interval is approximately 15 minutes plus the time required to read and publish. |
| Storage | Separate histories make either channel’s timestamp and trend available from the dashboard. |

The probe position can change without moving the controller or power source. Keeping the two measurements in separate feeds also makes it easier to isolate a failure where only one channel stops updating.

## Build and configuration

1. Select the ESP8266 board target in Arduino and install the Adafruit AM2315 and Adafruit IO Arduino libraries.
2. Connect the sensor using its own pinout and the board’s documented I²C labels. Compare the assembly with the [wiring photo](../validation/am2315-wiring.webp).
3. Configure Wi-Fi and Adafruit IO in a local copy of [config.h](../config.h). Use your own service credentials and keep them local.
4. Flash [ESP8266Weather.ino](../ESP8266Weather.ino). Watch the serial console for readings and check the timestamps on the destination feeds.

| Feed | Value |
|---|---|
| `Temperature_AM2315` | Temperature in °C |
| `Humidity_AM2315` | Relative humidity in % |

## Validation and limits

I placed the physical probe near the window and saw readings reach both Adafruit IO feed histories. This verified the chain from the physical sensor through the controller and network to storage. The [validation photos](../validation/README.md) show the wiring, workbench, and installed probe.

To repeat the check, compare one serial sample against both feed timestamps, then observe a subsequent sample after the configured delay. A gap in one feed is a reason to compare its publishing path against the channel still reporting. Calibration accuracy, long-term uptime, and behavior during extended Wi-Fi loss were outside the published test.

[Build case study](https://matthewsakhno.com/iot-esp8266-weather-station/)
