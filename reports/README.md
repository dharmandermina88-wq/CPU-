# Project Documentation & Reports (`reports`)

This directory contains the official documentation and milestone reports for the Miniature Programmable Power Supply project. These documents chronicle the complete engineering lifecycle of the project, from initial conceptualization and component selection to final hardware assembly and testing.

## Overview

The reports detail the design and implementation of a compact, USB-C powered (5V/2A) programmable power supply capable of providing variable single and dual outputs. They serve as the theoretical and practical foundation for the hardware and firmware found in the rest of this repository.

## Document Contents

* **`Milestone_1.pdf` - System Architecture & Conceptual Design**
  * Defines the core project specifications and target parameters.
  * Contains the high-level system block diagrams.
  * Details the initial component selection process, including the choice of the STM32F103VCT6TR microcontroller, MCP4162 digital potentiometer, and the specific DC-DC converter topologies (Boost and Buck-Boost).

* **`Milestone_2.pdf` - Hardware Design & Schematic Capture**
  * Documents the translation of the system architecture into electronic schematics.
  * Includes theoretical calculations for the feedback loops, inductor sizing, and voltage dividers.
  * Details the PCB layout considerations, focusing on the separation of the digital control board and the analog power stages to minimize switching noise.

* **`Milestone_3.pdf` - Final Integration & Testing**
  * Covers the final hardware assembly and firmware integration.
  * Details the implementation of the SPI communication protocol, ADC feedback monitoring, and the user interface (LCD and rotary encoder).
  * Provides testing results, voltage output validation, and final project conclusions.

## Repository Context

These reports provide the necessary context to understand the code and hardware designs located in the other project directories:
* The firmware detailed in these reports can be found in the `digi/Core/Src` and `lcd` folders.
* The PCB designs discussed are located in the pcb hardware folder.

