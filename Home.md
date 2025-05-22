# feedback_SAM Wiki

## Overview
This repository contains models for studying the evolution of star-forming clouds and the feedback bubbles from massive star feedback that regulate star formation. The codebase implements various physical models for stellar feedback mechanisms and their effects on cloud evolution.

## Core Components

### 1. Bubble Models (`fb_models.py`)
The core of the codebase implements several bubble evolution models:

#### Base Class
- `Bubble`: Abstract base class for all bubble evolution models
  - Provides common functionality for parameter setting and unit checking
  - Defines interface methods for radius, velocity, momentum, and pressure calculations

### Classical Bubble Models

1. **Base Bubble Class**
   - Common Parameters:
     - `rho0`: Background mass density (default: 140*m_p/cm³)

2. **Spitzer Model** (`Spitzer` class)
   - Models photo-ionized gas bubble evolution
   - Includes Hosokawa & Inutsuka (2006) correction
   - Parameters:
     - `rho0`: Background mass density
     - `Q0`: Ionizing photon rate (default: 10⁵⁰ s⁻¹)
     - `ci`: Sound speed in ionized gas (default: 10 km/s)
     - `alphaB`: Case B recombination rate (default: 3.11×10⁻¹³ cm³/s)
     - `muH`: Mean molecular weight (default: 1.4)

3. **Energy-Driven Wind** (`EnergyDrivenWind` class)
   - Implements the Weaver solution for wind bubbles
   - Parameters:
     - `rho0`: Background mass density
     - `Lwind`: Wind luminosity (default: 10³⁸ erg/s)

4. **Momentum-Driven Wind** (`MomentumDrivenWind` class)
   - Models momentum-driven bubble evolution
   - Parameters:
     - `rho0`: Background mass density
     - `pdotw`: Wind momentum input rate (default: 10⁵ M☉ km/s/Myr)

### Co-Evolution Models

1. **MD_CEM** (Momentum-Driven Co-Evolution Model)
   - Models joint evolution of photo-ionized gas and momentum-driven wind bubbles
   - Parameters:
     - `rho0`: Background mass density
     - `Q0`: Ionizing photon rate (default: 10⁵⁰ s⁻¹)
     - `pdotw`: Wind momentum input rate (default: 10⁵ M☉ km/s/Myr)
     - `ci`: Sound speed in ionized gas (default: 10 km/s)
     - `alphaB`: Case B recombination rate (default: 3.11×10⁻¹³ cm³/s)
     - `muH`: Mean molecular weight (default: 1.4)
   - Derived Parameters:
     - `nbar`: Number density of background gas
     - `RSt`: Strömgren radius
     - `teq`: Equilibration time
     - `Req`: Equilibration radius
     - `Rch`: Characteristic radius
     - `tdio`: Dynamical expansion time
     - `tff`: Free-fall time
     - `zeta`: Dimensionless parameter (Req/RSt ratio)

2. **ED_CEM** (Energy-Driven Co-Evolution Model)
   - Models joint evolution of photo-ionized gas and energy-driven wind bubbles
   - Parameters:
     - `rho0`: Background mass density
     - `Q0`: Ionizing photon rate (default: 10⁵⁰ s⁻¹)
     - `Lwind`: Wind luminosity (default: 10³⁸ erg/s)
     - `ci`: Sound speed in ionized gas (default: 10 km/s)
     - `alphaB`: Case B recombination rate (default: 3.11×10⁻¹³ cm³/s)
     - `muH`: Mean molecular weight (default: 1.4)
   - Derived Parameters:
     - Similar to MD_CEM but with energy-driven scaling relations

### 2. Physical Quantities (`quantities.py`)
Contains fundamental physical calculations and unit conversions used throughout the models.

#### Length Scales
- `RSt`: Strömgren Radius calculation
- `Req_MD`: Equilibration radius for momentum-driven solutions
- `Req_ED`: Equilibration radius for energy-driven solutions
- `Rch`: Characteristic radius for force equilibrium
- `Rwshock`: Wind shock radius
- `Rcl`: Cloud radius

#### Time Scales
- `Twshock`: Wind shock time
- `Tcool`: Shell formation/cooling time
- `Trec`: Ionization-recombination time
- `Tff`: Free-fall timescale
- `Teq_MD`: Equilibrium time for momentum-driven solutions
- `Teq_ED`: Equilibrium time for energy-driven solutions
- `TSt_MD`: Strömgren radius reaching time (momentum-driven)
- `TSt_ED`: Strömgren radius reaching time (energy-driven)
- `Tdion`: Dynamical expansion time

## Usage
The codebase includes a Jupyter notebook `walkthrough.ipynb` that demonstrates the usage of various models and calculations. This notebook serves as both documentation and a tutorial for users.

## Dependencies
- NumPy: Numerical computations
- Astropy: Astronomical calculations and unit handling
- SciPy: Scientific computing (integration, optimization)

## License
The project is provided under the included LICENSE file.

## Development Status
This code is under active development. Users should refer to the `walkthrough.ipynb` notebook for the most up-to-date examples and usage patterns.

## Author
[Lachlan Lancaster](https://lachlanlancaster.com/)

## Contributing
As this is an active research codebase, potential contributors should contact the author directly for collaboration opportunities.