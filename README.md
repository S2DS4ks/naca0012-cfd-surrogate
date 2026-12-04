# NACA 0012 CFD and Surrogate Modeling

[简体中文](README_CN.md)

**Technical stack** · Python, ANSYS Fluent, Gaussian processes, neural-network surrogates

## Project Overview

Hicks–Henne geometry perturbations, Latin hypercube sampling and exploratory aerodynamic optimization.

## System Architecture

```mermaid
flowchart LR
    A["Hicks–Henne / LHS geometry"]
    B["CFD coefficients"]
    C["GP and BP surrogates"]
    D["Pareto search and validation record"]
    A --> B --> C --> D
```


## Mathematical Modeling

$$
y(x)=y_0(x)+\sum_i a_i b_i(x),\qquad \min(-C_l,C_d)
$$

## Algorithms and Implementation

Geometry samples feed Fluent runs and coefficient processing. GP and BP surrogate artifacts are tied to dataset versions and feed a Pareto exploration of lift and drag.

## Experimental or Simulation Results

The audited real_surrogate_v3 report flags OASPL_available=false, CV_thresholds_passed=false and release=false. It supports exploratory CFD and surrogate results only.



## Repository Structure

This public edition includes bilingual technical notes and a system diagram. The setup section describes the historical engineering environment and entry points.

## Installation and Usage

Python dependencies are listed in the archived requirements manifests. CFD requires the matching Fluent setup and licensed runtime. No solver or training was rerun.

## References and Attribution

original geometry scripts, CFD production tree and real_surrogate_v3 optimization summary.

Unpublished thesis material, CFD data, scripts and figures need research clearance. Vendor runtime and software licensing files are excluded.

Redistribution of source artifacts is subject to their respective owners' permission.
