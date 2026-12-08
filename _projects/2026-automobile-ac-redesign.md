---
layout: project
title: Automobile Air-Conditioning System Redesign
description: Class project with thermodynamic analysis and refrigerant conversion of an automotive air-conditioning system from R-134a to R-1234yf.
technologies:
  - Thermodynamics
  - Refrigeration System
  - Engineering Design
featured: true  # change to true to always show this project on your home page
image: /assets/images/ac-system.webp
imagealt: Automotive vapor-compression cycle
---
## Project Overview
The project explores the thermodynamic redesign of an automotive air-conditioning system through the conversion of its working refrigerant from R-134a to R-1234yf. Using principles of thermodynamics and vapor-compression refrigeration, in this project I investigated the relationship between refrigerant selection, energy consumption, cooling efficiency, and mechanical component design in order to determine what changes when the refrigerant is changed, even though the required cooling service remains the same.


## Background System Description

The automotive air-conditioning system operates using a conventional vapor-compression refrigeration cycle consisting of four primary components:

- **Compressor:** Increases the pressure and temperature of the refrigerant through mechanical work input.
- **Condenser:** Rejects heat to the surroundings, converting the refrigerant into a liquid.
- **Expansion Valve:** Reduces the refrigerant pressure through an isenthalpic throttling process.
- **Evaporator:** Absorbs heat from the vehicle cabin, providing the desired cooling effect.

![Vapor-compression refrigeration cycle]({{ site.baseurl }}/assets/images/ref-cycle.png)

*Figure 1. Vapor-compression refrigeration cycle schematic. Source: MAE 2210 project assignment.*

## Necessary Assumptions and Requirements

Both systems are evaluated under identical operating conditions.
The system has assumed steady-state operation, negligible pressure losses, and negligible changes in kinetic and potential energy

| Design Parameter | Specified Value |
|---|---|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator temperature | 5°C |
| Condenser temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Expansion process | Isenthalpic |


## Provided R-134a Baseline Summary

![Provided Summary]({{ site.baseurl }}/assets/images/summ.png)

## Calculations 
![Provided Summary]({{ site.baseurl }}/assets/images/calc1.png)
![Provided Summary]({{ site.baseurl }}/assets/images/calc2.png)

## R-1234yf Summary
![Provided Summary]({{ site.baseurl }}/assets/images/table.png)
## Results & Comparison
![Provided Summary]({{ site.baseurl }}/assets/images/comp.png)

Converting the automotive air-conditioning system from R-134a to R-1234yf while maintaining the same cooling capacity of 6.50 kW results in a 33.7% increase in refrigerant mass flow rate and a 14.6% increase in compressor inlet volumetric flow rate. Consequently, compressor displacement must increase by 14.6%, assuming constant compressor speed and volumetric efficiency. Compressor power increases by 10.5%, cooling COP decreases by 9.5%, and condenser heat rejection increases by 2.3%. Additionally, the evaporator pressure increases by 2.9%, while the condenser pressure decreases by 1.26%, reducing the compressor pressure ratio. These results suggest that a larger-displacement compressor and a resized expansion valve may be necessary to accommodate the increased refrigerant flow and altered operating pressures. The condenser should also be evaluated to ensure sufficient heat-rejection capacity. Ultimately, differences in refrigerant properties require component modifications even when cooling capacity and evaporator temperature remain unchanged.






