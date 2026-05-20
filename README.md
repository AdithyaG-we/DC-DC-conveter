# DC-DC Boost Converter

## Overview
This project implements a DC-DC Boost Converter, a power electronic circuit designed to step up a lower DC input voltage to a higher regulated DC output voltage. The converter operates using a high-frequency switching device, an inductor, a diode, and an output filter capacitor to efficiently transfer energy from the source to the load.

The converter can operate in both Continuous Conduction Mode (CCM) and Discontinuous Conduction Mode (DCM) depending on the load conditions and circuit parameters.

---

## Features
- Step-up DC voltage conversion
- High-efficiency switching operation
- PWM-based duty cycle control
- Continuous and discontinuous conduction mode operation
- Compact and low-cost design
- Suitable for battery-powered and renewable energy applications

---

## Specifications

| Parameter | Value |
|-----------|-------|
| Input Voltage | 14 V DC |
| Output Voltage | 20 V DC |
| Maximum Output Current | 1 A |
| Rated Output Power | 20 W |
| Switching Frequency | 7.5 kHz |
| Inductor Value | 1 mH |
| Output Capacitor | 220 µF |
| Duty Cycle Range | 30 % – 35 % |
| Efficiency | 96 %  |

---

## Circuit Components
- Power MOSFET Switch
- Inductor
- Fast Recovery/Schottky Diode
- Output Filter Capacitor
- PWM Controller(Gate driver)
- Input Power Source
- Load Resistance

---

## Operating Principle

### Switch ON
- The MOSFET conducts.
- The inductor stores energy from the input source.
- The diode remains reverse-biased.

### Switch OFF
- The MOSFET turns off.
- The inductor releases stored energy through the diode.
- Energy is delivered to the load and output capacitor.
- The output voltage becomes greater than the input voltage.

For an ideal boost converter operating in CCM:

Vout = Vin / (1 - D)

Where:
- Vout = Output Voltage
- Vin = Input Voltage
- D = Duty Cycle

---

---

## Testing and Validation
The converter performance was evaluated by:
- Measuring input and output voltages
- Monitoring inductor current waveforms
- Observing switch-node voltage using an oscilloscope
- Calculating efficiency under varying load conditions
- Verifying CCM and DCM operation

---

