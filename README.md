# pwm-power-control-sim
C-based simulation of PWM power control with ADC feedback
# PWM Power Control Simulator

This project simulates embedded firmware used in power electronics systems.
It models PWM-based power control, ADC voltage measurement, and closed-loop
feedback using the C programming language.

## Features
- PWM duty cycle modulation
- ADC voltage scaling (12-bit)
- Closed-loop proportional control
- Terminal-based telemetry output

## Why This Project
Power electronics systems rely on firmware for control and monitoring.
This project demonstrates foundational control logic without requiring
physical hardware.

## How to Run
gcc main.c -o power_sim
./power_sim
