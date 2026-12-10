<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.png">
  <img alt="NumerixWeave family: core engine, apps, libraries and tools" src="./assets/banner-light.png" width="100%">
</picture>

# NumerixWeave

NumerixWeave is a family of Python packages for computational solid mechanics, written in [Taichi](https://www.taichi-lang.org/) so the same code runs on CPU and on NVIDIA GPUs.

## What it is

It provides constitutive models, iterative solvers and pre-/post-processing as libraries, and three simulation frameworks built on them: finite elements (`tifem`), FFT-Galerkin homogenization (`tifft`) and multi-phase phase field (`tipf`).

Companion tools in this organization cover microstructure and mesh generation, a desktop client for the capability service, and a Blender add-on for inspecting saved VTK fields. A maintained fork of Taichi Lang will also be published here.

NumerixWeave is developed by Assoc. Prof. [Shmuel Osovski](https://meeng.technion.ac.il/en/member/shmuel-osovski/) and colleagues at the [CEµM² lab](https://sosovski.group/) (Computational and Experimental Micromechanics of Materials), Faculty of Mechanical Engineering, Technion — Israel Institute of Technology.

## Repositories

| Repository | What it is |
|---|---|
| [NumerixWeave](https://github.com/NumerixWeave/NumerixWeave) | The core monorepo: install bundle `numerixweave` plus the libraries and simulation applications listed below |
| [NumerixWeave-Studio](https://github.com/NumerixWeave/NumerixWeave-Studio) | Tauri 2 + Vite + TypeScript desktop client. Studio talks HTTP to an installed NumerixWeave capability service; it does not own simulation providers or application source |
| [NW_Microgen](https://github.com/NumerixWeave/NW_Microgen) | Python package `nw-microgen` for producing solver-ready voxel fields and structured hexahedral meshes for woven, unidirectional, and matrix-rich composite laminates |
| [NW_blender](https://github.com/NumerixWeave/NW_blender) | Blender add-on (NumerixWeave Viz) and a separate NumPy/VTK worker to inspect a saved VTK simulation field and turn it into a Blender scene. Neither Studio nor a solver installation is required for those workflows |
| [NW_Engine](https://github.com/NumerixWeave/NW_Engine) | NumerixWeave's maintained fork of [Taichi Lang](https://github.com/taichi-dev/taichi), offered as an experimental opt-in backend |

The libraries and applications in the core monorepo are installed as separate distributions (`nw-` plus the import name: `pip install nw-tifem` gives you `import tifem`):

| Distribution | Import | Status | What it is |
|---|---|---|---|
| `numerixweave` | — | beta | Install bundle: the three libraries, plus the applications through the extras `[tifem]`, `[tifft]`, `[tipf]`, `[all]` |
| `nw-ticonstit` | `ticonstit` | beta | Constitutive laws and stress integrators: elasticity, (visco)plasticity, GTN, phase-field fracture, cohesive zones, EOS, thermal |
| `nw-tisolvers` | `tisolvers` | beta | Matrix-free iterative solvers on Taichi fields: Krylov, Newton-Krylov, L-BFGS, multigrid, preconditioners, bound-constrained damage solvers |
| `nw-tiprpo` | `tiprpo` | alpha | Mesh and voxel pre-processing, damage seeding, VTI/VTU/NPZ output |
| `nw-tifem` | `tifem` | beta | Finite elements (HEX8, HEX20, Tet4, Tet10): small-strain and total-Lagrangian mechanics, dynamics, fracture, GTN, heat transfer |
| `nw-tifft` | `tifft` | beta | FFT-Galerkin micromechanics and homogenization, configured by one YAML file |
| `nw-tipf` | `tipf` | alpha | Multi-phase, multi-species finite-difference phase field with explicit, IMEX and implicit time stepping |
| `nw-capabilities` | `nw_capabilities` | alpha | Capability contracts and version model shared by the applications' providers and their clients; optional local service (`server` extra) |

The libraries do not depend on each other or on the applications; the applications use the libraries but never another application. `nw-flowtrace` is a development tool and is not published. Under 0.x versioning a minor release may change the API, so the packages require each other within one minor version; upgrade them together.

## Install

> **Not on PyPI yet.** The packages are published to PyPI with the first public beta. Until then the `pip install` commands below do not find them; use the developer setup instead.

```bash
pip install "numerixweave[tifem]"   # libraries + finite elements
pip install "numerixweave[tifft]"   # libraries + FFT-Galerkin homogenization
pip install "numerixweave[all]"     # libraries + tifem, tifft and tipf
```

You need CPython 3.11 to 3.13 on Linux x86_64, macOS arm64 or Windows x86_64. On macOS, run tifem and tifft on CPU.

### Developer setup

```bash
# Install uv once
curl -LsSf https://astral.sh/uv/install.sh | sh

git clone https://github.com/NumerixWeave/NumerixWeave.git
cd NumerixWeave

# Install every workspace member from the shared lockfile
uv sync --all-packages
```

The demos live in the repository's `examples/` folder. Inside the workspace, run them with `uv run python run.py` from the demo folder. Two starting points from the monorepo README:

```bash
# FEM: elastic block under uniaxial stretch (needs the mesh extra; builds its mesh with gmsh)
pip install "numerixweave[tifem]" "nw-tifem[mesh]"
cd NumerixWeave/examples/fem/demos/00_elastic_smoke
TI_BACKEND=cpu python run.py

# FFT: homogenization of a stiff cubical inclusion
pip install "numerixweave[tifft]"
cd NumerixWeave/examples/fft/demos/03_linear_elasticity_homogenization
TI_BACKEND=cpu python run.py
```

Companion tools have their own setup in their repositories. Microgen is managed with uv (`uv sync --extra dev`; Python 3.11–3.13). The Blender add-on is built with `python3 tools/build_addon.py numerixweave_viz.zip` and installed from Disk in Blender 4.0 or newer. Studio is built from source (Rust >= 1.77, Node.js >= 20, pnpm >= 9) against a NumerixWeave workspace whose Python has `nw-capabilities[server]` installed.

## Documentation

Documentation: [https://numerixweave.github.io/NumerixWeave/](https://numerixweave.github.io/NumerixWeave/)

## Citation

If you use NumerixWeave in your work, please cite it using [`CITATION.cff`](https://github.com/NumerixWeave/NumerixWeave/blob/main/CITATION.cff) in the core repository. A Zenodo DOI is planned after the first public release; that file does not yet contain a DOI or a release version.

Authors listed there: Shmuel Osovski, Stylianos Tsopanidis, Ilya Slobodkin, and Lev Misiuk.

NumerixWeave Microgen has its own [`CITATION.cff`](https://github.com/NumerixWeave/NW_Microgen/blob/main/CITATION.cff).

## License

Licenses differ by repository. Use the `LICENSE` file in each repo (and `NOTICE` / `NOTICE.md` where present).

| Repository | License |
|---|---|
| NumerixWeave | MIT |
| NumerixWeave-Studio | MIT |
| NW_Microgen | MIT for the headless Python package; the companion scripts in `blender/` are GPL-3.0-or-later and are not included in the Python package archives |
| NW_blender | GPL-3.0-or-later |
| NW_Engine | Apache License 2.0 (upstream Taichi Lang) |

## Lab

NumerixWeave is a project of the [CEµM² lab](https://sosovski.group/) at the [Faculty of Mechanical Engineering](https://meeng.technion.ac.il/), Technion — Israel Institute of Technology.
