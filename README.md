# CANTRACK---EMBEDDED-AUTOMOTIVE-PARAMETER-DISPLAY-CONSOLE
CANTRACK – Embedded Automotive Parameter Display Console is an embedded system that monitors vehicle parameters using the CAN protocol. Built with the LPC2129 ARM7 microcontroller, it reads engine temperature, door status, and indicator signals from CAN nodes and displays them in real time on an LCD.
CANTRACK is an embedded automotive monitoring system designed to read, decode, and display important vehicle parameters using the Controller Area Network (CAN) protocol. The system enables real-time monitoring of parameters such as engine temperature, door status, and vehicle indicator signals through an LCD display.

The project is implemented using the LPC2129 ARM7 microcontroller and demonstrates practical usage of CAN communication between multiple nodes in an automotive environment. The system is divided into multiple nodes that communicate through the CAN bus to ensure efficient data exchange and monitoring.

**Key Features**

Real-time vehicle parameter monitoring

CAN-based communication between multiple embedded nodes

Displays engine temperature using DS18B20 sensor

Monitors door status using switches

Controls vehicle indicators through CAN messages

Displays system status on an LCD interface

Modular architecture with Main Node, Indicator Node, and Door Node

System Architecture

**The project consists of three CAN nodes:**

**1. Main Node**

Reads engine temperature

Receives door status from Door Node

Sends indicator control signals to Indicator Node

Displays all parameters on LCD

**2. Indicator Node**

Receives indicator control messages from Main Node

Controls LED indicators accordingly

**3. Door Node**

Reads door status using active-low switches

Sends door status information to Main Node via CAN bus

**Hardware Requirements**

LPC2129 ARM7 Microcontroller

MCP2551 CAN Transceiver

LCD Display

LEDs

Switches

DS18B20 Temperature Sensor

USB to UART Converter

**Software Requirements**

Embedded C Programming

Keil µVision (Keil-C Compiler)

Flash Magic

Learning Outcomes

This project demonstrates practical understanding of:

Embedded C programming

LPC2129 microcontroller architecture

CAN bus communication protocol

Sensor interfacing

Interrupt handling

Embedded system modular design.
