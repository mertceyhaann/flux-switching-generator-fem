# Finite Element Analysis of a Flux-Switching Generator

> **Purpose:** prepared for my application to the TÜBİTAK 2247-C Intern Researcher Scholarship Programme (STAR).

2D transient finite element analysis of a 12/10 permanent magnet flux-switching generator in ANSYS Maxwell, at no load and at rated current.

I prepared this study in December 2025. The application was for the research project "Design and Multi-Objective Optimization of a Radial Axial Flux Switching Generator Free from Rare-Earth Elements for Variable-Speed Wind Turbines in Microgrids". This repository contains only the analysis I did for the application. The main design parameters were given in the application task. The modelling, analysis and report are my own work.

![Flux density at no load](results/no-load/flux-density.jpg)

## Machine parameters

| Parameter | Value |
|---|---|
| Stator slots / rotor poles | 12 / 10 |
| Stator outer / inner diameter | 128 mm / 70.4 mm |
| Rotor outer / inner diameter | 69.4 mm / 35 mm |
| Magnet material | NdFe35 |
| Core material in the model | ChinaSteel 35CS250 |
| Speed | 1200 rpm |
| Rated current | 4.7 A rms |
| Conductors per coil | 70 |

The task specified M270-35A steel. It was not in the material library I used, so I chose 35CS250 as a substitute.

## Method

1. Built the 2D geometry of the stator, magnets, rotor and windings.
2. Defined the rotating band and the zero vector potential boundary.
3. Refined the mesh in the band region to a maximum element length of 0.5 mm.
4. Ran transient analyses for 10 ms with a 0.05 ms time step.

## Results

- Flux density reaches about 1.8 to 1.9 T in parts of the stator teeth and yoke, which indicates local saturation.
- The induced voltages are not purely sinusoidal and contain harmonics.
- There is clear cogging torque at no load.

| Induced voltages at no load | Torque at no load |
|---|---|
| ![Induced voltages](results/no-load/induced-voltage-abc.jpg) | ![Torque](results/no-load/torque.jpg) |

## Limitation

At 1200 rpm, the 10-pole rotor produces a 200 Hz voltage, which matches the 5 ms period in the no-load plot. The task specified 400 Hz for the current, and I used that value. The current is therefore not synchronised with the rotor and the average torque is close to zero. The rated-current analysis should be repeated at 200 Hz.

## Repository contents

| Folder | Contents |
|---|---|
| `docs/` | Analysis report (in Turkish) |
| `model/` | ANSYS Maxwell project file |
| `results/` | Plots at no load and at rated current |

Solver result files are not included. Open the `.aedt` file and run the analysis to generate them.

## Tools

ANSYS Maxwell 2D
