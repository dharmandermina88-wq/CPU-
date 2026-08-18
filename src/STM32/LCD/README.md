# Miniature Programmable Power Supply - LCD & SPI Control Test

This directory contains the core application code for testing the microcontroller interface of the Miniature Programmable Power Supply project. It validates the STM32F103VCT6TR microcontroller's ability to drive a 16x2 LCD display and communicate with the MCP4162-104E/SN digital potentiometer via SPI.

## Hardware Specifications

* **Microcontroller:** STM32F103VCT6TR (ARM Cortex-M3)
* **Digital Potentiometer:** MCP4162-104E/SN (100 kΩ, 256 steps, SPI interface)
* **Display:** Standard 16x2 Character LCD (operated in 4-bit mode)
* **Input:** Rotary Encoder (TIM1 Interface) & Push Button

## Pin Mapping

Based on the configuration in `main.c` and `stm32f1xx_hal_msp.c`, ensure your hardware is wired as follows:

### LCD Connections (4-bit Mode)
| LCD Pin | STM32 Pin | Note |
| :--- | :--- | :--- |
| RS | PB5 | Register Select |
| EN | PB4 | Enable |
| D4 | PC7 | Data Line 4 |
| D5 | PB6 | Data Line 5 |
| D6 | PA7 | Data Line 6 |
| D7 | PA6 | Data Line 7 |

### MCP4162 Digital Potentiometer (SPI2)
| Potentiometer Pin | STM32 Pin | Note |
| :--- | :--- | :--- |
| CS | PB12 | Chip Select (Software controlled) |
| SCK | PB13 | SPI2 Clock |
| SDI / MOSI | PB15 | SPI2 Master Out Slave In |
| SDO / MISO | PB14 | SPI2 Master In Slave Out |

### Additional Peripherals
| Peripheral | STM32 Pin | Note |
| :--- | :--- | :--- |
| ADC Input | PA0 | Voltage feedback monitoring |
| Encoder CH1 | PA8 | TIM1 Encoder Input |
| Encoder CH2 | PA9 | TIM1 Encoder Input |
| Push Button | GPIO EXTI | Connected to B1_Pin |
| Status LED | PA5 | Toggled in main loop (LD2) |

## File Structure & Descriptions

* `main.c`: Contains the main application loop, peripheral initialization calls, and the SPI wrapper functions (`SetResistance`, `ReadResistance`) to control the MCP4162.
* `stm32f1xx_hal_msp.c`: MCU Support Package. Contains the low-level hardware initialization (clock enables, GPIO routing) for ADC1, SPI2, TIM1, and USART2.
* `stm32f1xx_it.c`: Interrupt Service Routines (ISRs). Handles SysTick, HardFaults, and TIM1/EXTI interrupts.
* `lcd.c` / `lcd.h`: Custom library for driving the 16x2 LCD in 4-bit mode.
* `system_stm32f1xx.c`: CMSIS Cortex-M3 Device Peripheral Access Layer System Source File. Sets up the system clock.
* `syscalls.c` / `sysmem.c`: Minimal system calls and memory allocation definitions for STM32CubeIDE.

## Dependencies (HAL Drivers)

**Important:** This code requires the STMicroelectronics HAL drivers to compile. Ensure the following files are present in your `Drivers/STM32F1xx_HAL_Driver/Src` folder:
* `stm32f1xx_hal_spi.c` (Required for the MCP4162)
* `stm32f1xx_hal_adc.c` & `stm32f1xx_hal_adc_ex.c`
* `stm32f1xx_hal_tim.c` & `stm32f1xx_hal_tim_ex.c`
* `stm32f1xx_hal_uart.c`
* `stm32f1xx_hal_gpio.c`
* `stm32f1xx_hal.c`, `stm32f1xx_hal_rcc.c`, `stm32f1xx_hal_cortex.c`, `stm32f1xx_hal_dma.c`
