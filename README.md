# 3D Satellite Orbit Simulator

This is a Python-based 3D satellite orbit simulator implementing Keplerian orbital elements, PQW-to-ECI transformations, numerical two-body propagation, orbital visualization, animation, and numerical validation.

## Project Objective
The primary objective of this project is to strengthen the practical understanding of orbital mechanics, coordinate transformations, numerical integration, and computational satellite trajectory visualization.

It also establishes a foundation for future development of more advanced space mission analysis and trajectory optimization tools.

## Project Overview

**3D Satellite Orbit Simulator** is a Python-based orbital mechanics simulation project developed to model, numerically propagate, and visualize satellite motion around Earth in three-dimensional space.<br> <br>
The simulator implements the classical Newtonian two-body problem, where the satellite's motion is governed by Earth's gravitational attraction. It uses Keplerian orbital elements to define the initial orbital configuration and transforms them from the Perifocal (PQW) coordinate frame into the Earth-Centred Inertial (ECI) reference frame.<br><br>
The satellite trajectory is numerically propagated using SciPy's high-accuracy solve_ivp integrator with the DOP853 method. The resulting orbital motion is visualized through static 3D plots and animated satellite trajectories, with automatic GIF export. <br><br>
In addition to visualization, the project incorporates numerical validation techniques to evaluate the accuracy and consistency of the orbital propagation by monitoring the conservation of specific orbital energy, specific angular momentum, and orbital eccentricity throughout the simulation. <br><br>
The simulator supports both circular and elliptical orbital configurations, including highly elliptical orbits such as Molniya-type orbits.
## Key Feature
- **Keplerian Orbital Elements:** Define orbital eccentricity, periapsis altitude, inclination, RAAN, argument of periapsis, and initial true anomaly.
- **Orbital Mechanics Calculations:** Compute semi-major axis, semi-minor axis, semi-latus rectum, apoapsis and periapsis distances, orbital velocities, specific orbital energy, and orbital period.
- **Coordinate Transformation:** Convert orbital position and velocity vectors from the PQW frame to the ECI frame.
- **Numerical Orbit Propagation:** Solve the nonlinear two-body equations of motion using SciPy's DOP853 integration method.
- **3D Orbit Visualization:** Visualize Earth and the satellite's complete orbital trajectory in an Earth-centred inertial coordinate system.
- **Satellite Animation:** Animate satellite motion along its orbital trajectory with a dynamically updated trajectory trail and simulation time.
- **Automatic GIF Export:** Generate and save the satellite orbit animation automatically.
- **Numerical Validation:** Monitor relative specific energy error, relative angular momentum error, and absolute eccentricity variation to assess numerical accuracy.

## Technologies & Libraries
- **Python & GPT** - Core programming, Core Logic Development, Algorithmic Guidance, Code Optimization, Debugging, Advance Simulation Script.
- **NumPy** – Numerical computations and vector operations.
- **SciPy** – Numerical integration of orbital equations of motion.
- **Matplotlib** – 3D visualization and satellite animation.
- **Pillow** – GIF generation and export.

# Samples
## 1. 2D Orbit Animation
Dynamic representation of the satellite's motion in the orbital plane
<img width="900" height="700" alt="elliptical_orbit" src="https://github.com/user-attachments/assets/937267fd-6ad4-4ec4-8bf4-4687a2bb3251" />
## 2. 3D Satellite Orbit Around Earth
3D visualization of an elliptical orbit(e=0.737, Inclination= 63.4, Argument= 270, Periapsis Height= 600km)
<img width="1536" height="760" alt="Figure_3" src="https://github.com/user-attachments/assets/925cc497-e3a0-4076-b67b-c7354b9990bb" />
## 3. 3D Satellite Orbit Animation Around Earth
3D visualization of an elliptical orbit
<img width="1000" height="800" alt="satellite_orbit_2" src="https://github.com/user-attachments/assets/813f6606-a915-41d1-a093-76e6c2609ee3" />

**Author**: Md Mahfujur Rahman



