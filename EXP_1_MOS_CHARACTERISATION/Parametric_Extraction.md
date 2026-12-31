# MOSFET Parameter Extraction

## 1. Overview

This document records the parameter calculations for the NMOS and PMOS devices characterized in **Experiment 01: MOSFET Characterization** using Cadence Virtuoso and Spectre.

The extraction procedure follows the laboratory handout:

- Threshold voltage, \(V_{TH}\), from the transfer characteristic.
- Body-effect coefficient, \(\gamma\), from transfer curves at two body-bias conditions.
- Channel-length modulation factor, \(\lambda\), from the output characteristic.
- Transconductance parameter, \(\beta=\mu C_{ox}(W/L)\), using the square-law model and DC operating-point current.

> **Reporting convention:** The NMOS/PMOS values in the summary table are transcribed from the experimenter's handwritten calculation notes. Where actual marker readings are available in this document, the calculation is shown separately. The two are not silently substituted for one another.

## 2. Device dimensions and process parameters

| Parameter | NMOS | PMOS |
|---|---:|---:|
| Channel width, \(W\) | \(10~\mu\text{m}\) | \(10~\mu\text{m}\) |
| Channel length, \(L\) | \(4~\mu\text{m}\) | \(4~\mu\text{m}\) |
| Oxide thickness, \(T_{ox}\) | \(4~\text{nm}\) | \(4~\text{nm}\) |
| Oxide capacitance, \(C_{ox}\) | \(8.63265~\text{fF}/\mu\text{m}^2\) | \(8.63265~\text{fF}/\mu\text{m}^2\) |
| Carrier mobility, \(\mu\) | \(0.0386~\text{m}^2/(\text{V}\cdot\text{s})\) | \(0.0075~\text{m}^2/(\text{V}\cdot\text{s})\) |
| Nominal zero-body-bias threshold magnitude | \(0.450~\text{V}\) | \(0.430~\text{V}\) |

The aspect ratio used for both devices is

\[
\frac{W}{L}=\frac{10}{4}=2.5.
\]

## 3. Summary of recorded results

The following values are the experimenter's recorded results from the handwritten calculation notes.

| Parameter | NMOS | PMOS |
|---|---:|---:|
| Threshold voltage magnitude, \(|V_{TH}|\) | \(0.450~\text{V}\) | \(0.430~\text{V}\) |
| Body-effect coefficient, \(\gamma\) | \(0.486\) | \(0.561\) |
| Channel-length modulation factor, \(\lambda\) | \(0.0131~\text{V}^{-1}\) | \(0.0132~\text{V}^{-1}\) |
| Process fitting factor, \(K_{fit}\) | \(1.2\) | \(1.2\) |
| Mobility-capacitance product, \(\mu C_{ox}\) | \(333.2~\mu\text{A}/\text{V}^2\) | \(64.75~\mu\text{A}/\text{V}^2\) |

The PMOS threshold voltage is reported here as a **magnitude**. In a signed voltage convention, the PMOS threshold voltage is negative.

---

## 4. Threshold-voltage extraction, \(V_{TH}\)

### 4.1 Simulation conditions

For the NMOS transfer characteristic, the handout specifies:

| Bias or sweep setting | Value |
|---|---:|
| \(V_{DS}\) | \(0.8~\text{V}\) |
| \(V_{BS}\) | \(0~\text{V}\) |
| \(V_{GS}\) sweep | \(0\) to \(1.8~\text{V}\) |
| Sweep increment | \(10~\text{mV}\) |
| Current samples for extraction | \(V_{GS}=0.69~\text{V}\) and \(0.70~\text{V}\) |

### 4.2 Two-point square-law method

The saturation-region equation used in the handout is

\[
I_D=\frac{K_{fit}\beta}{2}
(V_{GS}-V_{TH})^2(1+\lambda V_{DS}),
\]

where

\[
\beta=\mu C_{ox}\frac{W}{L}.
\]

For two measurements taken at the same \(V_{DS}\), with the same device and body bias, the constant factors cancel:

\[
\frac{I_{D1}}{I_{D2}}=
\frac{(V_{GS1}-V_{TH})^2}
{(V_{GS2}-V_{TH})^2}.
\]

Define

\[
r=\sqrt{\frac{I_{D1}}{I_{D2}}}.
\]

Then

\[
r=\frac{V_{GS1}-V_{TH}}{V_{GS2}-V_{TH}},
\]

and solving for threshold voltage gives

\[
\boxed{
V_{TH}=\frac{V_{GS1}-rV_{GS2}}{1-r}
}.
\]

### 4.3 NMOS numerical example using the recorded waveform markers

The two marker readings previously recorded from the NMOS transfer curve are:

