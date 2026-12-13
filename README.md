# Wi-Fi Web Server on ESP32 – Live Sensor Monitoring and LED Control

## Project Overview

This project demonstrates an IoT-based web server using the ESP32 microcontroller. The ESP32 hosts a web dashboard that displays live temperature and humidity readings from a DHT22 sensor and allows users to control an LED remotely through a web browser.

The dashboard automatically refreshes sensor readings every 2 seconds, providing real-time monitoring and device control over Wi-Fi.

## Project Objectives

- Create a web server using ESP32.
- Connect the ESP32 to a Wi-Fi network.
- Monitor temperature and humidity using DHT22.
- Display live sensor readings on a webpage.
- Control an LED through browser-based ON/OFF buttons.
- Understand HTTP communication between a browser and an ESP32.

## Components Required

| Component | Quantity |
|---|---:|
| ESP32 DevKit V1 | 1 |
| DHT22 Sensor | 1 |
| LED | 1 |
| 220Ω Resistor | 1 |
| Jumper Wires | As required |

## Circuit Connections

| Component | ESP32 Pin |
|---|---|
| DHT22 VCC | 3V3 |
| DHT22 GND | GND |
| DHT22 DATA | GPIO 15 |
| LED Anode (+) | GPIO 2 through 220Ω resistor |
| LED Cathode (-) | GND |

## Software and Tools

- Arduino IDE
- Wokwi Simulator
- ESP32 Board Package
- DHT Sensor Library
- Adafruit Unified Sensor Library
- HTML, CSS and JavaScript
- Web Browser

## Working Principle

1. ESP32 connects to the Wi-Fi network.
2. The ESP32 starts an HTTP web server on port 80.
3. DHT22 measures temperature and humidity.
4. The webpage requests sensor readings from the ESP32.
5. The dashboard updates automatically every 2 seconds.
6. Users can turn the LED ON or OFF using webpage buttons.
7. ESP32 receives the HTTP request and changes the LED state.

## Dashboard Features

- Live temperature monitoring.
- Live humidity monitoring.
- Automatic sensor data refresh.
- Remote LED ON/OFF control.
- Responsive webpage interface.
- Wi-Fi-based communication.

## Project Folder Structure

```text
ESP32-WiFi-Web-Server/
│
├── sketch.ino
├── diagram.json
├── libraries.txt
├── README.md
│
└── images/
    ├── circuit-diagram.png
    ├── wokwi-simulation.png
    ├── serial-monitor.png
    └── web-dashboard.png
```

## How to Run

1. Open the project in Wokwi.
2. Add the ESP32, DHT22 and LED components.
3. Configure the circuit connections.
4. Install the required libraries.
5. Upload or run the ESP32 sketch.
6. Check the Wi-Fi connection and IP address in Serial Monitor.
7. Access the dashboard through the configured browser connection.

For physical ESP32 hardware, connect your phone or laptop to the same Wi-Fi network and open the ESP32 IP address in a browser.

**Note:** Browser access to a Wokwi simulation requires a suitable gateway and port forwarding configuration.

## Applications

- Smart home automation.
- Industrial monitoring.
- Remote sensor monitoring.
- Smart agriculture.
- IoT-based automation systems.

## Learning Outcomes

- ESP32 Wi-Fi configuration.
- Embedded web server development.
- HTTP client-server communication.
- Sensor interfacing.
- HTML, CSS and JavaScript integration.
- Remote hardware control.

## Conclusion

This project demonstrates how an ESP32 can act as a standalone IoT web server for real-time sensor monitoring and remote device control. It combines embedded systems, wireless communication and web technologies into a practical IoT application.

**Project Domain:** Embedded Systems | Internet of Things | Web Server | Wireless Communication
