# Carotid Artery Bifurcation - Computational Fluid Dynamics (CFD) Simulation

## 📌 Project Overview
This repository contains a complete Computational Fluid Dynamics (CFD) study of a patient-specific carotid artery bifurcation. The goal of this project is to model the hemodynamics (blood flow) through the Common Carotid Artery (CCA) as it bifurcates into the Internal Carotid Artery (ICA) and the External Carotid Artery (ECA). 

The 3D geometry was generated as a watertight STL solid, and the simulation was performed using **COMSOL Multiphysics** to analyze velocity profiles and pressure gradients.

## 📐 Geometry Specifications
The geometry (`carotid_fluid_domain.stl`) represents a clean, single-body fluid volume. 
*   **Common Carotid Artery (CCA) Inlet Diameter:** ~6.0 mm
*   **Internal Carotid Artery (ICA) Diameter:** ~5.0 mm
*   **External Carotid Artery (ECA) Diameter:** ~4.0 mm
*   **Bifurcation Angles:** ICA at 20°, ECA at 28° from the CCA axis.
*   **Carotid Bulb:** Peaks at approximately 7.2 mm.

## ⚙️ Simulation Setup (COMSOL Multiphysics)
*   **Physics Interface:** Laminar Flow (spf) - Stationary Study
*   **Fluid Material:** Blood (modeled as a Newtonian fluid)
    *   **Density (ρ):** `1060 kg/m³`
    *   **Dynamic Viscosity (μ):** `0.005 Pa·s`
*   **Boundary Conditions:**
    *   **Inlet (CCA):** Normal inflow velocity of `0.1 m/s`.
    *   **Outlets (ICA & ECA):** Pressure outlet set to `0 Pa`.
    *   **Walls:** Default No-slip condition (velocity = 0 at walls).
*   **Mesh:** Physics-controlled mesh with a "Fine" element size to accurately capture the boundary layer and flow divider.

## 📊 Results & Visualizations

### Geometry & Mesh
<img width="651" height="533" alt="image" src="https://github.com/user-attachments/assets/7d05768e-24f5-4fee-9611-00dc681b83fb" />

*Figure 1: The 3D computational mesh generated from the imported STL geometry.*

### Velocity Profile
<img width="652" height="597" alt="image" src="https://github.com/user-attachments/assets/da56688c-b859-41f5-9917-7ce4e867fc73" />

*Figure 2: Multi-slice plot showing the velocity magnitude of the blood flow. The maximum velocity is ~0.16 m/s in the center of the vessels, dropping to 0 m/s at the walls due to the no-slip condition.*

### Pressure Drop
<img width="638" height="590" alt="image" src="https://github.com/user-attachments/assets/05cebc7c-e39f-4205-92ca-f0e3ac988678" />

*Figure 3: Surface plot showing the pressure gradient. The maximum pressure is ~50 Pa at the inlet (red), smoothly dropping to 0 Pa at the outlets (blue).*

## 📁 Folder Structure
*   `carotid_fluid_domain.stl` - The watertight 3D geometry of the fluid domain.
*   `carotid_simulation.mph` - The main COMSOL Multiphysics simulation file.
*   `README.md` - This documentation file.
  

## 🚀 How to Reproduce
1. Open **COMSOL Multiphysics**.
2. Open the `carotid_simulation.mph` file provided in this repository.
3. Verify that the **Mesh**, **Materials**, and **Physics** nodes have green checkmarks.
4. Right-click on **Study 1** and click **Compute**.
5. Once the solver finishes, navigate to the **Results** tab to view the Velocity and Pressure plots.

---
*Created for Cardiovascular Engineering Research.*
