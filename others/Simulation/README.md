# Simulation

This directory contains the simulation files and performance results for the DC-DC conversion stages of the **Miniature Programmable Power Supply (MPPS)**. These simulations verify the behavior of the buck-boost and boost topologies under various load conditions to ensure stability across the required voltage ranges.

## Simulation Files

### LTspice Schematics & Data
* **`MC34063_buck.asc`**: The primary simulation schematic for the MC34063-based converter.
* **`MC34063_12.log` / `MC34063_buck.log`**: Simulation log files containing operating point data and error checks.
* **`*.raw`**: Raw simulation data files for waveform analysis.



---

## Performance Results

The following waveforms document the system performance for both the single and dual output rails.

### Single Output Rail (0-12V Range)
* **`5 to 12 no load.png`**: Demonstrates the boost transition from the 5V USB-C input to the 12V maximum setpoint without a connected load.

### Dual Output Rails (±12V to ±15V Range)
These simulations verify the performance of the programmable dual supply required for analog applications like op-amps.

| Scenario | Positive Rail Waveform | Negative Rail Waveform |
| :--- | :--- | :--- |
| **No Load** | `12 to 15 no load.png` | `-15 to -12 no load.png` |
| **Under Load** | `12 to 15 load.png` | `-15 to -12 load.png` |

![12 to 15 no load](12_to_15_no_load.png)
![12 to 15 with load](12_to_15_load.png)
![-15 to -12 no load](-15_to_-12_no_load.png)
![-15 to -12 with load](-15_to_-12_no_load.png)
![5 to 12 no load](5_to_12_no_load.png)


## I–V Characterization of Single Output Supply

To evaluate the performance of the single-output supply, load testing was conducted using two resistive loads: **10 kΩ** (light load) and **50 Ω** (heavy load). The output voltage was varied across the operating range, and the corresponding current was measured.

---

### 1. 10 kΩ Load (Light Load)

- Represents near no-load condition  
- Current remains very small across the voltage range  
- Used to verify voltage regulation without significant loading effects  

#### Observations:
- Output voltage closely follows the set value  
- Minimal voltage drop due to negligible current draw  
- Confirms good open-circuit regulation  

#### I–V Data
<img width="416" height="343" alt="Screenshot 2026-04-15 at 5 43 43 AM" src="https://github.com/user-attachments/assets/f1dbbf25-69d1-4a4b-bbdc-47c403567ca3" />

*(Fill with measured values)*

---

### 2. 50 Ω Load (Heavy Load)

- Represents high current draw condition  
- Used to test load regulation and current delivery capability  

#### Observations:
- Current increases linearly with voltage (Ohm’s law behavior)  
- Noticeable voltage drop at higher currents  
- Highlights limitations due to internal resistance and converter efficiency  

#### I–V Data

<img width="448" height="343" alt="Screenshot 2026-04-15 at 5 43 51 AM" src="https://github.com/user-attachments/assets/4bf51927-4564-44a7-8f08-c3e7316a8952" />
*(Fill with measured values)*

---

### Summary

- The **10 kΩ test** confirms stable voltage regulation under light load  
- The **50 Ω test** exposes voltage drop and performance limits under heavy load  
- Results demonstrate expected behavior but also highlight non-ideal effects such as internal losses and regulation limits







---

## Design Execution Flow

To reproduce these simulation results:

1.  **Open LTspice**: Load the `MC34063_buck.asc` file.
2.  **Verify Parameters**: Ensure the input voltage is set to a fixed 5V DC, mimicking the USB-C source.
3.  **Run Simulation**: Use the `.tran` command to observe the transient response as the digital potentiometer (modeled as a variable resistor) steps through different voltage setpoints.
4.  **Analyze Ripple**: Check the output waveforms for switching noise and ripple; use these results to optimize the output filtering capacitor values before physical implementation.
