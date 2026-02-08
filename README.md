# MCP3008 SPI - An Arduino Library for MCP3008 using Native SPI
Public domain

## Project Overview

This project demonstrates the use of the MCP3008 10-bit Analog-to-Digital Converter (ADC) with Arduino using the native SPI communication protocol. It provides a simple and efficient interface to acquire analog sensor data and convert it into digital values for further processing.

The implementation serves as a practical example of embedded systems design, showcasing real-time data acquisition, peripheral interfacing, and low-level SPI communication using Arduino.

MCP3008 is a 10 bits, 8 channels ADC that can be controlled from an Arduino using SPI.

Adapted from https://github.com/nodesign/MCP3008

## Features

- SPI-based communication with MCP3008 ADC  
- Support for reading up to 8 analog input channels  
- Lightweight and easy-to-use Arduino library  
- Suitable for sensor data logging and embedded applications  
- Demonstrates hardware interfacing and real-time data acquisition  

## Applications

This project can be used for:

- Sensor data logging  
- Real-time monitoring systems  
- Embedded instrumentation  
- Analog signal measurement  
- Educational purposes in embedded systems and digital electronics  

## Connections

Arduino | MCP3008
------- | -------
MOSI    | D<sub>in</sub>
MISO    | D<sub>out</sub>
SCK     | CLK
any digital | CS
5/3.3V  | V<sub>dd</sub>
5/3.3V   | V<sub>ref</ref>
GND  | AGND/DGND

Note that for best perfomances, digital and analog grounding (DGND and AGND) should be connected to digital and analogic parts of your circuit and be linked at only one point.
