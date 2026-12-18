# Design and Implementation of a 4-Bit SAR ADC

A 4-bit Successive Approximation Register (SAR) Analog-to-Digital Converter designed and simulated using **180 nm CMOS technology** in Cadence Virtuoso.

## 1. Project Overview

This project focuses on the design, implementation, and functional verification of a 4-bit SAR ADC using Cadence Virtuoso.

The ADC uses a successive approximation technique (binary search) to convert an analog input voltage into a 4-bit digital output.

The design consists of four major functional blocks:

- Sample-and-Hold (S/H) Circuit
- Two-Stage Comparator
- R–2R Ladder Digital-to-Analog Converter (DAC)
- SAR Control Logic

Each functional block was designed and simulated individually before integration into the complete ADC.

## 2. Design Specifications

| Parameter | Specification |
|---|---|
| ADC Architecture | Successive Approximation Register |
| Resolution | 4-bit |
| Number of Quantization Levels | 16 |
| CMOS Technology | 180 nm |
| Supply Voltage (VDD) | 3.3 V |
| Reference Voltage (Vref) | 3.3 V |
| Sampling Rate | 1 MS/s |
| Conversion Time | 1 µs |
| LSB Voltage | 206.25 mV |
| Power Consumption | Approximately 0.50 mW |
| Design Tool | Cadence Virtuoso |
| Simulator | Spectre |

## 3. System Architecture

The SAR ADC operates through successive comparisons between the sampled input voltage and the DAC-generated trial voltage.

The comparator determines whether each trial bit should be retained or cleared. The SAR control logic processes the bits sequentially, starting from the Most Significant Bit (MSB) and proceeding towards the Least Significant Bit (LSB).

After four successive comparisons, the final 4-bit digital output is obtained.

## 4. Circuit Implementation

### 4.1 Sample-and-Hold Circuit

- Implemented using a CMOS transmission gate consisting of NMOS and PMOS transistors.
- Uses a 1 pF hold capacitor.
- Samples the analog input when the clock is high and holds the sampled voltage when the clock is low.

![Sample and Hold Circuit](Images/Sample_hold.jpeg)

### 4.2 Comparator

- Implemented using a two-stage comparator.
- The first stage uses a differential amplifier with a PMOS current-mirror load.
- The second stage provides amplification to generate a logic-level output.
- Comparator bias voltage: 0.5 V.

![Comparator Circuit](Images/comparator.jpeg)

### 4.3 R–2R Ladder DAC

The DAC uses an R–2R ladder architecture to convert the digital trial code into an equivalent analog voltage.

- R = 250 kΩ
- 2R = 500 kΩ

The output voltage is determined by:

**VDAC = Vref × (8D3 + 4D2 + 2D1 + D0) / 16**

![R2R DAC](Images/DAC.jpeg)

### 4.4 D Flip-Flop

NAND-based master-slave D flip-flops are used in the SAR control logic to store and update digital information during successive approximation.

![D Flip Flop](Images/D_FlipFlop.jpeg)

### 4.5 SAR Control Logic

The SAR control logic consists of a sequencing section and a bit-storage section.

- The sequencing section controls the order of bit trials.
- The storage section retains the comparator decisions to generate the final digital output.

![SAR Logic](Images/SAR.jpeg)

## 5. Top-Level ADC Implementation

The individual circuit blocks were integrated to form the complete 4-bit SAR ADC.

The sample-and-hold circuit provides a stable input voltage during conversion. The comparator evaluates the DAC output against the sampled input, while the SAR logic updates the digital code.

![Top Level ADC](Images/top_adc.jpeg)

## 6. Simulation Results

The complete ADC was verified using transient simulations with ramp and sinusoidal input signals.

### 6.1 Ramp Input Response

A piecewise-linear ramp input ranging approximately from 92.8 mV to 3.289 V was applied.

The simulation successfully produced all 16 digital output codes, from `0000` to `1111`, in the correct sequence without missing or repeated codes.

![Ramp Input Response](Images/ramp_Response.jpeg)

### 6.2 Sinusoidal Input Response

A full-scale sinusoidal input with:

- Offset: 1.65 V
- Amplitude: 1.65 V
- Frequency: 100 kHz

was applied to verify the ADC response.

The digital output followed the variation of the input signal over two cycles.

![ADC Output](Images/OUTPUT.jpeg)

## 7. Power Consumption

The average supply current measured during simulation was:

**Iavg = 152.4 µA**

Power consumption was calculated as:

**P = VDD × Iavg**

**P = 3.3 × 152.4 µA ≈ 0.50 mW**

## 8. Limitations

- The 4-bit architecture provides only 16 distinct output levels.
- Ideal voltage-controlled switches are used in the R–2R DAC.
- The DAC is directly connected to the comparator without an op-amp buffer.

## 9. Future Work

- Extend the ADC design to higher resolutions.
- Implement CMOS switches in the R–2R DAC.
- Introduce an op-amp buffer between the DAC and comparator.
- Further improve overall circuit performance.
- Evaluate static linearity parameters such as DNL and INL.

## 10. Tools and Technologies

- Cadence Virtuoso
- Cadence ADE Assembler
- Spectre Simulator
- GPDK 180 nm CMOS Technology

## 11. Project Status

**Completed:** Circuit design, individual block simulations, top-level integration, and functional verification.
---

## Project By

Navyashree R  
Electronics Engineering (VLSI and Embedded Systems)  
Chanakya University
