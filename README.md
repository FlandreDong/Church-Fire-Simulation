# Church-Fire-Simulation
# Church Fire Simulation and Spatial Modeling

Simulation of the 2016 fire at the Serbian Orthodox Cathedral of St. Sava using Fire Dynamics Simulator (FDS) and PyroSim.

This project analyzes how fire propagates inside large historical buildings with combustible interior structures and high vertical spaces.

---

## Background

On May 1, 2016, a major fire destroyed the interior of the Serbian Orthodox Cathedral of St. Sava in New York City.  
The fire reportedly started from Easter candles and spread rapidly through the wooden interior structure.

Despite the complete destruction of the roof and interior elements, the stone masonry walls remained standing.

This project investigates the fire dynamics behind this phenomenon using computational fire simulation.

---

## Objectives

- Reconstruct the interior geometry of the cathedral
- Simulate fire propagation from floor ignition
- Analyze vertical plume behavior and heat accumulation
- Investigate roof auto-ignition mechanisms
- Reproduce the observed flame ejection through the rose window

---

## Methodology

### Simulation Tool
- PyroSim
- Fire Dynamics Simulator (FDS)

### Building Model

The church geometry was reconstructed with the following dimensions:

- Length: 38 m  
- Width: 22 m  
- Wall Height: 20 m  
- Roof Height: 11 m  

Structural elements included:

- combustible interior materials (wood floor, furniture, roof)
- non-combustible stone walls
- ventilation openings (doors and rose window)

### Fire Source

The ignition point was defined at:

This caused **auto-ignition of the wooden roof structure** even without direct flame contact.

---

### 3. Flame Ejection Through the Rose Window

The simulation reproduced a jet-like flame plume exiting through the rose window.

This occurred when:

- heat accumulation increased internal pressure
- hot gases escaped through the upper opening

The result resembles the **fireball observed during the real incident**.

---

### 4. Structural Survival of Stone Walls

Despite exposure to high temperatures, the stone walls remained structurally intact.

This is due to:

- non-combustible material properties
- high thermal mass of masonry

---

## Mesh Resolution Analysis

Three mesh resolutions were tested:

| Mesh Size | Result |
|-----------|--------|
| 1.0 m | Unrealistic fire spread |
| 0.25 m | High accuracy but excessive computational cost |
| **0.5 m** | Best balance of accuracy and efficiency |

The **0.5 m mesh** was selected for final simulations.

---

## Example Simulation Results

Possible outputs include:

- temperature field slices
- velocity plume visualization
- fire spread timeline
- roof ignition visualization

---

## Technologies

- PyroSim
- Fire Dynamics Simulator (FDS)
- Computational Fluid Dynamics
- Fire Modeling
- Spatial Simulation

---

## Author

Flandre Dong  
New York University – Urban Data Science
