---
layout: project
title: Thermo HW11
description: Portfolio Project
featured: true   # change to true to always show this project on your home page
image: /assets/images/ac.jpg
---
# Thermodynamics Portfolio Project

**R-134a to R-1234yf**

## 1 Part A (R-1234yf Operating Pressures)

### 1.1 Evaporator Pressure

Using the tables:

$$P_{\text{sat},\,4^\circ\text{C}} = 0.36092\ \text{MPa}$$

$$P_{\text{sat},\,6^\circ\text{C}} = 0.38523\ \text{MPa}$$

Linear interpolation to $$5^\circ$$C gives

$$P_1 = P_4 = 0.36092 + \frac{5-4}{6-4}\,(0.38523 - 0.36092) = 0.373075\ \text{MPa} = 3.73075\ \text{bar}$$

### 1.2 Condenser Pressure

At $$50^\circ$$C the saturation pressure is

$$P_2 = P_3 = 1.3023\ \text{MPa} = 13.023\ \text{bar}$$

### 1.3 Compressor Pressure Ratio

The compressor pressure ratio is

$$r_p = \frac{P_2}{P_1} = \frac{13.023}{3.73075} = 3.491$$

The R-134a baseline pressure ratio is 3.64. Therefore,

$$\frac{3.491 - 3.64}{3.64}\,(100) = -4.10\%$$

The pressure ratio is approximately 4.10% lower.

## 2 Part B (R-1234yf Thermodynamic States)

### 2.1 State 1: Saturated Vapor at the Evaporator Exit

At $$T_1 = 5^\circ$$C, the saturated-vapor properties are obtained by interpolation:

$$h_1 = 366.52\ \text{kJ/kg}, \qquad s_1 = 1.5987\ \text{kJ/(kg·K)}$$

$$v_1 = 0.048235\ \text{m}^3/\text{kg}$$

Therefore,

$$\begin{aligned}
P_1 &= 3.73075\ \text{bar} \\
T_1 &= 5^\circ\text{C} \\
h_1 &= 366.52\ \text{kJ/kg} \\
s_1 &= 1.5987\ \text{kJ/(kg·K)} \\
v_1 &= 0.048235\ \text{m}^3/\text{kg}
\end{aligned}$$

### 2.2 State 3: Saturated Liquid at the Condenser Exit

At $$T_3 = 50^\circ$$C, the saturated-liquid enthalpy is

$$h_3 = 269.85\ \text{kJ/kg}$$

The condenser exit is saturated liquid, so the state is

$$P_3 = 13.023\ \text{bar} \qquad T_3 = 50^\circ\text{C} \qquad h_3 = 269.85\ \text{kJ/kg}$$

### 2.3 State 4: Expansion Valve Exit

The expansion valve is isenthalpic:

$$h_4 = h_3 = 269.85\ \text{kJ/kg}$$

At the evaporator pressure and temperature, the saturated properties are

$$h_f = 206.51\ \text{kJ/kg}$$

$$h_g = 366.52\ \text{kJ/kg}$$

The quality of a saturated mixture is

$$x_4 = \frac{h_4 - h_f}{h_g - h_f} = \frac{269.85 - 206.51}{366.52 - 206.51} = 0.39585$$

The refrigerant at state 4 is a two-phase mixture.

### 2.4 State 2s: Isentropic Compressor Exit

For an isentropic compression process,

$$s_{2s} = s_1 = 1.5987\ \text{kJ/(kg·K)}$$

At the condenser pressure and temperature, the saturated properties are

$$\begin{aligned}
s_f &= 1.2312\ \text{kJ/(kg·K)} \\
s_g &= 1.6092\ \text{kJ/(kg·K)} \\
h_f &= 269.85\ \text{kJ/kg} \\
h_g &= 391.98\ \text{kJ/kg}
\end{aligned}$$

Since

$$s_f < s_{2s} < s_g,$$

state 2s is inside the saturation dome.

The quality is

