# Microcontroller Subsystem & Firmware

This directory contains the firmware and digital hardware design files for the **Miniature Programmable Power Supply** project. It serves as the "brain" of the system, housing the code and layouts necessary to control the power stages, read user inputs, and drive the display.

## Directory Structure

This folder is divided into two primary sub-projects:

### 1. `digi/` (Final Digital Control Board)
This is the primary production folder for the digital control section.
* **Hardware:** Contains the Altium Designer schematic and PCB layout for the digital board. It encompasses the STM32F103VCT6TR MCU, the SPI digital potentiometer (MCP4162), and the user interface headers.
* **Firmware:** Contains the final STM32CubeIDE project (`Core/Src`, etc.) that handles the rotary encoder inputs, UI state machine, ADC feedback polling, and the closed-loop control of the DC-DC converters.

### 2. `lcdTEST/` (Peripheral Prototyping)
This is a standalone testing and validation environment. 
* **Purpose:** Before integrating all components into the final `digi` board, this STM32CubeIDE project was used to validate individual peripheral drivers.
* **Key Tests:** It specifically isolates the code required to drive the 16x2 character LCD in 4-bit mode and verifies the SPI communication protocol used to set the wiper position on the MCP4162 digital potentiometer.

## System Architecture Context

The firmware in these folders is designed to run on an **STM32F103VCT6TR** (ARM Cortex-M3) microcontroller. The code is responsible for:
1. **User Interface:** Reading the rotary encoder and push
