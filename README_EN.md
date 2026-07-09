# Chem Substep ODE

Comparison of integration paths for the chemistry substep under operator splitting (constant-volume zero-dimensional stiff ordinary differential equations): the same paths are retested with different mechanisms.

This repository publishes **test description and results only** (documentation + figures). Source code is not included.

## Motivation

In computational fluid dynamics with coupled chemical reactions, if the chemical source term is treated by **operator splitting**, then each grid cell and each chemistry substep is mathematically equivalent to a **zero-dimensional homogeneous reactor**: a stiff chemical-kinetics ordinary differential equation system is integrated at fixed density (or pressure). This substep often dominates the total cost; its accuracy and efficiency largely determine whether a full-field solution is practical.

Under a fixed physical model (constant-volume zero-dimensional) and fixed tolerances, this study compares different chemistry right-hand-side generators and ordinary differential equation integration paths (Cantera / KinetiX+CVODE / Pyrometheus+CVODE, and different Jacobian strategies) in terms of **solution consistency and central processing unit performance**, as a reference for accelerating the chemistry substep in reacting-flow computational fluid dynamics. This is a personal numerical experiment for reference only, with no warranty.

## What is compared?

### Physical problem (all paths solve the same ordinary differential equation system)

- **Reactor**: ideal gas, **constant volume** (fixed density), zero-dimensional homogeneous reactor  
- **Governing equations**: species conservation + energy equation (consistent with Cantera `IdealGasReactor` in constant-volume mode)  
- **Numerical tolerances**: relative tolerance = 1×10⁻⁶, absolute tolerance = 1×10⁻¹²

### Comparison axes

Under **the same initial conditions, the same mechanism, and the same tolerances**, different implementations of “chemistry right-hand side + time integrator + Jacobian strategy” are compared.

| Item | Varied? | Notes |
|------|---------|-------|
| Physical model | Fixed | Constant-volume zero-dimensional, same as Cantera `IdealGasReactor` |
| Chemistry right-hand side | **Varied** | Built-in Cantera / KinetiX-generated / Pyrometheus-generated |
| Ordinary differential equation solver | Partly varied | Cantera `ReactorNet` or SUNDIALS CVODE |
| Jacobian | **Varied** | CVODE internal finite difference, or Cantera analytical Jacobian |
| Mechanism | Case swap | Hydrogen–oxygen (10 species) and Luche (89 species) |

## Mechanisms used as cases

