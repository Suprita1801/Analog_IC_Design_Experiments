# Analog IC Design Experiments

Hands-on analog integrated circuit design and simulation using Cadence Virtuoso, covering MOSFET characterization, amplifier design, current mirrors, voltage references, and operational amplifiers.

## Repository Structure

Each experiment folder contains its own schematic documentation, simulation results, observations, and experiment-specific calculations.

## Common MOSFET Equations

This section collects the MOSFET equations used repeatedly throughout the experiments. Individual experiment documents can refer to this section instead of reproducing the same theory and equations.

### 1. MOSFET aspect ratio

W/L = W ÷ L

### 2. Transconductance parameter

β = μCₒₓ(W/L)

where:
- β is the MOSFET transconductance parameter.
- μ is carrier mobility.
- Cₒₓ is gate-oxide capacitance per unit area.
- W is channel width.
- L is channel length.

### 3. Drain current in the linear region

Iᴅ = K₍fit₎β[(Vɢₛ − Vₜₕ)Vᴅₛ − Vᴅₛ²/2]

### 4. Drain current in the saturation region

Iᴅ = (K₍fit₎β/2)(Vɢₛ − Vₜₕ)²(1 + λVᴅₛ)

The saturation equation includes channel-length modulation. If channel-length modulation is neglected, set λ = 0.

### 5. Threshold-voltage extraction using two points

For two measurements at the same drain and body bias:

r = √(Iᴅ₁/Iᴅ₂)

Vₜₕ = (Vɢₛ₁ − rVɢₛ₂)/(1 − r)

This two-point expression follows from the square-law saturation model, assuming the multiplicative terms other than gate overdrive remain constant between the two measurements.

### 6. Body effect

Vₜₕ = Vₜₕ₀ + γ[√(|2φғ| + Vₛᵦ) − √(|2φғ|)]

Rearranged to extract the body-effect coefficient:

γ = (Vₜₕ − Vₜₕ₀) ÷ [√(|2φғ| + Vₛᵦ) − √(|2φғ|)]

Here Vₛᵦ = Vₛ − Vᵦ. Keep the source-to-body voltage convention consistent when applying this equation.

### 7. Channel-length modulation

Iᴅ = I₀(1 + λVᴅₛ)

Using two output-characteristic points:

λ = (Iᴅ₂ − Iᴅ₁) ÷ (Iᴅ₁Vᴅₛ₂ − Iᴅ₂Vᴅₛ₁)

### 8. Small-signal transconductance

gₘ = ∂Iᴅ/∂Vɢₛ

For the ideal square-law saturation model:

gₘ = K₍fit₎β(Vɢₛ − Vₜₕ)

### 9. Small-signal output resistance

rₒ ≈ 1/(λIᴅ)

This is the first-order approximation in saturation when channel-length modulation is included.

### 10. PMOS sign convention

For PMOS devices, terminal currents and terminal voltages may appear negative in Cadence because of the simulator's reference directions. When comparing characteristic magnitudes, use |Iᴅ| and clearly state whether voltages and threshold values are signed or reported as magnitudes.

## Notation and Units

| Symbol | Meaning | Typical unit |
|---|---|---|
| Vɢₛ | Gate-to-source voltage | V |
| Vᴅₛ | Drain-to-source voltage | V |
| Vₛᵦ | Source-to-body voltage | V |
| Vₜₕ | Threshold voltage | V |
| Iᴅ | Drain current | A |
| μ | Carrier mobility | m²/(V·s) |
| Cₒₓ | Oxide capacitance per unit area | F/m² |
| β | Transconductance parameter | A/V² |
| γ | Body-effect coefficient | V¹ᐟ² |
| λ | Channel-length modulation factor | V⁻¹ |
| gₘ | Small-signal transconductance | S |
| rₒ | Small-signal output resistance | Ω |

**Model note:** These are first-order MOSFET equations used for hand calculations and interpretation. Cadence Spectre simulations use the selected compact model, which can include short-channel and other non-ideal effects not represented by the simple square-law equations.
