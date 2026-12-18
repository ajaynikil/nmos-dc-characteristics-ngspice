# NMOS DC Characteristics Simulation Using ngspice

## Overview
An introductory NMOS transistor DC characteristic simulation performed using ngspice and a Level-1 MOSFET model.

## Objective
To investigate the relationship between gate-to-source voltage (VGS) and drain current (ID).

## Tools Used
- ngspice 42
- Ubuntu 24.04 LTS
- WSL2

## Circuit Configuration
- Drain supply (VDS): 5 V
- Gate voltage sweep (VGS): 0–5 V
- Sweep increment: 0.1 V
- MOSFET: NMOS

## MOSFET Model Parameters

| Parameter | Value |
|---|---:|
| Threshold voltage (VTO) | 1 V |
| KP | 100 µA/V² |
| Channel length modulation | 0.02 |
| Channel width (W) | 10 µm |
| Channel length (L) | 1 µm |

## Simulation Method
The gate-to-source voltage is swept from 0 V to 5 V while maintaining a constant drain supply of 5 V.

## Expected Results
- Drain current is approximately zero below threshold.
- Drain current increases as VGS rises above threshold.
- Channel-length modulation affects the saturation-region current.

## Repository Contents
- `mosfet.cir` – NMOS simulation netlist.
- `README.md` – Project documentation.

## Learning Outcomes
- Introduction to NMOS device modelling.
- Understanding DC voltage sweeps.
- Observing MOSFET transfer characteristics.
- Using ngspice for transistor-level simulation.

## Author
Ajay Nikil

## Simulation Graph

![NMOS Transfer Characteristics](nmos-transfer-characteristics.png)