| Case | Mechanism | Dimension |
|------|-----------|-----------|
| Hydrogen–oxygen | `h2o2.yaml` (GRI-Mech 3.0 H/O subset, phase `ohmech`) | 10 species + temperature |
| Luche | `Lu_89s_680r.yaml` ([CERFACS Luche](https://chemistry.cerfacs.fr/en/chemical-database/mechanisms-list/luches-mechanism/), 680 reactions) | 89 species + temperature |

## Test paths

### 1. Single-point cases (3 paths)

| ID | Path | Chemistry right-hand side | Integrator | Jacobian |
|----|------|---------------------------|------------|----------|
| (1) | Cantera baseline | Built-in Cantera | `ReactorNet` | Cantera internal |
| (2) | KinetiX + CVODE | KinetiX-generated | CVODE | CVODE internal finite difference |
| (3) | Pyrometheus + CVODE | Pyrometheus-generated | CVODE | CVODE internal finite difference |

Defaults: equivalence ratio = 0.7, temperature = 1300 K, pressure = 1 atmosphere, integration end time = 2 milliseconds, 10 repeats for mean wall time.

### 2. Multi-case parallel (5 paths)

| ID | Path | Chemistry right-hand side | Integrator | Jacobian |
|----|------|---------------------------|------------|----------|
| (1) | Cantera reuse | Built-in Cantera | `ReactorNet` (thread-local reuse) | Cantera internal |
| (2) | KinetiX + internal finite difference | KinetiX-generated | CVODE | CVODE internal finite difference |
| (2b) | KinetiX + Cantera analytical Jacobian | KinetiX-generated | CVODE | Cantera analytical Jacobian |
| (3) | Pyrometheus + internal finite difference | Pyrometheus-generated | CVODE | CVODE internal finite difference |
| (3b) | Pyrometheus + Cantera analytical Jacobian | Pyrometheus-generated | CVODE | Cantera analytical Jacobian |

Defaults: equivalence ratio = 0.7, pressure = 1 atmosphere, temperature = 800–1800 K, integration end time = 2 milliseconds, 3 repeats per path for mean integration time.  
Error metric: **absolute temperature difference** of each path’s final temperature relative to Cantera.

## Results

Measured on this machine (WSL2, OpenMP 16 threads).  
**Baseline**: Cantera `IdealGasReactor` + `ReactorNet` (default advance to the integration end time).  
**Reuse**: parallel paths use thread-local solver reuse.  
**Integration end time**: 2 milliseconds.  
**Conditions**: equivalence ratio = 0.7, pressure = 1 atmosphere; parallel sweep temperature = 800–1800 K.

### Cross-mechanism overview (integration end time = 2 milliseconds)

| | H₂/O₂ 1000 cases | H₂/O₂ 10000 cases | Luche 1000 cases | Luche 10000 cases |
|--|----------:|-----------:|----------:|-----------:|
| Cantera time (milliseconds) | 387 | 7012 | 6769 | 70417 |
| Fastest path time (milliseconds) | 77 (KinetiX internal finite difference, 5.0×) | 1518 (KinetiX internal finite difference, 4.6×) | 4554 (KinetiX + Cantera analytical Jacobian, 1.49×) | 43942 (KinetiX internal finite difference, 1.60×) |
| Mean absolute temperature difference | ~10⁻⁴ K | ~3×10⁻³ K | ~10⁻⁴ K | ~10⁻⁴ K |
| Max absolute temperature difference | 0.02 K | 27 K (2 mid-ignition cases) | 0.11 K | 0.71 K |

### Single point (temperature = 1300 K, 10-run mean)

| Path | H₂/O₂ time (milliseconds) | Luche time (milliseconds) |
|------|---------:|---------:|
| (1) Cantera | 5.57 | 159.3 |
| (2) KinetiX + CVODE | **0.70** (8.0×) | **50.5** (3.2×) |
| (3) Pyrometheus + CVODE | 1.52 (3.7×) | 110.9 (1.4×) |

### Conclusions (performance and Jacobian)

Under these settings, **KinetiX + SUNDIALS CVODE** is the more suitable path for custom-code acceleration of the chemistry substep: it shows stable speedup over Cantera `ReactorNet`, and final temperatures agree with Cantera (mean absolute temperature difference on the order of 10⁻⁴ K).

An **extra analytical Jacobian** is not strongly needed: CVODE’s internal finite-difference Jacobian is already near or at the fastest option at most scales; attaching Cantera’s analytical Jacobian (path 2b) is only slightly faster on Luche 1000 cases (1.49× vs 1.31×) and slightly slower than internal finite difference on 10000 cases. For custom code, prioritize a reusable KinetiX right-hand side + CVODE; do not invest in an analytical Jacobian first.

---

## Zero-dimensional ignition curves: path (1) vs path (2) (chemical accuracy)

Constant-volume zero-dimensional ignition temperature versus time: **(1) Cantera ReactorNet** and **(2) KinetiX right-hand side + CVODE (internal finite-difference Jacobian)**.  
2 fuels × 2 equivalence ratios × 2 solvers = **8 curves** (two overlaid curves per panel below).

![ignition](results/ignition_path1_vs_path2.png)

| Fuel / mechanism | Equivalence ratio | Initial temperature | Pressure | Integration end time | Mean absolute temperature difference | Max absolute temperature difference | Final temperature difference |
|------------------|------------------:|--------------------:|---------:|---------------------:|-------------------------------------:|------------------------------------:|-----------------------------:|
| Hydrogen / `h2o2.yaml` | 0.5 | 1000 K | 1 atmosphere | 5 milliseconds | 3.8×10⁻² K | 8.6 K† | ~0 |
| Hydrogen / `h2o2.yaml` | 1.0 | 1000 K | 1 atmosphere | 5 milliseconds | 2.1×10⁻³ K | 0.23 K | ~10⁻³ K |
| 3-component kerosene‡ / Luche | 0.5 | 1200 K | 1 atmosphere | 20 milliseconds | 2.5×10⁻³ K | 0.70 K | ~0 |
| 3-component kerosene‡ / Luche | 1.0 | 1200 K | 1 atmosphere | 20 milliseconds | 2.8×10⁻³ K | 0.79 K | ~0 |

† The maximum absolute temperature difference occurs at a sample on the steep ignition rise; ignition timing and final temperature agree.  
‡ *n*-decane / *n*-propylbenzene / cyclononane = 0.74 / 0.15 / 0.11 (mole).

The curves nearly coincide; ignition timing matches.

---

## Hydrogen–oxygen (`h2o2.yaml`, 10 species)

Fuel: hydrogen + air, equivalence ratio = 0.7

### Single point (temperature = 1300 K, 10-run mean)

| Path | Absolute temperature difference vs Cantera (K) | Mean time (milliseconds) | Relative to Cantera |
|------|-----------------------------------------------:|-------------------------:|--------------------:|
| (1) Cantera ReactorNet | — | 5.57 | 1.0× |
| (2) KinetiX + CVODE | 1.86×10⁻⁴ | **0.70** | **8.0×** |
| (3) Pyrometheus + CVODE | 1.62×10⁻⁴ | 1.52 | 3.7× |

CVODE: right-hand-side evaluations ≈ 869 (KinetiX) / 782 (Pyrometheus), steps ≈ 558 / 516.

### Parallel 1000 cases (3-run mean)

| Path | Max absolute temperature difference (K) | Mean absolute temperature difference (K) | Integration time (milliseconds) | Cases per second | Relative to Cantera | Failures |
|------|----------------------------------------:|-----------------------------------------:|--------------------------------:|-----------------:|--------------------:|---------:|
| (1) Cantera reuse | — | — | 386.7 | 2586 | 1.0× | 0 |
| (2) KinetiX + internal finite difference | 0.020 | 1.07×10⁻⁴ | **77.1** | **12978** | **5.0×** | 0 |
| (2b) KinetiX + Cantera analytical Jacobian | 0.013 | 1.02×10⁻⁴ | 83.9 | 11917 | 4.6× | 0 |
| (3) Pyrometheus + internal finite difference | 0.015 | 1.08×10⁻⁴ | 209.2 | 4781 | 1.8× | 0 |
| (3b) Pyrometheus + Cantera analytical Jacobian | 0.019 | 1.06×10⁻⁴ | 183.2 | 5460 | 2.1× | 0 |

- Cases with absolute temperature difference > 1 K: **0**; max absolute temperature difference ≈ 0.02 K.  
- **KinetiX + internal finite difference** is fastest, about **5×** Cantera reuse.

### Parallel 10000 cases (3-run mean)

| Path | Max absolute temperature difference (K) | Mean absolute temperature difference (K) | Integration time (milliseconds) | Cases per second | Relative to Cantera | Failures |
|------|----------------------------------------:|-----------------------------------------:|--------------------------------:|-----------------:|--------------------:|---------:|
| (1) Cantera reuse | — | — | 7012 | 1426 | 1.0× | 0 |
| (2) KinetiX + internal finite difference | 27.44 | 0.0032 | **1518** | **6587** | **4.6×** | 0 |
| (2b) KinetiX + Cantera analytical Jacobian | 26.31 | 0.0029 | 1562 | 6401 | 4.5× | 0 |
| (3) Pyrometheus + internal finite difference | 28.50 | 0.0032 | 3474 | 2879 | 2.0× | 0 |
| (3b) Pyrometheus + Cantera analytical Jacobian | 26.96 | 0.0029 | 3465 | 2886 | 2.0× | 0 |

- Absolute temperature difference > 1 K: **2** cases (indices 1614, 1615, initial temperature ≈ 961.4–961.5 K), truncated on the steep ignition rise; mean absolute temperature difference remains about **3×10⁻³ K**.

### Hydrogen–oxygen: 1000 vs 10000 cases

| Path | 1000-case time (milliseconds) | 10000-case time (milliseconds) | 1000 speedup | 10000 speedup |
|------|------------------------------:|-------------------------------:|-------------:|--------------:|
| (1) Cantera reuse | 386.7 | 7012 | 1.0× | 1.0× |
| (2) KinetiX + internal finite difference | **77.1** | **1518** | **5.0×** | **4.6×** |
| (2b) KinetiX + Cantera analytical Jacobian | 83.9 | 1562 | 4.6× | 4.5× |
| (3) Pyrometheus + internal finite difference | 209.2 | 3474 | 1.8× | 2.0× |
| (3b) Pyrometheus + Cantera analytical Jacobian | 183.2 | 3465 | 2.1× | 2.0× |

Conclusion: from 1000 to 10000 cases, KinetiX speedup over Cantera stays about **4.5–5×**.

---

## Luche (`Lu_89s_680r.yaml`, 89 species)

### Single point (temperature = 1300 K, 10-run mean)

| Path | Absolute temperature difference vs Cantera (K) | Mean time (milliseconds) | Relative to Cantera |
|------|-----------------------------------------------:|-------------------------:|--------------------:|
| (1) Cantera ReactorNet | — | 159.3 | 1.0× |
| (2) KinetiX + CVODE | 4.26×10⁻⁵ | **50.5** | **3.2×** |
| (3) Pyrometheus + CVODE | 3.85×10⁻⁴ | 110.9 | 1.4× |

CVODE: right-hand-side evaluations ≈ 2620 (KinetiX) / 2427 (Pyrometheus), steps ≈ 1620 / 1463.

### Parallel 1000 cases (3-run mean)

| Path | Max absolute temperature difference (K) | Mean absolute temperature difference (K) | Integration time (milliseconds) | Cases per second | Relative to Cantera | Failures |
|------|----------------------------------------:|-----------------------------------------:|--------------------------------:|-----------------:|--------------------:|---------:|
| (1) Cantera reuse | — | — | 6769 | 148 | 1.0× | 0 |
| (2) KinetiX + internal finite difference | 0.114 | 2.83×10⁻⁴ | 5186 | 193 | 1.31× | 0 |
| (2b) KinetiX + Cantera analytical Jacobian | 0.040 | 2.32×10⁻⁴ | **4554** | **220** | **1.49×** | 0 |
| (3) Pyrometheus + internal finite difference | 0.066 | 2.34×10⁻⁴ | 10404 | 96 | 0.65× | 0 |
| (3b) Pyrometheus + Cantera analytical Jacobian | 0.014 | 4.71×10⁻⁴ | 12440 | 80 | 0.54× | 0 |

- Failures = 0; mean absolute temperature difference ~10⁻⁴ K; max absolute temperature difference ≤ 0.11 K.  
- **KinetiX + Cantera analytical Jacobian** is fastest, about **1.5×** Cantera reuse.

### Parallel 10000 cases (3-run mean)

| Path | Max absolute temperature difference (K) | Mean absolute temperature difference (K) | Integration time (milliseconds) | Cases per second | Relative to Cantera | Failures |
|------|----------------------------------------:|-----------------------------------------:|--------------------------------:|-----------------:|--------------------:|---------:|
| (1) Cantera reuse | — | — | 70417 | 142 | 1.0× | 0 |
| (2) KinetiX + internal finite difference | 0.714 | 3.20×10⁻⁴ | **43942** | **228** | **1.60×** | 0 |
| (2b) KinetiX + Cantera analytical Jacobian | 0.224 | 2.25×10⁻⁴ | 45189 | 221 | 1.56× | 0 |
| (3) Pyrometheus + internal finite difference | 0.270 | 2.42×10⁻⁴ | 101990 | 98 | 0.69× | 0 |
| (3b) Pyrometheus + Cantera analytical Jacobian | 0.185 | 5.58×10⁻⁴ | 124053 | 81 | 0.57× | 0 |

- Failures = 0; mean absolute temperature difference ~10⁻⁴ K; max absolute temperature difference ≤ 0.71 K.  
- **KinetiX + internal finite difference** is fastest, about **1.6×** Cantera reuse.

### Luche: 1000 vs 10000 cases

| Path | 1000-case time (milliseconds) | 10000-case time (milliseconds) | 1000 speedup | 10000 speedup |
|------|------------------------------:|-------------------------------:|-------------:|--------------:|
| (1) Cantera reuse | 6769 | 70417 | 1.0× | 1.0× |
| (2) KinetiX + internal finite difference | 5186 | **43942** | 1.31× | **1.60×** |
| (2b) KinetiX + Cantera analytical Jacobian | **4554** | 45189 | **1.49×** | 1.56× |
| (3) Pyrometheus + internal finite difference | 10404 | 101990 | 0.65× | 0.69× |
| (3b) Pyrometheus + Cantera analytical Jacobian | 12440 | 124053 | 0.54× | 0.57× |

Conclusion: from 1000 to 10000 cases, KinetiX speedup is about **1.3–1.6×**; throughput is roughly stable; mean absolute temperature difference stays ~10⁻⁴ K.

---

## Open-source projects and data used

| Project | Role | Link |
|---------|------|------|
| Cantera | Reference solution, ReactorNet, analytical Jacobian; `h2o2.yaml` | https://cantera.org/ · https://github.com/Cantera/cantera |
| Luche's mechanism | Luche case mechanism data | https://chemistry.cerfacs.fr/en/chemical-database/mechanisms-list/luches-mechanism/ |
| SUNDIALS / CVODE | Ordinary differential equation time integration | https://github.com/LLNL/sundials |
| KinetiX | Generate C++ chemistry right-hand side from YAML | https://github.com/Cantera/KinetiX |
| Pyrometheus | Generate C++ chemistry right-hand side from YAML | https://github.com/pyrometheus/pyrometheus |

- Hydrogen–oxygen case mechanism: Cantera’s bundled GRI-Mech 3.0 H/O subset example (`h2o2.yaml`).  
- Luche case mechanism: YAML conversion of the [CERFACS Luche mechanism](https://chemistry.cerfacs.fr/en/chemical-database/mechanisms-list/luches-mechanism/) (`Lu_89s_680r.yaml`), used only for this study.

## Notes

- The Cantera reuse path uses `syncState()` + `reinitialize()`; the final temperature is read from `reactor->temperature()`.  
- Paths (2b)/(3b) use Cantera’s analytical Jacobian, with finite-difference fallback on trace-species rows.