$$x_{2s} = \frac{s_{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312}$$

Therefore,

$$x_{2s} = 0.97222.$$

The enthalpy is

$$h_{2s} = h_f + x_{2s}(h_g - h_f) = 269.85 + 0.97222\,(391.98 - 269.85) = 388.59\ \text{kJ/kg}$$

### 2.5 State 2: Actual Compressor Exit

The compressor efficiency is

$$\eta_c = \frac{h_{2s} - h_1}{h_2 - h_1}$$

Solving for $$h_2$$,

$$h_2 = h_1 + \frac{h_{2s} - h_1}{\eta_c} = 366.52 + \frac{388.59 - 366.52}{0.75} = 395.94\ \text{kJ/kg}$$

Since the actual discharge enthalpy is greater than the saturated-vapor enthalpy at the condenser pressure, state 2 is slightly superheated.

## 3 Part C (R-1234yf System Performance)

$$q_e = h_1 - h_4 = 366.52 - 269.85 = 96.67\ \text{kJ/kg}$$

$$\dot m = \frac{\dot Q_e}{q_e} = \frac{6.50\ \text{kJ/s}}{96.67\ \text{kJ/kg}} = 0.06724\ \text{kg/s}$$

$$\dot W_c = \dot m(h_2 - h_1) = (0.067239)(395.94 - 366.52) = 1.978\ \text{kW}$$

$$\text{COP}_R = \frac{\dot Q_e}{\dot W_c}$$

$$\text{COP}_R = \frac{6.50}{1.978} = 3.285$$

$$\dot Q_c = \dot Q_e + \dot W_c$$

$$\dot Q_c = 6.50 + 1.978 = 8.478\ \text{kW}$$

$$\dot V_1 = \dot m v_1$$

$$\dot V_1 = (0.067239)(0.048235) = 0.003243\ \text{m}^3/\text{s} = 11.68\ \text{m}^3/\text{h}$$

## 4 Part D (Evaluation of the Refrigerant Conversion)

$$\%\Delta\dot m = \frac{0.06724 - 0.05031}{0.05031}\,(100) = +33.65\%$$

$$\%\Delta\dot V_1 = \frac{11.68 - 10.19}{10.19}\,(100) = +14.58\%$$

$$\frac{V_{d,yf}}{V_{d,134a}} = \frac{\dot V_{1,yf}}{\dot V_{1,134a}} = \frac{11.68}{10.19} = 1.1458$$

**Required compressor displacement increase: 14.58%.**

$$\%\Delta\dot W_c = \frac{1.978 - 1.79}{1.79}\,(100) = +10.52\%$$

$$\%\Delta\text{COP}_R = \frac{3.285 - 3.63}{3.63}\,(100) = -9.49\%$$

$$\%\Delta\dot Q_c = \frac{8.478 - 8.29}{8.29}\,(100) = +2.27\%$$

$$\Delta P_1 = 3.73075 - 3.626 = +0.10475\ \text{bar}\ (+2.89\%)$$

$$\Delta P_2 = 13.023 - 13.189 = -0.166\ \text{bar}\ (-1.26\%)$$

The pressure ratio decreases from 3.64 to 3.491, a 4.10% decrease.

| Quantity | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Evaporator pressure (bar) | 3.626 | 3.73075 | +2.89% |
| Condenser pressure (bar) | 13.189 | 13.023 | −1.26% |
| Pressure ratio | 3.64 | 3.491 | −4.10% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.18% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor power (kW) | 1.79 | 1.978 | +10.52% |
| Cooling COP | 3.63 | 3.285 | −9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.478 | +2.27% |
| Inlet volume flow (m³/h) | 10.19 | 11.68 | +14.58% |

*Table 1: Comparison of R-134a and R-1234yf system performance*

## 5 Discussion

R-1234yf has a lower refrigeration effect, so it requires 33.65% more mass flow to maintain the same cooling capacity. Its inlet volumetric flow is 14.58% higher, requiring 14.58% greater compressor displacement at the same speed and volumetric efficiency. Compressor power increases 10.52%, COP decreases 9.49%, and condenser heat rejection increases 2.27%. The evaporator pressure increases 2.89%, while condenser pressure decreases 1.26%. Therefore, the compressor displacement and expansion valve must be sized or calibrated for the new refrigerant flow and properties; the condenser must also accommodate the slightly higher heat-rejection load.

## 6 Final Results Summary

| Quantity | R-1234yf Result |
|---|---:|
| Evaporator pressure | 3.73075 bar |
| Condenser pressure | 13.023 bar |
| Compressor pressure ratio | 3.491 |
| State 1 enthalpy | 366.52 kJ/kg |
| State 2s enthalpy | 388.59 kJ/kg |
| State 2 enthalpy | 395.94 kJ/kg |
| State 3 enthalpy | 269.85 kJ/kg |
| State 4 enthalpy | 269.85 kJ/kg |
| State 4 quality | 0.39585 |
| Refrigeration effect | 96.67 kJ/kg |
| Mass flow rate | 0.06724 kg/s |
| Compressor power | 1.978 kW |
| Cooling COP | 3.285 |
| Condenser heat rejection | 8.478 kW |
| Compressor inlet volume flow | 11.68 m³/h |

*Table 2: Summary of R-1234yf results.*