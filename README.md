Automated Water Pump Manager

An embedded systems project simulated in Wokwi that monitors water tank levels and automatically controls a water pump to prevent overflow and dry running.

Overview

Manual water pump control often leads to water wastage from overflowing tanks or motor damage from running dry. This system uses water level sensors and a relay module to automate pumping based on real-time water levels.

Key Features

• Automatic Pump Control: Turns the water pump ON when the water level drops below the minimum threshold and OFF once the tank reaches capacity.
• Overflow & Dry-Run Protection: Prevents wasted water and protects the pump hardware.
• Status Indicators: Uses LEDs / an LCD display to show current tank levels and pump state (ON/OFF).
• Simulated Hardware: Fully wired and tested using Wokwi Simulator.

Components Used

• Microcontroller: /ESP32 (update with your board)
• Sensor: Ultrasonic Sensor (HC-SR04) / Float Switch (update with your sensor)
• Actuator: 5V Relay Module & Water Pump (or LED indicator)
• Display / Alerts: 16x2 I2C LCD / Status LEDs / Buzzer (optional—remove if not used)

Project Files

• sketch.ino – Main microcontroller source code for level detection and relay switching.
• diagram.json – Wokwi circuit schematic and component wiring layout.
• libraries.txt – Required external Arduino/ESP32 libraries.

How to Run

1. Simulate in Wokwi:
	• Open Wokwi and start a new project for your board.
	• Copy the contents of sketch.ino and diagram.json into the editor and click Start Simulation.
2. Run in VS Code:
	• Clone this repository, open it in VS Code with the Wokwi Simulator extension installed, and press F1 → Wokwi: Start Simulator.

Future Improvements

• Add Wi-Fi / IoT mobile notifications (Blynk or MQTT) for remote monitoring.
• Track daily water consumption and pump runtime statistics.
