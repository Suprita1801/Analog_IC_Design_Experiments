# Parameter Extraction – MOSFET Characterization

## 1. Introduction

This document presents the extraction of important NMOS and PMOS device parameters using DC simulations in Cadence Virtuoso.

The experiment investigates MOSFET current-voltage characteristics and extracts the following parameters:

- Threshold voltage (\(V_{TH}\))
- Body-effect coefficient (\(\gamma\))
- Channel-length modulation factor (\(\lambda\))
- Transconductance parameter (\(\beta\))
- Mobility-capacitance product (\(\mu C_{ox}\))

## 2. Device Configuration

| Parameter | NMOS | PMOS |
|---|---:|---:|
| Channel Width (W) | 10 µm | 10 µm |
| Channel Length (L) | 4 µm | 4 µm |
| Oxide Thickness (\(T_{ox}\)) | 4 nm | 4 nm |
| Oxide Capacitance (\(C_{ox}\)) | 8.63265 fF/µm² | 8.63265 fF/µm² |
| Carrier Mobility (\(\mu\)) | 0.0386 m²/V·s | 0.0075 m²/V·s |

## 3. Summary of Extracted Parameters

The following values are transcribed from the experimental calculation notes.

| Extracted Parameter | NMOS | PMOS |
|---|---:|---:|
| Threshold Voltage (\(V_{TH}\)) | 0.450 V | 0.430 V |
| Body-Effect Coefficient (\(\gamma\)) | 0.486 | 0.561 |
| Channel-Length Modulation (\(\lambda\)) | 0.0131 V⁻¹ | 0.0132 V⁻¹ |
| Process Fitting Parameter (\(K_{fit}\)) | 1.2 | 1.2 |
| Mobility-Capacitance Product (\(\mu C_{ox}\)) | 333.2 µA/V² | 64.75 µA/V² |

---

## 4. Threshold Voltage Extraction (\(V_{TH}\))

### 4.1 Theory

The saturation-region MOSFET square-law equation is:

\[
I_D=\frac{K_{fit}\beta}{2}(V_{GS}-V_{TH})^2(1+\lambda V_{DS})
\]

where:

\[
\beta=\mu C_{ox}\frac{W}{L}
\]

For two measurements taken at different gate voltages while keeping the other bias conditions constant:

\[
\frac{I_{D1}}{I_{D2}}=
\frac{(V_{GS1}-V_{TH})^2}
{(V_{GS2}-V_{TH})^2}
\]

Taking the square root:

\[
r=\sqrt{\frac{I_{D1}}{I_{D2}}}
\]

Rearranging:

\[
\boxed{
V_{TH}=\frac{V_{GS1}-rV_{GS2}}{1-r}
}
\]

### 4.2 NMOS numerical calculation

Simulation conditions:

- \(V_{DS}=0.8V\)
- \(V_{BS}=0V\)
- \(V_{GS}\) sweep: 0–1.8 V
- Sweep step: 10 mV

Measured values:

| Parameter | Measurement 1 | Measurement 2 |
|---|---:|---:|
| \(V_{GS}\) | 0.69 V | 0.70 V |
| \(I_D\) | 28.36684 µA | 30.64830 µA |

Current ratio:

\[
r=\sqrt{\frac{28.36684}{30.64830}}
\]

\[
r\approx0.96206
\]

Substituting:

\[
V_{TH}=
\frac{0.69-(0.96206)(0.70)}
{1-0.96206}
\]

\[
\boxed{V_{TH}\approx0.4363V}
\]

This is the preliminary two-point result from the recorded waveform markers.

The handwritten experimental summary records \(V_{TH}=0.450V\). Both values are retained for comparison.

### 4.3 PMOS threshold voltage

The PMOS threshold voltage is extracted using the corresponding PMOS transfer characteristic and the magnitude of its drain current.

The recorded experimental value is:

\[
\boxed{|V_{TH,p}|=0.430V}
\]

---

## 5. Body-Effect Coefficient (\(\gamma\))

### 5.1 Theory

The threshold voltage changes with source-to-body voltage due to the body effect.

The threshold-voltage equation is:

\[
V_{TH}=V_{TH0}+
\gamma\left(
\sqrt{|2\phi_F|+V_{SB}}-
\sqrt{|2\phi_F|}
\right)
\]

Rearranging:

\[
\boxed{
\gamma=
\frac{V_{TH}-V_{TH0}}
{\sqrt{|2\phi_F|+V_{SB}}-\sqrt{|2\phi_F|}}
}
\]

where:

- \(V_{TH0}\) is the zero-body-bias threshold voltage.
- \(V_{SB}\) is the source-to-body voltage.
- \(|2\phi_F|=0.7V\), as specified in the laboratory manual.

### 5.2 NMOS result

For the body-biased simulation:

\[
V_{BS}=-0.1V
\]

Therefore:

\[
V_{SB}=+0.1V
\]

Recorded result:

\[
\boxed{\gamma_n=0.486}
\]

### 5.3 PMOS result

