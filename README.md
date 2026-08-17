[Geochemical Reaction Stability Calculator.md](https://github.com/user-attachments/files/31131225/Geochemical.Reaction.Stability.Calculator.md)
# Geochemical Reaction Stability Calculator

Automated Python pipeline for calculating the temperature-dependent Gibbs Free Energy (ΔG) of mineralogical reactions using numerical integration of Maier-Kelly heat capacity coefficients.

---

## The problem

In economic geology and metamorphic petrology, determining the exact temperature at which a mineral assemblage becomes stable (or unstable) requires calculating the Gibbs Free Energy of the reaction (ΔG). While standard tables provide ΔH and ΔS at 298.15 K, extrapolating these values to hydrothermal or metamorphic temperatures (e.g., 300°C - 600°C) requires integrating the heat capacity (Cp) of each phase over the temperature range. Doing this manually or with clunky legacy software is tedious and prone to error.


## The solution 

This script reads a standard thermodynamic database (database.csv) containing Maier-Kelly coefficients (a, b, c) and standard state properties (ΔH, ΔS) for various rock-forming minerals.

The user defines a mineralogical reaction as a Python dictionary (e.g., {"Calcite": -1, "Quartz": -1, "Wollastonite": 1, "CO2": 1}), and the pipeline automatically:

1. Fetches the thermodynamic properties for all reactants and products.
2. Integrates Cp and Cp/T numerically using scipy.integrate.quad to find ΔH(T) and ΔS(T).
3. Calculates ΔG(T) = ΔH(T) - T*ΔS(T) across a defined temperature range.
4. Plots the reaction stability curve and identifies the exact temperature of phase equilibrium (where ΔG = 0).

## Tech Stack

- Python
- Pandas (Database querying and data manipulation)
- NumPy (Mathematical operations)
- SciPy (scipy.integrate.quad for precise numerical integration of Cp)
- Matplotlib (Visualization of phase boundaries)

## Data Source

The thermodynamic database included in this repository contains standard state properties and Maier-Kelly heat capacity coefficients based on published scientific literature, originally compiled during undergraduate coursework.


## Blockquotes

1. Clone the repository.
2. Install dependencies: pip install pandas numpy scipy matplotlib
3. Run the Jupyter Notebook.
4. Modify the reaccion dictionary in the code to define your own geological reaction.
5. Adjust the T_final to set your maximum temperature range.

## Author

**Ernesto Álvarez** — Geology Student | Self-Taught Data Science Practitioner

Applying data science and statistical methods to economic geology and mineral exploration.
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ernesto-alvarez-1400ba190/)
