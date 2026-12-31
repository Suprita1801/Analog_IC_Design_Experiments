# MOSFET Parameter Extraction

## 1. Overview

This page summarises the final recorded NMOS and PMOS parameters obtained during **Experiment 01: MOSFET Characterization** using Cadence Virtuoso.

The equations and theoretical background used for these calculations are documented centrally in the [Common MOSFET Equations section of the main README](../../README.md#common-mosfet-equations). This avoids repeating the same formulas in every experiment.

## 2. Device Configuration

| Parameter | NMOS | PMOS |
|---|---:|---:|
| Channel width (W) | 10 µm | 10 µm |
| Channel length (L) | 4 µm | 4 µm |
| Aspect ratio (W/L) | 2.5 | 2.5 |
| Oxide thickness (Tox) | 4 nm | 4 nm |
| Oxide capacitance (Cox) | 8.63265 fF/µm² | 8.63265 fF/µm² |
| Carrier mobility (µ) | 0.0386 m²/(V·s) | 0.0075 m²/(V·s) |

## 3. Final Parameter Summary

The following values are transcribed from the experimental calculation notes.

| Extracted Parameter | NMOS | PMOS |
|---|---:|---:|
| Threshold voltage magnitude (|VTH|) | 0.450 V | 0.430 V |
| Body-effect coefficient (γ) | 0.486 | 0.561 |
| Channel-length modulation factor (λ) | 0.0131 V⁻¹ | 0.0132 V⁻¹ |
| Process fitting factor (Kfit) | 1.2 | 1.2 |
| Mobility-capacitance product (µCox) | 333.2 µA/V² | 64.75 µA/V² |
| Nominal transconductance parameter (β) | 833.0 µA/V² | 161.9 µA/V² |

**Note:** The PMOS threshold voltage is listed as a magnitude. Under the usual signed voltage convention, the PMOS threshold voltage is negative.

The nominal transconductance parameter values are calculated using the device aspect ratio of 2.5 and the mobility-capacitance products listed above.

## 4. Result

The NMOS and PMOS devices were characterized through DC transfer and output simulations. The final parameter values are summarised above for reference in subsequent analog IC design experiments.

For the underlying equations and extraction methods, refer to the [Common MOSFET Equations](../../README.md#common-mosfet-equations) in the repository's main README.