Recorded result:

\[
\boxed{\gamma_p=0.561}
\]

---

## 6. Channel-Length Modulation Factor (\(\lambda\))

### 6.1 Theory

In the saturation region, channel-length modulation causes drain current to increase slightly with drain-to-source voltage.

The equation is:

\[
I_D=\frac{K_{fit}\beta}{2}
(V_{GS}-V_{TH})^2(1+\lambda V_{DS})
\]

Using two operating points:

\[
I_{D1}=I_0(1+\lambda V_{DS1})
\]

\[
I_{D2}=I_0(1+\lambda V_{DS2})
\]

Eliminating \(I_0\):

\[
\boxed{
\lambda=
\frac{I_{D2}-I_{D1}}
{I_{D1}V_{DS2}-I_{D2}V_{DS1}}
}
\]

### 6.2 NMOS numerical calculation

Simulation conditions:

- \(V_{GS}=0.65V\)
- \(V_{BS}=0V\)
- \(V_{DS}\) sweep: 0–1.8 V
- Sweep step: 10 mV

Measured values:

| Parameter | Measurement 1 | Measurement 2 |
|---|---:|---:|
| \(V_{DS}\) | 0.79 V | 0.80 V |
| \(I_D\) | 20.81417 µA | 20.81687 µA |

Substituting:

\[
\lambda=
\frac{20.81687-20.81417}
{(20.81417)(0.80)-(20.81687)(0.79)}
\]

\[
\boxed{\lambda_n\approx0.0131V^{-1}}
\]

### 6.3 PMOS result

The recorded PMOS channel-length modulation factor is:

\[
\boxed{\lambda_p=0.0132V^{-1}}
\]

The magnitude of PMOS drain current is used in the calculation.

---

## 7. Transconductance Parameter (\(\beta\))

### 7.1 Theory

The transconductance parameter is defined as:

\[
\boxed{
\beta=\mu C_{ox}\frac{W}{L}
}
\]

The saturation-region current equation is:

\[
I_D=\frac{K_{fit}\beta}{2}
(V_{GS}-V_{TH})^2(1+\lambda V_{DS})
\]

Rearranging:

\[
\boxed{
\beta=
\frac{2I_D}
{K_{fit}(V_{GS}-V_{TH})^2(1+\lambda V_{DS})}
}
\]

The experiment uses DC operating-point analysis at:

- \(V_{GS}=0.7V\)
- \(V_{DS}=0.8V\)
- \(V_{BS}=0V\)

The process fitting factor is:

\[
K_{fit}=1.2
\]

The numerical extraction should use the simulated operating-point drain current.

### 7.2 Mobility-Capacitance Product

Using the given mobility and oxide capacitance:

\[
\mu_n C_{ox}
=0.0386\times8.63265
\]

\[
\boxed{\mu_n C_{ox}\approx333.2\ \mu A/V^2}
\]

For PMOS:

\[
\mu_p C_{ox}
=0.0075\times8.63265
\]

\[
\boxed{\mu_p C_{ox}\approx64.75\ \mu A/V^2}
\]

These values are the mobility-capacitance products, before multiplication by the transistor aspect ratio.

### 7.3 Aspect-ratio calculation

\[
\frac{W}{L}=\frac{10}{4}=2.5
\]

Therefore, the nominal transconductance parameters calculated from the given mobility and oxide capacitance are:

\[
\beta_n=333.2\times2.5
\]

\[
\boxed{\beta_n\approx833.0\ \mu A/V^2}
\]

\[
\beta_p=64.75\times2.5
\]

\[
\boxed{\beta_p\approx161.9\ \mu A/V^2}
\]

These are nominal values from the supplied device parameters. They are distinct from values extracted by rearranging the square-law equation with \(K_{fit}\).

---

## 8. Final Parameter Table

| Parameter | NMOS | PMOS |
|---|---:|---:|
| \(T_{ox}\) | 4 nm | 4 nm |
| \(C_{ox}\) | 8.63265 fF/µm² | 8.63265 fF/µm² |
| \(\mu\) | 0.0386 m²/V·s | 0.0075 m²/V·s |
| \(V_{TH}\) | 0.450 V | 0.430 V |
| \(\gamma\) | 0.486 | 0.561 |
| \(\lambda\) | 0.0131 V⁻¹ | 0.0132 V⁻¹ |
| \(K_{fit}\) | 1.2 | 1.2 |
| \(\mu C_{ox}\) | 333.2 µA/V² | 64.75 µA/V² |
| \(\beta=\mu C_{ox}(W/L)\) | 833.0 µA/V² | 161.9 µA/V² |

---

## 9. Conclusion

The DC characterization of NMOS and PMOS transistors was performed using Cadence Virtuoso.

Transfer and output characteristics were obtained, and the experimental calculations were used to study threshold voltage, body effect, channel-length modulation and transconductance parameters.

The extracted device parameters provide a foundation for subsequent analog IC design experiments, including common-source amplifiers, current mirrors, differential amplifiers and operational amplifiers.
