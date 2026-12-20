![Lohith KD — Embedded systems and IoT. On my ESP32, GPIO 5 goes from HIGH to LOW to turn the desk light on.](./gpio5.png)

I'm **Lohith KD**, an Electronics and Communication Engineering student at **Dayananda Sagar College of Engineering**, graduating in 2027. I write C and C++ for microcontrollers and build projects with sensors, motors and relays.

I'm looking for **embedded firmware and testing roles**. Right now, I'm learning how ARM Cortex-M handles interrupts and practising Linux commands on Ubuntu.

## Featured projects

### [ESP32 home automation with Alexa](https://github.com/lohithkd/ESP32_Home_Appliance_Control_Alexa)

> “Alexa, turn on Desk Light.”

Sinric Pro passes the command to my ESP32. The firmware pulls GPIO 5 low, switching on the desk light without changing the room light or fan. Each device has its own relay.

[Read the firmware](https://github.com/lohithkd/ESP32_Home_Appliance_Control_Alexa/blob/main/ESP32_Alexa_Home_Automation/ESP32_Alexa_Home_Automation.ino) · [Set up Sinric Pro](https://github.com/lohithkd/ESP32_Home_Appliance_Control_Alexa/blob/main/docs/SINRIC_PRO_SETUP.md) · [Connect Alexa](https://github.com/lohithkd/ESP32_Home_Appliance_Control_Alexa/blob/main/docs/ALEXA_SETUP.md)

### [Battery energy tracker](https://github.com/lohithkd/embedded-sensor-lab/tree/main/battery)

What happens to the watt-hour total when a sensor stops reporting? This C++ demo tracks charge and discharge, flags missing intervals and handles timer rollover.

### [Ultrasonic obstacle monitor](https://github.com/lohithkd/embedded-sensor-lab/tree/main/obstacle)

One close echo triggers STOP. Three clear readings are needed to recover. The monitor reports UNKNOWN when readings go stale.

[Run both simulations](https://github.com/lohithkd/embedded-sensor-lab#run-both-demos-and-the-tests) · [See the C++ tests](https://github.com/lohithkd/embedded-sensor-lab/blob/main/tests.cpp)

### On my workbench

- **Two-wheel robot** — I steer the robot with Blynk. An L298N drives the two DC motors while the ESP32 moves the head and arms with three servos.
- **Battery health digital twin** — I'm building an ESP32 voltage and current monitor. To check the current sensor, I run a DC motor as a load and compare the ACS712 readings with a multimeter.

## Tech stack

![C](https://img.shields.io/badge/C-194D83?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-194D83?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-194D83?style=for-the-badge&logo=python&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-086962?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-086962?style=for-the-badge&logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-086962?style=for-the-badge&logo=raspberrypi&logoColor=white)

**Interfaces** · UART, SPI, I²C and Wi-Fi  
**Tools** · Arduino IDE, Keil µVision and VS Code

## GitHub stats

[![Public repositories](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Flohithkd&query=%24.public_repos&label=Public%20repos&labelColor=142D49&color=096F69&style=flat)](https://github.com/lohithkd?tab=repositories)
[![Alexa project commits](https://img.shields.io/github/commit-activity/t/lohithkd/ESP32_Home_Appliance_Control_Alexa?style=flat&label=Alexa%20project%20commits&labelColor=142D49&color=245A9E)](https://github.com/lohithkd/ESP32_Home_Appliance_Control_Alexa/commits/main/)

**Connect on GitHub** · [@lohithkd](https://github.com/lohithkd) · [Ask a question about the Alexa project](https://github.com/lohithkd/ESP32_Home_Appliance_Control_Alexa/issues)
