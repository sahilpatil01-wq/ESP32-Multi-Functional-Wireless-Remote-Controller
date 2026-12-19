# ESP32 Multi-Functional Wireless Remote Controller

## Project Overview

The **ESP32 Multi-Functional Wireless Remote Controller** is a customized, handheld wireless control system designed for operating robots, robotic arms, drones, RC vehicles, and interactive gaming applications.

Built around the ESP32 development board, this controller integrates three analog joystick modules, four tactile push buttons, and a 1.3-inch OLED display to provide an intuitive and versatile control interface.

The controller is designed to support Wi-Fi and Bluetooth-based wireless communication, making it adaptable to different robotics and IoT applications. The integrated OLED display provides real-time visual feedback, allowing users to monitor joystick inputs and control-related information directly from the remote.

Unlike conventional RC transmitters, this controller offers a customizable hardware and software platform that can be modified according to the requirements of different robotics projects.

(While programing use your receiver ESP MAC address in place of my ESP MAC address, in ESP NOW section in program)
## Key Features

- **ESP32-Based Architecture:** Powerful microcontroller with built-in Wi-Fi and Bluetooth connectivity.
- **Three Analog Joysticks:** Six analog input axes for multi-directional control.
- **Four Tactile Push Buttons:** Additional programmable inputs for auxiliary functions.
- **1.3-Inch OLED Display:** Real-time visual feedback using the U8G2 graphics library with SH1106 driver support.
- **Custom PCB/Perfboard Assembly:** Compact, customized handheld hardware design.
- **Multi-Application Support:** Suitable for robotic arms, 4WD robots, drones, RC vehicles, and gaming projects.
- **Expandable Platform:** GPIO-based architecture allows additional features and control functions to be implemented.

## Hardware Components

| Component | Quantity |
|---|---:|
| ESP32 Development Board | 1 |
| Analog Joystick Modules | 3 |
| Tactile Push Buttons | 4 |
| 1.3-inch OLED Display (SH1106) | 1 |
| Custom Perfboard | 1 |
| Rechargeable Battery | 1 |
| DC-DC Power Module | 1 |

## GPIO Pin Configuration

### Joystick Connections

| Joystick | Function | ESP32 GPIO |
|---|---|---|
| J1 | X-Axis | GPIO 34 |
| J1 | Y-Axis | GPIO 35 |
| J3 | X-Axis | GPIO 32 |
| J3 | Y-Axis | GPIO 33 |
| J4 | X-Axis | GPIO 36 |
| J4 | Y-Axis | GPIO 39 |

### Tactile Button Connections

| Button | ESP32 GPIO |
|---|---|
| SW1 | GPIO 13 |
| SW2 | GPIO 25 |
| SW3 | GPIO 14 |
| SW4 | GPIO 27 |

### OLED Display Connections

| OLED Pin | ESP32 GPIO |
|---|---|
| SCL | GPIO 22 |
| SDA | GPIO 21 |
| VCC | 3.3V |
| GND | GND |

**Display Configuration:** 1.3-inch OLED, SH1106 driver, 128 × 64 resolution, using the U8G2 library.

## Applications

This wireless controller can be customized for various applications, including:

1. **Robotics:** Wireless operation of 4WD and multi-wheeled mobile robots.
2. **Robotic Arms:** Independent control of multiple servo motors and robotic joints.
3. **Drone Projects:** Custom wireless input interface for compatible drone control systems.
4. **RC Vehicles:** Directional and auxiliary control of remote-controlled vehicles.
5. **Gaming:** Custom joystick-based controller for compatible games and interactive applications.
6. **IoT Projects:** Wireless control interface for ESP32-based automation systems.

## Project Objective

The primary objective of this project is to develop an affordable, reusable, and customizable wireless controller that can serve as a common control interface for multiple robotics and embedded systems projects.

Instead of developing a separate remote for every robot, this controller provides a flexible platform that can be adapted to different applications through firmware modifications and wireless communication protocols.

## Technologies Used

- Microcontroller: ESP32
- Programming Language: C/C++ (Arduino Framework)
- Wireless Communication: Wi-Fi / Bluetooth
- Display Interface: I2C
- Display Library: U8G2
- Display Driver: SH1106
- Analog Inputs: Joystick Modules
- Digital Inputs: Tactile Push Buttons

## Future Improvements

- ESP-NOW communication for low-latency ESP32-to-ESP32 control.
- Custom wireless receiver modules.
- Configurable joystick mapping and calibration.
- Battery voltage monitoring.
- Custom graphical OLED interface.
- Multiple control profiles for different robots.
- Adjustable joystick sensitivity and dead zones.

## Conclusion

This project demonstrates the practical implementation of a customized wireless control interface using ESP32, analog joysticks, tactile switches, and an OLED display.

