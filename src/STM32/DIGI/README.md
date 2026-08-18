# Hardware Design: Digital Control Board

This directory (`digi`) contains the hardware design files and firmware source for the digital control section of the **Miniature Programmable Power Supply (MPPS)**. Developed using Altium Designer, this board serves as the central "brain," managing power regulation, user interaction, and system monitoring.

---

## System Overview

The digital control board orchestrates the power supply's operation by handling user inputs via a rotary encoder, updating system status on a 16x2 LCD, and regulating the analog power stages. It utilizes an SPI-controlled digital potentiometer to replace traditional feedback resistors, enabling precise, programmable voltage adjustment.

### Key Hardware Components
* **Microcontroller (MCU):** STM32F103VCT6TR (72 MHz ARM Cortex-M3).
    * Manages real-time control logic, UI states, and ADC feedback monitoring.
* **Digital Potentiometer:** MCP4162-104E/SN.
    * Interfaces via SPI to allow software-based adjustment of the DC-DC feedback loops.
* **Display Interface:** 16x2 Character LCD Header.
    * Operates in 4-bit mode to show setpoints and real-time voltage readouts.
* **User Input:** Rotary Encoder & Push Buttons.
    * Provides a simple interface for navigating menus and adjusting output values.
* **Power Interface:** USB Type-C Connector.
    * Accepts a standard 5V, 2A input from mobile phone chargers.

---

## Directory Structure & Firmware

This folder integrates both the physical hardware design and the application-level firmware required to drive the system.

### 1. Hardware Design Files
Contains Altium Designer project files:
* `*.SchDoc`: Logical schematics for the MCU, MCP4162, LCD, and power headers.
* `*.PcbDoc`: 2D PCB layout, highlighting SPI signal integrity and power plane separation.
* **Outputs:** Includes BOM, Gerber files, and manufacturing documentation.

### 2. Microcontroller Subsystem (`Core/Src`)
Contains the custom application logic for the STM32F103VCT6TR:
* **`main.c`**: The primary program loop. Handles peripheral initialization (SPI, ADC, TIM, GPIO) and the UI state machine.
* **`stm32f1xx_it.c`**: Manages hardware interrupts for rotary encoder ticks and button presses.
* **`stm32f1xx_hal_msp.c`**: Low-level hardware initialization, such as clock gating and GPIO alternate function configuration.
* **`system_stm32f1xx.c`**: Configures the system clock to 72MHz.

### 3. Prototyping & Validation (`lcdTEST/`)
A standalone environment used to validate individual peripheral drivers before full integration:
* **LCD Validation:** Verifies the 4-bit initialization and character display logic.
* **SPI Validation:** Tests the communication protocol for setting the MCP4162 wiper position.

---

## Design Execution Flow

1.  **Hardware Verification:** Open `*.SchDoc` and `*.PcbDoc` to ensure SPI lines (CS, SCK, MOSI, MISO) are routed cleanly to prevent signal degradation.
2.  **Firmware Compilation:** Build the project within STM32CubeIDE to generate the executable binary.
3.  **Deployment:** Flash the MCU using the Serial Wire Debug (SWD) header.
4.  **Integration:** Connect to the analog power board containing the MC34063ADG (Buck-Boost) and TPS63700 (Boost) converters.
5.  **Calibration:** Use the ADC feedback loop to calibrate the software scaling against physical output voltages.

---

## Key Pin Mappings

| Peripheral | Pins |
| :--- | :--- |
| **SPI2 (Potentiometer)** | PB12 (CS), PB13 (SCK), PB14 (MISO), PB15 (MOSI) |
| **LCD (Data/Control)** | PC7, PB6, PA7, PA6 / PB5, PB4 |
| **ADC Feedback** | PA0 (ADC1) |
| **User Input** | PA8, PA9 (TIM1) |
