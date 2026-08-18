
# Microcontroller Subsystem (`/stm32`)

This directory contains the complete digital control infrastructure for the Miniature Programmable Power Supply (Team TUE-20). It houses both the physical hardware design files for the digital control board and the embedded firmware required to drive the user interface and regulate the analog power stages.

## Technical Specifications
* **Input:** USB-C (5V, 2A)
* **Single Output:** 0-12V @ 0.5A
* **Dual Output:** ±12V to ±15V @ 0.2A
* **Control:** STM32F103VCT6TR Microcontroller

## Directory Structure

This subsystem is divided into two primary sub-projects:

* **`/digi` (Hardware/PCB Design):** Contains the Altium Designer project files (`.SchDoc`, `.PcbDoc`). This board features the STM32F103VCT6TR microcontroller, the MCP4162 SPI digital potentiometer, and routing for the user interface (LCD, Rotary Encoder). 
* **`/lcd` (Embedded Firmware):** Contains the STM32CubeIDE C/C++ project source code. This includes the hardware abstraction layer (HAL) configurations, peripheral initialization, and the main application loop for reading user inputs and driving the displays.

---




## System Architecture & Technical Integration

The purpose of this subsystem is to replace traditional mechanical potentiometers and analog panel meters with a fully digital, closed-loop control system. Here is how the hardware and software interact:

### 1. User Interface (Input & Output)
* **Input (Rotary Encoder):** The firmware utilizes the STM32’s advanced timer (`TIM1` on pins `PA8`/`PA9`) configured in Encoder Mode. This allows hardware-level tracking of the rotary encoder's position without consuming CPU cycles with constant interrupts, providing a smooth, lag-free user experience when dialing in target voltages.
* **Output (16x2 LCD):** The display is driven in 4-bit mode using custom GPIO bit-banging routines defined in the `lcd.c` library. This conserves microcontroller pins while providing real-time feedback of both the "Set" voltage and the "Measured" output voltage.

### 2. Digital-to-Analog Control Loop
The core innovation of this control board is its bridge to the analog DC-DC converters (TPS63700 and MC34063ADG) located on the main power board.
* **SPI Communication:** The STM32 communicates via the `SPI2` peripheral to the MCP4162-104E/SN digital potentiometer. 
* **Feedback Manipulation:** By writing precise 8-bit values to the MCP4162 via SPI, the STM32 alters the resistance in the feedback networks of the switching regulators. This forces the regulators to adjust their duty cycles, thereby programmatically stepping the output voltage up or down based on the user's input.

### 3. Safety and Monitoring
* **ADC Feedback:** Although the primary control is open-loop via the digital potentiometer, the STM32 utilizes its internal Analog-to-Digital Converter (`ADC1` on `PA0`) to monitor the actual output voltage. This allows the system to verify that the generated voltage matches the user's setpoint and display the true value on the LCD.


## Key Pin Connections

### Digital Potentiometer (MCP4162)
Used for precise software-based voltage adjustment via SPI2.
* **CS:** PB12
* **SCK:** PB13
* **MISO:** PB14
* **MOSI:** PB15

### LCD Display (16x2)
Configured in 4-bit mode for status and voltage readout.
* **Control (RS/EN):** PB5, PB4
* **Data (D4-D7):** PC7, PB6, PA7, PA6

### Feedback & UI
* **Voltage Sensing:** PA0 (ADC1)
* **User Input:** PA8, PA9 (TIM1 for Encoder/Buttons)

## Hardware Components
* **Microcontroller:** STM32F103VCT6TR
* **Inverting Buck-Boost Converter:** MC34063ADG
* **Digital Potentiometer:** MCP4162-104E/SN


---

## Compilation and Flashing Instructions

1. **Hardware Assembly:** Ensure the Altium board (`/digi`) is fully populated and that the SWD (Serial Wire Debug) header is accessible.
2. **IDE Setup:** Open the `.cproject` located in the `/lcd` folder using **STM32CubeIDE**.
3. **Dependencies:** Ensure the STMicroelectronics HAL drivers are correctly linked (specifically `stm32f1xx_hal_spi.c`, `stm32f1xx_hal_adc.c`, and `stm32f1xx_hal_tim.c`).
4. **Flashing:** Connect an ST-Link debugger to the SWD header and click "Debug/Run" in STM32CubeIDE to compile the `main.c` routine and flash the ARM Cortex-M3 processor.

