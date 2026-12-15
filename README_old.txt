# Radial Darcy Flow Skin Analyzer

### A Python-Based Reservoir Engineering Project

## About the Project

The Radial Darcy Flow Skin Analyzer is a Python-based mini-project developed to study steady-state radial fluid flow in petroleum reservoirs.

The project investigates how formation damage and well stimulation affect reservoir pressure distribution, oil production rate, productivity index, and flow efficiency.

It uses Darcy's law for steady-state radial flow to simulate reservoir performance under different operating conditions.

## Key Features

**1. Radial Pressure Distribution**
- Simulates pressure variation across the reservoir.
- Compares different skin factor scenarios.
- Uses logarithmic radial discretization.

**2. Near-Wellbore Pressure Drop Analysis**
- Separates pressure drop into near-wellbore and far-field regions.
- Visualizes pressure drop using pie and bar charts.

**3. Skin Sensitivity Analysis**
- Studies skin factors ranging from -4 to +20.
- Plots Flow Efficiency (FE) against skin factor.
- Plots oil production rate against skin factor.

**4. Permeability and Viscosity Sensitivity**
- Compares different permeability values.
- Investigates the influence of oil viscosity.
- Generates Inflow Performance Relationship (IPR) curves.

**5. Reservoir Performance Calculations**
- Oil production rate (STB/day).
- Productivity Index (PI).
- Flow Efficiency (FE).
- Additional pressure drop due to skin.

## Engineering Concepts Used

- Darcy's Law
- Steady-State Radial Flow
- Skin Factor
- Formation Damage
- Well Stimulation
- Productivity Index
- Flow Efficiency
- Inflow Performance Relationship (IPR)

## Technologies Used

- Python
- NumPy
- Matplotlib
- Jupyter Notebook

## Installation

Install the required libraries:

```bash
pip install numpy matplotlib jupyter
```

## How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook.
3. Install the required Python libraries.
4. Open `Radial_Darcy_Skin_Analyzer.ipynb`.
5. Run the notebook cells sequentially.
6. Enter the reservoir and fluid parameters when prompted.
7. Analyze the numerical results and generated graphs.

## Project Scope

This project is an educational simulation based on steady-state, single-phase radial Darcy flow assumptions. It is intended for understanding reservoir flow behavior and the influence of skin on well productivity.

## Author

Petroleum Engineering Student

## Future Improvements

- Interactive reservoir performance dashboard.
- Automated skin factor estimation.
- Additional reservoir flow models.
- Interactive sensitivity analysis.
