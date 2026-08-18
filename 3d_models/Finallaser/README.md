# Enclosure Design (`/finallaser`)

This directory contains the 2D vector files required to laser-cut the physical housing for the Volt-Trio Miniature Programmable Power Supply. 

![All Components](picture.jpeg)

## Directory Contents

The folder includes six individual face panels exported as `.dxf` files, which are ready to be sent to a laser cutter (designed for materials like acrylic or MDF):

* **`base.dxf`**: The bottom mounting plate where the primary PCB and control boards are seated.
* **`top.dxf`**: The top cover panel.
* **`front.dxf`**: The primary user interface panel. It includes precise, measured cutouts for:
  * The 16x2 Character LCD Display.
  * The Rotary Encoder knob for voltage adjustment.
  * Two tactile push buttons.
  * The final DC output terminals (banana jacks).
* **`back.dxf`**: The rear panel, which accommodates the primary 5V/2A USB-C power input.
* **`left.dxf` & `right.dxf`**: The side panels, featuring dedicated slotted ventilation holes to provide passive cooling for the internal DC-DC switching regulators (TPS63700 and MC34063ADG).

