# Path-Dependent Mechanical Responses in Jammed Granular Systems

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20661070.svg)](https://doi.org/10.5281/zenodo.20661070)

This repository contains the LIGGGHTS input scripts and representative
simulation data used to study path-dependent mechanical responses under
compression and expansion in frictionless and frictional jammed granular
systems.

中文题目：无摩擦与有摩擦堵塞颗粒体系中压缩/膨胀路径依赖的力学响应

Proposed manuscript title:

> Path-Dependent Mechanical Responses under Compression and Expansion in
> Frictionless and Frictional Jammed Granular Systems

## Scientific scope

Two athermal quasistatic protocols are considered:

- **AQC**: athermal quasistatic compression after the preparation stage.
- **AQE**: athermal quasistatic expansion from a deeply jammed state.

The scripts generate or analyze:

- macroscopic pressure;
- recursive coordination number and rattler fraction;
- instantaneous and relaxed bulk moduli;
- instantaneous and relaxed shear moduli;
- particle and contact dumps for contact-network analysis.

## Repository structure

```text
seed1 ... seed10/
├── nofric1/
│   ├── nofric/                 # frictionless AQC, N = 10000-40000
│   ├── nofric expand/          # frictionless AQE, N = 10000-40000
│   └── GB/
│       ├── nofric/             # B and G calculations from AQC restarts
│       └── nofric expand/      # B and G calculations from AQE restarts
└── fric0.1-0.5(40000)/
    ├── fric0.1-0.5(40000)/     # frictional AQC, mu = 0.1-0.5
    ├── fric0.1-0.5(40000)expand/ # frictional AQE, mu = 0.1-0.5
    └── GB/
        ├── fric0.1-0.5(40000)/
        └── fric0.1-0.5(40000)expand/
```

`B` denotes bulk-modulus calculations and `G` denotes shear-modulus
calculations. The number in a frictionless filename is the particle number
`N`; the decimal number in a frictional filename is the friction coefficient
`mu`.

Only `seed1` contains representative CSV outputs. The other seed directories
contain the corresponding calculation scripts.

## Reproducibility notes

- The ten seed directories use independent `insert/pack` random seeds.
- Frictionless finite-size simulations use `N = 10000, 20000, 30000, 40000`.
- Frictional simulations use `N = 40000` and `mu = 0.1, 0.2, 0.3, 0.4, 0.5`.
- The GB scripts read restart files produced by the corresponding AQC or AQE
  simulations.
- Output directories referenced by the scripts must exist before a run unless
  the local LIGGGHTS workflow creates them separately.

## Software

The input files are intended for LIGGGHTS-INL with the Hertz-Mindlin granular
contact model. Exact compatibility can depend on the locally compiled
LIGGGHTS version and enabled packages.

Typical execution:

```bash
mpirun -np <NPROCS> lmp_auto -in in.jamming+40000+friction0.1
```

Replace `lmp_auto` and `<NPROCS>` with the executable name and MPI process
count used on the target system.

## Data description

Representative CSV files in `seed1` include pressure and elastic-modulus
outputs. Particle/contact dumps and restart files are intentionally excluded
because they can be regenerated and may be too large for a source-code
repository.

## Citation

The archived `v1.0.0` release is available at:

> Gu, J. K. (2026). *Path-Dependent Mechanical Responses under Compression
> and Expansion in Frictionless and Frictional Jammed Granular Systems*
> (Version 1.0.0) [Computer software]. Zenodo.
> https://doi.org/10.5281/zenodo.20661070

The version DOI above identifies the exact archived release. The concept DOI
`10.5281/zenodo.20661069` always resolves to the latest archived version.
Additional citation metadata are provided in [`CITATION.cff`](CITATION.cff).

## License

The scripts and example data are released under the MIT License. See
[`LICENSE`](LICENSE).