It serves as a reusable control platform for robotics, automation, and embedded systems development, with the flexibility to support different wireless communication methods and application-specific control requirements.
## Project Overview

The **ESP32 Multi-Functional Wireless Remote Controller** is a customized, handheld wireless control system designed for operating robots, robotic arms, drones, RC vehicles, and interactive gaming applications.

Built around the ESP32 development board, this controller integrates three analog joystick modules, four tactile push buttons, and a 1.3-inch OLED display to provide an intuitive and versatile control interface.

The controller is designed to support Wi-Fi and Bluetooth-based wireless communication, making it adaptable to different robotics and IoT applications. The integrated OLED display provides real-time visual feedback, allowing users to monitor joystick inputs and control-related information directly from the remote.

Unlike conventional RC transmitters, this controller offers a customizable hardware and software platform that can be modified according to the requirements of different robotics projects.

## Key Features

- **ESP32-Based Architecture:** Powerful microcontroller with built-in Wi-Fi and Bluetooth connectivity.
- **Three Analog Joysticks:** Six analog input axes for multi-directional control.
- **Four Tactile Push Buttons:** Additional programmable inputs for auxiliary functions.
- **1.3-Inch OLED Display:** Real-time visual feedback using the U8G2 graphics library with SH1106 driver support.
- **Custom PCB/Perfboard Assembly:** Compact, customized handheld hardware design.
- **Multi-Application Support:** Suitable for robotic arms, 4WD robots, drones, RC vehicles, and gaming projects.
- **Expandable Platform:** GPIO-based architecture allows additional features and control functions to be implemented.

## Hardware Components

| Component | Quantity |
|---|---:|
| ESP32 Development Board | 1 |
| Analog Joystick Modules | 3 |
| Tactile Push Buttons | 4 |
| 1.3-inch OLED Display (SH1106) | 1 |
| Custom Perfboard | 1 |
| Rechargeable Battery | 1 |
| DC-DC Power Module | 1 |

## GPIO Pin Configuration

### Joystick Connections

| Joystick | Function | ESP32 GPIO |
|---|---|---|
| J1 | X-Axis | GPIO 34 |
| J1 | Y-Axis | GPIO 35 |
| J3 | X-Axis | GPIO 32 |
| J3 | Y-Axis | GPIO 33 |
| J4 | X-Axis | GPIO 36 |
| J4 | Y-Axis | GPIO 39 |

### Tactile Button Connections

| Button | ESP32 GPIO |
|---|---|
| SW1 | GPIO 13 |
| SW2 | GPIO 25 |
| SW3 | GPIO 14 |
| SW4 | GPIO 27 |

### OLED Display Connections

| OLED Pin | ESP32 GPIO |
|---|---|
| SCL | GPIO 22 |
| SDA | GPIO 21 |
| VCC | 3.3V |
| GND | GND |

**Display Configuration:** 1.3-inch OLED, SH1106 driver, 128 × 64 resolution, using the U8G2 library.

## Applications

This wireless controller can be customized for various applications, including:

1. **Robotics:** Wireless operation of 4WD and multi-wheeled mobile robots.
2. **Robotic Arms:** Independent control of multiple servo motors and robotic joints.
3. **Drone Projects:** Custom wireless input interface for compatible drone control systems.
4. **RC Vehicles:** Directional and auxiliary control of remote-controlled vehicles.
5. **Gaming:** Custom joystick-based controller for compatible games and interactive applications.
6. **IoT Projects:** Wireless control interface for ESP32-based automation systems.

## Project Objective

The primary objective of this project is to develop an affordable, reusable, and customizable wireless controller that can serve as a common control interface for multiple robotics and embedded systems projects.

Instead of developing a separate remote for every robot, this controller provides a flexible platform that can be adapted to different applications through firmware modifications and wireless communication protocols.

## Technologies Used

- Microcontroller: ESP32
- Programming Language: C/C++ (Arduino Framework)
- Wireless Communication: Wi-Fi / Bluetooth
- Display Interface: I2C
- Display Library: U8G2
- Display Driver: SH1106
- Analog Inputs: Joystick Modules
- Digital Inputs: Tactile Push Buttons

## Future Improvements

- ESP-NOW communication for low-latency ESP32-to-ESP32 control.
- Custom wireless receiver modules.
- Configurable joystick mapping and calibration.
- Battery voltage monitoring.
- Custom graphical OLED interface.
- Multiple control profiles for different robots.
- Adjustable joystick sensitivity and dead zones.

## Conclusion

This project demonstrates the practical implementation of a customized wireless control interface using ESP32, analog joysticks, tactile switches, and an OLED display.

It serves as a reusable control platform for robotics, automation, and embedded systems development, with the flexibility to support different wireless communication methods and application-specific control requirements.
