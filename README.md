Gesture Controlled Robot (ESP8266 + Android)
Overview

This project implements a WiFi-based gesture-controlled robotic vehicle using:

ESP8266 (NodeMCU) as the control unit

L298N dual H-bridge motor driver

4 DC geared motors

Android application for gesture-based command transmission

Control commands are transmitted wirelessly from the Android device to the ESP8266, which actuates the motors via the L298N driver.

System Architecture
Android App (WiFi)
        ↓
   ESP8266 (NodeMCU)
        ↓
     L298N Driver
        ↓
   4x DC Motors
Hardware Components

ESP8266 NodeMCU

L298N Motor Driver

4x DC Geared Motors

12V Battery Pack

Chassis

Jumper wires

Circuit Diagram
4
Power Connections

12V battery → L298N +12V

Battery GND → L298N GND

L298N GND → ESP8266 GND (common ground required)

Motor Connections

Left motors → OUT1 & OUT2

Right motors → OUT3 & OUT4

Control Pins (Example Mapping)
L298N Pin	ESP8266 Pin
IN1	D1
IN2	D2
IN3	D3
IN4	D4
ENA	D5 (PWM)
ENB	D6 (PWM)

Confirm actual pin definitions from gesture_control_robot_esp8266.ino.

Software Components
1. ESP8266 Firmware

File:

gesture_control_robot_esp8266.ino

Responsibilities:

Connect to WiFi

Host server or receive socket commands

Parse gesture commands

Control motor direction and speed via GPIO

2. Android Application

File:

Gesture_Control_App.apk

Responsibilities:

Detect device tilt/gesture (accelerometer-based)

Send directional commands over WiFi

Provide manual control interface (if implemented)

Features

WiFi-based wireless control

Real-time motor direction control

Forward / Backward / Left / Right

PWM-based speed control (if enabled)

Low-cost architecture

Installation & Setup
1. Flash Firmware to ESP8266

Using Arduino IDE:

Install ESP8266 board package

Open gesture_control_robot_esp8266.ino

Select:

Board: NodeMCU 1.0 (ESP-12E)

Correct COM Port

Upload

2. Configure WiFi

Inside the .ino file, modify:

const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";

Re-upload firmware after modification.

3. Install Android App

Transfer Gesture_Control_App.apk to Android device and install.

Enable:

Settings → Security → Install from Unknown Sources
Control Logic

Typical command mapping:

Gesture	Command	Motor Action
Tilt Forward	F	Both motors forward
Tilt Back	B	Both motors backward
Tilt Left	L	Left stop, Right forward
Tilt Right	R	Left forward, Right stop
Flat	S	Stop

Actual implementation depends on firmware logic.

Power Considerations

L298N requires 7–12V input.

Do NOT power motors directly from ESP8266.

Ensure common ground between ESP8266 and L298N.

If using onboard 5V regulator from L298N, confirm jumper configuration.

Project Structure
Gesture_Control_Robot/
│
├── gesture_control_robot_esp8266.ino
├── Gesture_Control_App.apk
├── gesture_control_robot_esp8266_circuit.png
└── README.md
Network Mode

Depending on firmware implementation:

ESP8266 may act as:

Access Point (AP mode), OR

Station connected to router

Confirm by checking:

WiFi.softAP(...)

or

WiFi.begin(...)
Limitations

WiFi latency dependent on network stability

L298N voltage drop (~2V)

No feedback loop (open-loop control)

No obstacle detection

Possible Improvements

Replace L298N with MOSFET driver (TB6612FNG)

Add MPU6050 onboard for autonomous stabilization

Add ultrasonic obstacle detection

Implement WebSocket instead of HTTP

Add closed-loop PID speed control

Use ESP-NOW for lower latency
