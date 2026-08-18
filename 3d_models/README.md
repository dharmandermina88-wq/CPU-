# Enclosure Design & CAD Models

This directory contains the physical enclosure designs, 3D models, and manufacturing files for the **Miniature Programmable Power Supply**. 

Designed for portability and ease of use, this custom chassis houses the internal PCB, STM32 microcontroller, LCD display, rotary encoder, and output terminals.

## Directory Contents

### 1. Full Body Assembly
This sub-section contains the complete, assembled 3D model of the power supply housing.
* **Fusion 360 Source File:** The master CAD file containing the parametric design of the entire main chassis. Use this file if you need to modify internal standoffs or adjust the overall dimensions.
* **Reference Render/Picture:** An image showing the final assembled look of the power supply, featuring the angled front panel, screen cutout, and "DUAL OUTPUT" labeling.

![Full Body Assembly Render](Whole_Body/picture.jpeg)
![FRONT](Whole_Body/FRONT.png)

### 2. Laser-Cut Side Panels
This sub-section contains the files required to manufacture the side enclosing panels.
* **Model Files (`.stl`):** The geometry files for the individual side panels. *(Note: If you are sending these directly to a 2D laser cutter, you may need to project the faces and export them as `.dxf` or `.svg` from Fusion 360).*
* **Reference Pictures:** Images detailing the visual appearance and orientation of each specific side panel.
![Final Laser Cut](---<img width="609" height="546" alt="LASERCUT" src="https://github.com/user-attachments/assets/0d3c2bf9-a901-43cd-bba0-882150da4a11" />



## Manufacturing & Assembly Guidelines

### 3D Printing the Main Chassis
* **Recommended Material:** It is highly recommended to use **PETG, ABS, or ASA** rather than standard PLA. The internal DC-DC converters (buck/boost) will generate heat during operation, and higher-temperature materials will prevent the chassis from warping.
* **Orientation & Supports:** For the best surface finish on the user-facing side, print the main body with the front angled face flat on the build plate (if your printer geometry allows) or use tree supports for the internal overhangs.

### Laser Cutting the Sides
* **Material:** 3mm tinted or opaque acrylic is recommended for a clean, professional finish that contrasts nicely with the 3D-printed body.
* **Assembly:** The side panels are designed to slot or screw seamlessly into the sides of the main 3D-printed body to enclose the electronics.

### Hardware Integration
The front panel cutouts are dimensioned specifically for your project's hardware components:
* **Display:** Cutout for the standard LCD screen module to monitor set and actual voltages.
* **Control:** Center hole for mounting the rotary encoder (linked to the MCP4162 digital potentiometer).
* **Terminals:** Standard spacing for the banana jack binding posts (Positive, Ground, Negative) as shown in the render.
