
# Automatic-Smart-Irrigation-System
A system that estimates and measures the moisture of soil in order to operate an irrigation system, restoring water as needed while minimizing excess water use and help the user to monitor the data for further use.

<p align="center"><img src="pic/components.png" alt="System Components" /></p>

## Requirements
* **Hardware:** Arduino UNO, NodeMCU (ESP8266), DS1307 RTC, Soil Moisture Sensor, Water Depth Sensor, 5V Single-Channel Relay, 16x2 LCD, Water Pump.
* **Software:** Arduino IDE, ThingSpeak account (Channel ID, READ/WRITE API keys).

## Input Parameters

### Arduino UNO
* **Watering Schedule:** Morning irrigation trigger time (DS1307 RTC).
* **Soil Moisture Threshold (`A0`):** Minimum analog reading to activate the pump.
* **Water Depth Threshold (`A1`):** Minimum reservoir level required for pump operation.

### NodeMCU (ESP8266)
* **Wi-Fi:** 2.4 GHz `SSID` and `Password`.
* **ThingSpeak:** `Channel ID` and `API Key` (WRITE/READ).