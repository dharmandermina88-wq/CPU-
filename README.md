<!-- Do Not Change the below line. It will affect your workflow badge -->
[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/9lqHKop1)

![Docs Added](https://github.com/edl-iitb/edl-26-project-submission-edl26_tue20/actions/workflows/classroom.yml/badge.svg)

<!-- ADD YOUR CHANGES AFTER THIS LINE -->

### EDL 2026 Project Submission Repository.

### VolTrio - Miniature Power supply 
### Group : TUE-20
### Team Members:
- Lakshya Mehar - 23B1261
- Deepanshu Mandawat - 23B1297
- Dharmander Mina - 23B1298
- Hitesh Meena - 23B3925
- Sindhu Banoth - 21D070019

---

## Context: Problem & Solution

**Problem:** Standard benchtop power supplies are bulky, expensive, and tethered to workstations, making them inaccessible for rapid prototyping or on-the-go experiments. 

**Solution:** We designed and fabricated a compact, digitally programmable DC power supply that operates entirely off a standard 5V/2A USB-C mobile charger. It provides precisely controlled outputs (0-12V single, and ±12V to ±15V dual).

![Our Final working Model](3d_models/Picture_Final_Model.png)

---

## Repository Structure

* **`/stm32`**: Contains all firmware and digital hardware design files.
  * `digi/`: Altium Designer hardware files for the control board and main STM32CubeIDE application firmware.
  * `lcdTEST/`: Standalone peripheral prototyping project for validating the LCD and SPI protocol.
* **`/pcb`**: KiCad hardware design files (`design.kicad_sch`, `design.kicad_pcb`) for the integrated analog power stages.
* **`/reports`**: Contains Milestone documentation: Milestone 1 (architecture), Milestone 2 (hardware design), and Milestone 3 (assembly & testing).
* **`/3d_models`**: Contains Fusion 3D model, and laser cut components, with rendered images.
* **`/others`**: Contains assembly and wiring diagrams, datasheets of the components used, simulations of no load and with load for all three supplies 12V to 15V, -15V to -12V and 0V to 12V.



---

## System Diagrams

### Functional Block Diagram
![System Functional Block Diagram](pcb/picture_block_diagram.png)
*Figure 1: High-Level System Architecture*


**System Architecture:**
* **Control:** An STM32F103VCT6TR MCU acts as the brain, processing input from a rotary encoder and displaying voltages on a 16x2 LCD.
* **Power Stages:** Utilizes a Boost converter (TPS63700) and a Buck-Boost converter (MC34063ADG).
* **Digital Feedback:** The MCU uses SPI to control an MCP4162-104E/SN digital potentiometer, replacing analog feedback loops, and monitors the final output via onboard ADC for closed-loop stability.




## Reflection (12-Week Course)

### Technical Learnings
- Built a multi-output DC power supply using switching regulators; observed significant differences between theoretical design and real performance  
- High ripple and switching noise affected output stability and measurement accuracy  
- Feedback control required iterative tuning beyond calculated values  
- STM32 ADC integration highlighted the need for proper filtering, buffering, and grounding  

### Team Challenges
- Subsystems were developed independently, but integration revealed mismatches (especially grounding and interfacing)  
- Hardware debugging required collaborative effort and slowed progress  
- Iteration time for hardware was underestimated  

### Adaptations
- Shifted from theory-driven design to empirical tuning (component values, filtering, layout adjustments)   
- Simplified features to prioritize a stable working prototype  

### Incomplete Features
- **Active current limiting:** Unstable due to sensing and control loop interaction  
- **ADC-based voltage measurement:** Inaccurate due to switching noise and lack of proper analog front-end  
- **Voltage control:** Potentiometer too sensitive for fine adjustment  
- **PCB layout:** Functional but not optimized for noise and high-current paths  

### Future Work
- Add RC filtering and op-amp buffering before ADC  
- Implement dedicated current-sense amplifier and fast current limiting  
- Replace potentiometer with multi-turn or digital control   
- Add LC/π output filters for cleaner output  

### Summary
The system is functional but limited by noise, control sensitivity, and layout constraints. The project emphasized the importance of non-ideal effects and practical trade-offs in power electronics design.



