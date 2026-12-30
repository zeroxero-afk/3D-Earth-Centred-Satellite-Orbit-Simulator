# 3D Satellite Orbit Simulator

This is a Python-based 3D satellite orbit simulator implementing Keplerian orbital elements, PQW-to-ECI transformations, numerical two-body propagation, orbital visualization, animation, and numerical validation.

## Project Overview

**3D Satellite Orbit Simulator** is a Python-based orbital mechanics simulation project developed to model, numerically propagate, and visualize satellite motion around Earth in three-dimensional space.<br> <br>
The simulator implements the classical Newtonian two-body problem, where the satellite's motion is governed by Earth's gravitational attraction. It uses Keplerian orbital elements to define the initial orbital configuration and transforms them from the Perifocal (PQW) coordinate frame into the Earth-Centred Inertial (ECI) reference frame.<br><br>
The satellite trajectory is numerically propagated using SciPy's high-accuracy solve_ivp integrator with the DOP853 method. The resulting orbital motion is visualized through static 3D plots and animated satellite trajectories, with automatic GIF export. <br><br>
In addition to visualization, the project incorporates numerical validation techniques to evaluate the accuracy and consistency of the orbital propagation by monitoring the conservation of specific orbital energy, specific angular momentum, and orbital eccentricity throughout the simulation. <br><br>
The simulator supports both circular and elliptical orbital configurations, including highly elliptical orbits such as Molniya-type orbits.
## Key Feature