| Quantity | Point 1 | Point 2 |
|---|---:|---:|
| \(V_{GS}\) | \(0.6901538~\text{V}\) | \(0.7011765~\text{V}\) |
| \(I_D\) | \(28.36684~\mu\text{A}\) | \(30.64830~\mu\text{A}\) |

First calculate the ratio:

\[
r=\sqrt{\frac{28.36684}{30.64830}}
\approx 0.96206.
\]

Substitute the two gate voltages:

\[
V_{TH}=
\frac{0.6901538-(0.96206)(0.7011765)}
{1-0.96206}.
\]

This gives an approximate two-point result of

\[
\boxed{V_{TH,\text{2-point}}\approx 0.411~\text{V}}.
\]

**Important:** The marker positions were not exactly \(0.690~\text{V}\) and \(0.700~\text{V}\). Therefore, this calculation uses the actual marker coordinates recalled from the plotted waveform and is not the same as a calculation using exact sweep samples.

A separate calculation using the rounded values \(0.690~\text{V}\), \(0.700~\text{V}\), \(28.36684~\mu\text{A}\), and \(30.64830~\mu\text{A}\) gives approximately \(0.436~\text{V}\). Use exact sweep-point samples for the final reported extraction.

The handwritten summary records \(0.450~\text{V}\) for NMOS. That recorded result is retained in Section 3; it should not be described as numerically identical to either preliminary two-point calculation.

### 4.4 PMOS threshold voltage

For PMOS, use the magnitude of the drain current and the source-referenced gate voltage magnitude when applying the analogous two-point method. The recorded threshold-voltage magnitude is

\[
\boxed{|V_{TH,p}|=0.430~\text{V}}.
\]

---

## 5. Body-effect coefficient, \(\gamma\)

### 5.1 Theory

The threshold voltage depends on source-to-body voltage. For the NMOS convention used here,

\[
V_{TH}=V_{TH0}+
\gamma\left[
\sqrt{|2\phi_F|+V_{SB}}-\sqrt{|2\phi_F|}
\right].
\]

Rearranging,

\[
\boxed{
\gamma=
\frac{V_{TH}-V_{TH0}}
{\sqrt{|2\phi_F|+V_{SB}}-\sqrt{|2\phi_F|}}
}.
\]

The handout specifies

\[
|2\phi_F|=0.7~\text{V}.
\]

### 5.2 NMOS body-bias condition

The handout sets \(V_{BS}=-0.1~\text{V}\). Since

\[
V_{SB}=V_S-V_B=-V_{BS},
\]

the corresponding source-to-body voltage is

\[
V_{SB}=+0.1~\text{V}.
\]

Thus the NMOS calculation uses

\[
\gamma_n=
\frac{V_{TH}(V_{SB}=0.1)-V_{TH0}}
{\sqrt{0.7+0.1}-\sqrt{0.7}}.
\]

The handwritten result is

\[
\boxed{\gamma_n=0.486}.
\]

For a complete numerical audit, retain the two body-biased NMOS current samples at \(V_{GS}=0.69~\text{V}\) and \(0.70~\text{V}\), calculate \(V_{TH}(V_{SB}=0.1)\) using Section 4.2, and substitute that threshold into the equation above.

### 5.3 PMOS result

The handwritten calculation notes record

\[
\boxed{\gamma_p=0.561}.
\]

The PMOS body-effect equation must use a consistent PMOS source/body voltage and threshold-voltage sign convention. The magnitude-only NMOS expression above should not be copied into a signed PMOS calculation without adapting the voltage definitions.

---

## 6. Channel-length modulation factor, \(\lambda\)

### 6.1 Theory

In the saturation region, the handout models drain current as

\[
I_D=I_0(1+\lambda V_{DS}),
\]

where \(I_0\) contains the terms independent of \(V_{DS}\).

For two output-characteristic samples,

\[
I_{D1}=I_0(1+\lambda V_{DS1}),
\]

\[
I_{D2}=I_0(1+\lambda V_{DS2}).
\]

Eliminating \(I_0\) gives

\[
\boxed{
\lambda=
\frac{I_{D2}-I_{D1}}
{I_{D1}V_{DS2}-I_{D2}V_{DS1}}
}.
\]

### 6.2 NMOS numerical calculation

Simulation conditions from the handout:

- \(V_{GS}=0.65~\text{V}\)
- \(V_{BS}=0~\text{V}\)
- \(V_{DS}\) swept from \(0\) to \(1.8~\text{V}\)
- Sweep increment: \(10~\text{mV}\)

Recorded marker readings:

| Quantity | Point 1 | Point 2 |
|---|---:|---:|
| \(V_{DS}\) | \(0.79~\text{V}\) | \(0.80~\text{V}\) |
| \(I_D\) | \(20.81417~\mu\text{A}\) | \(20.81687~\mu\text{A}\) |

Substitution:

\[
\lambda=
\frac{20.81687-20.81417}
{(20.81417)(0.80)-(20.81687)(0.79)}.
\]

