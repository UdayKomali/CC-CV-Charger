# CC-CV charger
## LTspice

This project presents the design and simulation of a Constant Current–Constant Voltage (CC–CV) battery charger for a 3-series lithium-ion (3S) battery pack using adjustable linear regulators. The circuit was designed and verified in LTspice to demonstrate controlled charging behavior widely used in modern battery management systems.

The charger ensures safe charging by limiting current during the initial phase and regulating voltage as the battery approaches full charge.

## Working Principle

The charger operates in two automatic stages:

## 1️. Constant Current (CC) Mode

When the battery is deeply discharged, the current-control stage dominates.

Charging current is fixed using a sensing resistor.

Battery voltage increases gradually.

Prevents excessive inrush current and overheating.

### Charging current is defined as:

#### Icharge = (1.25/Rsense)

	
## 2️. Constant Voltage (CV) Mode

Once the battery voltage reaches the preset limit (12.6 V for a 3S Li-ion pack), voltage regulation takes control.

Output voltage remains constant.

Charging current naturally decreases.

Ensures safe full charging without over-voltage stress.

### Voltage is set using a resistor divider:​
#### Vout = 1.25(1+(R2/R1))

## Automatic CC–CV Transition

No switching logic is required. The transition occurs automatically:

Low battery voltage → Current limiting active (CC mode)

Target voltage reached → Voltage regulation active (CV mode)

The battery condition determines the operating region.

## Simulation Results

LTspice simulation verifies:

Constant current during initial charging

Gradual rise of battery voltage

Stable constant voltage at 12.6 V

Exponential decay of charging current in CV phase

This behaviour matches the standard lithium-ion charging profile.

## Key Features

Adjustable charging current

Accurate voltage regulation

Automatic mode transition

Over-current and over-voltage protection

Stable operation with output filtering

## Tools & Components

LTspice XVII

LM317 adjustable regulators

Current sensing resistor

Feedback resistor network

Output filtering capacitors

Battery equivalent model (for simulation)

## Applications

Lithium-ion battery charging systems

Portable electronics

Robotics and embedded systems

Renewable energy storage interfaces

## Author

UDAY KOMALI CHAKRAPU
Electrical & Electronics Engineering
