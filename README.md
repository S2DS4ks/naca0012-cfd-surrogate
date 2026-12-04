# NACA 0012 CFD and Surrogate Modeling

[简体中文](README_CN.md)

Hicks–Henne geometry perturbations, Latin hypercube sampling and exploratory aerodynamic optimization.

**Technical stack** · Python, ANSYS Fluent, Gaussian processes, neural-network surrogates

## System architecture

```mermaid
flowchart LR
    A["Hicks–Henne / LHS geometry"]
    B["CFD coefficients"]
    C["GP and BP surrogates"]
    D["Pareto search and validation record"]
    A --> B --> C --> D
```

## Parameterization, surrogates and validation

Hicks–Henne bumps perturb the baseline geometry. Latin hypercube sampling creates candidate geometries, CFD computes aerodynamic coefficients, and a Gaussian-process or neural-network surrogate supports exploratory Pareto search. Each model result refers to a specific dataset version.

$$
y(x)=y_0(x)+\sum_k a_k b_k(x),\quad \min(-C_l,C_d)
$$

## Existing results and validation boundary

The reviewed optimization summary records missing OASPL, failed cross-validation gates and no release. The artifacts support exploration of lift and drag. Acoustic claims and verified improvement are outside the demonstrated scope.

## How to run

The public edition is a technical study. Executing the original workflow requires the original inputs, software and applicable permissions.

## Evidence and provenance

Source: versioned geometry, Fluent batch and surrogate summaries. Unpublished CFD data, thesis material and code remain local.
