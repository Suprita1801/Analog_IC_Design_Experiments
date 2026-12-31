
# Experiment 01: MOSFET Characterization

## 1. Objective

To characterize NMOS and PMOS transistors using Cadence Virtuoso and study their DC current-voltage characteristics through simulation.

The experiment focuses on understanding MOSFET operating behaviour and extracting important device parameters.

## 2. Tools and Technology

- **EDA Tool:** Cadence Virtuoso
- **Simulation Environment:** ADE L
- **Simulator:** Spectre
- **Technology:** 180 nm CMOS
- **Analysis:** DC Sweep

## 3. Device Parameters

| Parameter | NMOS | PMOS |
|---|---:|---:|
| Channel Length (L) | 4 µm | 4 µm |
| Channel Width (W) | 10 µm | 10 µm |

## 4. Experimental Procedure

### Step 1: Circuit Schematic Design

- Created a new schematic in Cadence Virtuoso.
- Instantiated NMOS and PMOS transistor devices.
- Connected the required voltage sources and ground.
- Defined design variables for transistor dimensions and bias voltages.
- Checked the schematic for connectivity errors.

### Step 2: DC Analysis Configuration

- Opened ADE L.
- Selected DC analysis.
- Configured the required design variables.
- Set the appropriate sweep variable, start value, stop value and sweep step.
- Selected the transistor drain current as the output variable.

### Step 3: NMOS Transfer Characteristics

- Applied the required drain-to-source voltage.
- Swept the gate-to-source voltage.
- Plotted drain current versus gate-to-source voltage.
- Observed the transition from the off-state to the conducting region.

### Step 4: NMOS Output Characteristics

- Fixed the gate-to-source voltage.
- Swept the drain-to-source voltage.
- Plotted drain current versus drain-to-source voltage.
- Observed the linear and saturation regions.

### Step 5: PMOS Characterization

- Configured the PMOS transistor with the appropriate source and body bias conditions.
- Performed DC sweep analysis.
- Extracted the PMOS drain current.
- Applied a negative sign to the plotted drain-terminal current to display its positive magnitude.

### Step 6: Parameter Extraction

The experiment includes the extraction and analysis of:

- Threshold voltage (VTH)
- Threshold voltage under body bias
- Body-effect coefficient (γ)
- Channel-length modulation factor (λ)
- Transconductance parameter (β)

## 5. Simulation Results

Simulation waveforms and circuit screenshots will be added here after verification.

## 6. Observations and Analysis

The simulated characteristics are used to study the relationship between MOSFET terminal voltages and drain current.

The extracted parameters will be compared with the theoretical MOSFET equations.

## 7. Conclusion

This experiment provides practical experience in MOSFET characterization using Cadence Virtuoso. It establishes the foundation for subsequent analog IC design experiments involving transistor biasing, amplifier design and current reference circuits.