Because both currents are expressed in \(\mu\text{A}\), the current unit cancels in the ratio. The result is

\[
\boxed{\lambda_n\approx 0.0131~\text{V}^{-1}}.
\]

### 6.3 PMOS result

Using the magnitude of PMOS drain current consistently, the handwritten notes record

\[
\boxed{\lambda_p=0.0132~\text{V}^{-1}}.
\]

---

## 7. Transconductance parameter, \(\beta\)

### 7.1 Definition

The device transconductance parameter is

\[
\boxed{
\beta=\mu C_{ox}\frac{W}{L}
}.
\]

The process-adjusted saturation-current equation in the handout is

\[
I_D=\frac{K_{fit}\beta}{2}
(V_{GS}-V_{TH})^2(1+\lambda V_{DS}).
\]

Therefore, extracting \(\beta\) from the simulated drain current gives

\[
\boxed{
\beta=
\frac{2I_D}
{K_{fit}(V_{GS}-V_{TH})^2(1+\lambda V_{DS})}
}.
\]

The handout specifies the DC operating-point bias conditions:

- \(V_{GS}=0.70~\text{V}\)
- \(V_{DS}=0.80~\text{V}\)
- \(V_{BS}=0~\text{V}\)

It also gives \(K_{fit}\approx1.2\) for the stated 180-nm process and channel-length condition.

**To complete a numerical operating-point extraction**, insert the drain current reported by the Cadence DC operating-point analysis into the boxed equation. Do not infer that current from a different bias point.

### 7.2 Mobility-capacitance product

Using the process values in the handout:

For NMOS,

\[
\mu_n C_{ox}
=0.0386\times 8.63265
\approx 0.3332~\text{mA}/\text{V}^2.
\]

Therefore,

\[
\boxed{\mu_n C_{ox}\approx333.2~\mu\text{A}/\text{V}^2}.
\]

For PMOS,

\[
\mu_p C_{ox}
=0.0075\times 8.63265
\approx 0.06475~\text{mA}/\text{V}^2,
\]

so

\[
\boxed{\mu_p C_{ox}\approx64.75~\mu\text{A}/\text{V}^2}.
\]

These are mobility-capacitance products. They are not yet the full \(\beta\), because the aspect ratio \(W/L\) must also be included.

### 7.3 Nominal \(\beta\) from process parameters

With

\[
\frac{W}{L}=2.5,
\]

the nominal parameter values calculated from \(\mu C_{ox}(W/L)\) are:

\[
\beta_n=333.2\times 2.5
\approx833.0~\mu\text{A}/\text{V}^2,
\]

\[
\beta_p=64.75\times 2.5
\approx161.9~\mu\text{A}/\text{V}^2.
\]

These are nominal values calculated from the tabulated process mobility and oxide capacitance. They are distinct from a value extracted using the process-adjusted square-law equation and a simulated operating-point current.

---

## 8. Final recorded parameter table

| Parameter | NMOS | PMOS |
|---|---:|---:|
| Oxide thickness, \(T_{ox}\) | \(4~\text{nm}\) | \(4~\text{nm}\) |
| Oxide capacitance, \(C_{ox}\) | \(8.63265~\text{fF}/\mu\text{m}^2\) | \(8.63265~\text{fF}/\mu\text{m}^2\) |
| Mobility, \(\mu\) | \(0.0386~\text{m}^2/(\text{V}\cdot\text{s})\) | \(0.0075~\text{m}^2/(\text{V}\cdot\text{s})\) |
| Threshold voltage magnitude, \(|V_{TH}|\) | \(0.450~\text{V}\) | \(0.430~\text{V}\) |
| Body-effect coefficient, \(\gamma\) | \(0.486\) | \(0.561\) |
| Channel-length modulation, \(\lambda\) | \(0.0131~\text{V}^{-1}\) | \(0.0132~\text{V}^{-1}\) |
| Process fitting factor, \(K_{fit}\) | \(1.2\) | \(1.2\) |
| Mobility-capacitance product, \(\mu C_{ox}\) | \(333.2~\mu\text{A}/\text{V}^2\) | \(64.75~\mu\text{A}/\text{V}^2\) |
| Nominal \(\beta=\mu C_{ox}(W/L)\) | \(833.0~\mu\text{A}/\text{V}^2\) | \(161.9~\mu\text{A}/\text{V}^2\) |

## 9. Conclusion

The NMOS and PMOS DC characteristics were simulated in Cadence Virtuoso. The transfer characteristics were used for threshold-voltage and body-effect analysis, while the output characteristics were used to estimate channel-length modulation. The process mobility and oxide-capacitance values were used to calculate nominal transconductance parameters.

The equations and numerical examples in this document show the calculation procedure. Values from the handwritten summary are identified separately from calculations based on the waveform markers so that the results remain traceable and reproducible.
