<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.png">
  <img alt="NumerixWeave family: core engine, apps, libraries and tools" src="./assets/banner-light.png" width="100%">
</picture>

# NumerixWeave

NumerixWeave is a family of Python packages for computational solid mechanics. It runs on [NW Engine](https://github.com/NumerixWeave/NW_Engine), our maintained fork of [Taichi Lang](https://github.com/taichi-dev/taichi), so the same code runs on CPU and on NVIDIA GPUs. NW Engine is installed as `nw-engine` and imported as `taichi`.

The first public beta, 2026.12, is on PyPI.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25119540.svg)](https://doi.org/10.5281/zenodo.25119540)

## What it is

Libraries for constitutive models, iterative solvers and pre-/post-processing, and three simulation frameworks built on them: finite elements (`tifem`), FFT-Galerkin homogenization (`tifft`) and multi-phase phase field (`tipf`). `nw-tidist` supplies the experimental distributed-memory transports used by `tifem` and `tipf`.

Companion tools in this organization cover microstructure and mesh generation, a desktop client for the capability service, and a Blender add-on for inspecting saved VTK fields.

NumerixWeave is developed by Assoc. Prof. [Shmuel Osovski](https://meeng.technion.ac.il/en/member/shmuel-osovski/) and colleagues at the [CEµM² lab](https://sosovski.group/) (Computational and Experimental Micromechanics of Materials), Faculty of Mechanical Engineering, Technion — Israel Institute of Technology.

## Install

CPython 3.12 on Linux x86_64, Linux aarch64 (both with CUDA) or macOS arm64 (CPU):

```bash
pip install "numerixweave-engine[all]"     # NW Engine, the libraries and tifem, tifft, tipf
pip install "numerixweave-engine[tifem]"   # or one application: [tifem], [tifft], [tipf]
pip install nw-microgen                    # composite microstructures and meshes
```

There are no Windows wheels yet. The [installation guide](https://numerixweave.github.io/NumerixWeave/installation/) covers PyTorch for `tifft`, the optional extras and the developer setup.

A first run, from a clone of the core repository:

```bash
git clone https://github.com/NumerixWeave/NumerixWeave.git
cd NumerixWeave/examples/fft/demos/03_linear_elasticity_homogenization
pip install "numerixweave-engine[tifft]"
TI_BACKEND=cpu python run.py
```

## Repositories

| Repository | What it is |
|---|---|
| [NumerixWeave](https://github.com/NumerixWeave/NumerixWeave) | The core monorepo: the libraries, the three applications and the install bundle `numerixweave-engine` |
| [NW_Engine](https://github.com/NumerixWeave/NW_Engine) | Our maintained fork of Taichi Lang, published as `nw-engine` (import `taichi`) |
| [NW_Microgen](https://github.com/NumerixWeave/NW_Microgen) | `nw-microgen`: solver-ready voxel fields and structured hexahedral meshes for woven, unidirectional and matrix-rich composite laminates |
| [NW_blender](https://github.com/NumerixWeave/NW_blender) | Blender add-on (NumerixWeave Viz) and a NumPy/VTK worker that turn a saved VTK field into a Blender scene; no solver installation needed |
| [NW_Studio](https://github.com/NumerixWeave/NW_Studio) | Desktop client (Tauri 2) for the NumerixWeave capability service; built from source, works with the PyPI packages |

## Packages

Each package is published as `nw-` plus its import name (`pip install nw-tifem` gives `import tifem`):

| Distribution | Import | Status | What it is |
|---|---|---|---|
| `numerixweave-engine` | — | beta | Install bundle: `nw-engine` and the three computational libraries; applications through the extras `[tifem]`, `[tifft]`, `[tipf]`, `[all]` |
| `nw-ticonstit` | `ticonstit` | beta | Constitutive laws and stress integrators: elasticity, (visco)plasticity, GTN, phase-field fracture, cohesive zones, EOS, thermal |
| `nw-tisolvers` | `tisolvers` | beta | Matrix-free iterative solvers on Taichi fields: Krylov, Newton-Krylov, L-BFGS, multigrid, preconditioners, bound-constrained damage solvers |
| `nw-tiprpo` | `tiprpo` | alpha | Mesh and voxel pre-processing, damage seeding, VTI/VTU/NPZ output |
| `nw-tifem` | `tifem` | beta | Finite elements (HEX8, HEX20, Tet4, Tet10): small-strain and total-Lagrangian mechanics, dynamics, fracture, GTN, heat transfer |
| `nw-tifft` | `tifft` | beta | FFT-Galerkin micromechanics and homogenization, configured by one YAML file |
| `nw-tipf` | `tipf` | alpha | Multi-phase, multi-species finite-difference phase field with explicit, IMEX and implicit time stepping |
| `nw-tidist` | `tidist` | experimental | Multi-process (multi-GPU) building blocks: transports, partitions, halo exchange |
| `nw-capabilities` | `nw_capabilities` | alpha | Capability contracts shared by the applications and their clients; optional local service (`server` extra) |

The libraries do not depend on each other; the applications use the libraries but never another application. Under 0.x versioning a minor release may change the API, so the packages require each other within one minor version: upgrade them together.

## Documentation

[numerixweave.github.io/NumerixWeave](https://numerixweave.github.io/NumerixWeave/)

## Citation

Please cite NumerixWeave with the [`CITATION.cff`](https://github.com/NumerixWeave/NumerixWeave/blob/main/CITATION.cff) of the core repository, or its DOI [10.5281/zenodo.25119540](https://doi.org/10.5281/zenodo.25119540), which covers every release; each release is archived on Zenodo with its own DOI as well. Authors: Shmuel Osovski, Stylianos Tsopanidis, Ilya Slobodkin and Lev Misiuk.

| Repository | DOI (all releases) |
|---|---|
| NumerixWeave | [10.5281/zenodo.25119540](https://doi.org/10.5281/zenodo.25119540) |
| NW_Engine | [10.5281/zenodo.25100480](https://doi.org/10.5281/zenodo.25100480) |
| NW_Studio | [10.5281/zenodo.25120483](https://doi.org/10.5281/zenodo.25120483) |

NW_Engine, NW_Microgen, NW_blender and NW_Studio each have their own `CITATION.cff`.

## License

Each repository has its own `LICENSE` (and `NOTICE` where present).

| Repository | License |
|---|---|
| NumerixWeave | LGPL-3.0-only |
| NW_Engine | Apache-2.0 (as upstream Taichi Lang) |
| NW_Microgen | MIT for the Python package; the companion scripts in `blender/` are GPL-3.0-or-later and are not in the package archives |
| NW_blender | GPL-3.0-or-later |
| NW_Studio | MIT |

## Lab

NumerixWeave is a project of the [CEµM² lab](https://sosovski.group/) at the [Faculty of Mechanical Engineering](https://meeng.technion.ac.il/), Technion — Israel Institute of Technology.
