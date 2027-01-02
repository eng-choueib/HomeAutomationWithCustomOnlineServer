# Home Automation with a Custom Online Server

An embedded/web integration project connecting **Arduino boards, an ESP32 gateway and a PHP/MySQL server**. It combines temperature, humidity and light monitoring with web-based output control and a flame-alert demonstration.

The project server was hosted on **AWS EC2**. The repository contains application and firmware source; server provisioning and deployment automation are not included.

## System components

| Component | Role |
| --- | --- |
| Arduino sensor/control sketch | Reads a DHT11 and LDR, applies output commands and exchanges messages with the ESP32 over serial |
| ESP32 gateway | Connects to Wi-Fi, retrieves output states, uploads sensor readings and sends Telegram alerts |
| Separate Arduino flame-alarm sketch | Reads a flame sensor, drives an LCD/LED/buzzer indication and signals the sensor/control Arduino |
| PHP/MySQL server | Stores readings and output settings; provides the HTTP endpoints used by the gateway and dashboard |
| Browser dashboard | Displays readings and statistics and submits lamp/fan control changes |

The ESP32 polls the server for output states and forwards the returned JSON to the sensor/control Arduino. Sensor messages travel back through the ESP32 as form-encoded HTTP POST requests. Dashboard changes are stored in MySQL and applied when the gateway next retrieves the output configuration.

## Implemented functionality

- DHT11 temperature and humidity acquisition.
- LDR readings and stored sensor history.
- Minimum, maximum and mean temperature/humidity over a selected number of recent readings.
- A relay/lamp toggle and fan-state controls on the web dashboard.
- Digital or analog output updates based on the server's `outpin`, `state` and `type` fields.
- A local flame-sensor demonstration with LCD, LEDs and buzzer, plus a Telegram notification path.

## Repository contents

| File | Purpose |
| --- | --- |
| [`ArduinoUno_halfAutomated_code.ino`](ArduinoUno_halfAutomated_code.ino) | Network-connected sensor/control Arduino firmware |
| [`ArduinoUno_fullyAutomated_code.ino`](ArduinoUno_fullyAutomated_code.ino) | Separate local flame-alarm firmware |
| [`ESP32_codee.ino`](ESP32_codee.ino) | Wi-Fi, serial gateway, HTTP requests and Telegram integration |
| [`database.php`](database.php) | MySQL connection settings and queries |
| [`serverProcessing.php`](serverProcessing.php) | Request dispatch, sensor ingestion and output updates |
| [`home-page.php`](home-page.php) | Dashboard and browser-side control requests |
| [`home-page.css`](home-page.css) | Dashboard styling |
| [`info.php`](info.php) | PHP environment diagnostic page |

## Requirements

- Arduino/ESP32 development tools and the appropriate board packages.
- `SimpleDHT`, `ArduinoJson` and `LiquidCrystal_I2C` libraries; `Wire` and ESP32 networking/serial libraries are used by the sketches.
- The sensor/control sketch uses ArduinoJson's `DynamicJsonDocument` API. [ArduinoJson 6 installation instructions](https://arduinojson.org/v6/doc/installation/) provide a compatible library branch.
- DHT11, LDR, flame sensor, I²C LCD and the low-voltage control/indicator hardware corresponding to the sketches.
- A PHP-capable web server with the `mysqli` extension and a MySQL database.
- Wi-Fi connectivity and a configured Telegram bot/chat for notifications.

The three sketches serve separate board roles and should be opened as separate Arduino sketches, each in its own matching sketch directory.

## Server setup

### 1. Prepare the database

No SQL schema export is included. Create tables matching the queries in `database.php`:

| Table | Required columns |
| --- | --- |
| `DHT11` | `id`, `temperature`, `humidity`, `reading_time` |
| `LDR` | `id`, `reading_value`, `reading_time` |
| `Outputs` | `id`, `name`, `outpin`, `state`, `type` |


The dashboard expects output rows with **ID 1** for the relay/lamp control and **ID 2** for the fan control. Set `outpin` to your actual Arduino output pin and `type` to `analog` or a digital-output value, consistent with the firmware. Relay state mapping is inverted in the browser handler: a checked toggle sends `state=0`.

### 2. Configure and deploy PHP

Set the database connection values in `database.php` and the shared sensor-upload key in `serverProcessing.php`. Place the PHP files and `home-page.css` together on your web server.

Update the request URLs inside `home-page.php` to point to your own `serverProcessing.php`. The existing browser code uses deployment-specific URLs; moving the files alone does not update those URLs.

## Firmware configuration

1. In `ESP32_codee.ino`, configure your Wi-Fi network, server endpoint and Telegram bot/chat settings.
2. Match the sensor-upload key used by `ArduinoUno_halfAutomated_code.ino` with the PHP server's key.
3. Review the pin definitions against your hardware. The sensor/control sketch uses DHT11 pin 5, LDR pin A0 and pin 11 for the other Arduino's flame-status signal. The ESP32 uses UART2 RX 16 / TX 17 at 9600 baud.
4. Configure and upload each sketch to its corresponding board. The local alarm sketch has its own pin mapping and threshold.
5. Start the web/database services, then the boards. Check serial output for network requests and successful sensor uploads.
6. After initial readings and output rows exist, open `home-page.php` to inspect readings and change outputs.


## HTTP interface

All actions are handled by `serverProcessing.php`.

| Method | `action` | Other fields / response |
| --- | --- | --- |
| POST | `receiveDHT11reading` | `api_key`, `temperature`, `humidity` |
| POST | `receiveLDRreading` | `api_key`, `value` |
| GET | `outputs_state` | Returns JSON entries containing `outpin`, `state` and `type` |
| GET | `output_update` | `id`, `state`; updates the selected output |

## Local configuration

Before deployment, replace the sample endpoint and all YOUR_ placeholders in the firmware and PHP files. Use a new sensor upload key on both sides. Keep the dashboard and serverProcessing.php in the same directory. Keep credentials out of commits.
