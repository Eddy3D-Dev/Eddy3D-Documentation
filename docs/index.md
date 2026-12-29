

Eddy3D is a Grasshopper plugin for Rhino 8 for urban microclimate and airflow simulation. Everything now ships in a single **Eddy3D** package that bundles several modules:

{!toolbar.md!}

<div class="grid cards" markdown>

- __Eddy3D Outdoor__

    ---

    Decoupled microclimate simulations, via wind and mean radiant temperature simulations. Driven by OpenFOAM and Radiance.

    ---

    [:octicons-arrow-right-24: Outdoor](#outdoor-wind-mrt)

- __Eddy3D Outdoor+__

    ---

    Fully coupled microclimate simulations, including wind, radiation, heat, and moisture transfer, driven by `urbanMicroclimateFoam` by ETH Zurich Building Physics.

    ---

    [:octicons-arrow-right-24: Outdoor+](#outdoor-coupled-microclimate)

- __Eddy3D Indoor__

    ---

    Modeling airflow, moisture content, and passive scalars in indoor spaces.

    ---

    [:octicons-arrow-right-24: Indoor](#indoor-airflow)

</div>

<style>
    /* Application header should be static for the landing page */
    .md-header {
      position: initial;
    }
    /* Hide navigation */
    @media screen and (min-width: 76.25em) {
      .md-sidebar--primary {
        display: none;
      }
    }
      .md-content__button {
    display: none;
  }
</style>

## Installation

### Plugin
Install **Eddy3D** via the Rhino Package Manager (`yak`) on either platform &mdash; run `PackageManager` in Rhino and search for **`Eddy3D`**.


### Simulation Engines (Windows / Mac)
Choose a simulation engine (one of the following):

- **FoamWin (Windows Only, native OpenFOAM 14):** Installed automatically by **Eddy3D Setup** from [`dhanninacs/foamWin`](https://github.com/dhanninacs/foamWin){ target="_blank" rel="noopener noreferrer" aria-label="dhanninacs/foamWin on GitHub (opens in a new tab)" } along with Eddy3D's precompiled Win64 solver overlay (`urbanMicroclimateFoam` + `hamFoam`) — no WSL, MSYS2, or administrator elevation required (MS-MPI optional for multi-core runs).
- **Docker or Podman:** [Download Docker Desktop](https://www.docker.com/products/docker-desktop/){ target="_blank" rel="noopener noreferrer" aria-label="Download Docker Desktop (opens in a new tab)" } or [download Podman Desktop](https://podman-desktop.io/downloads){ target="_blank" rel="noopener noreferrer" aria-label="Download Podman Desktop (opens in a new tab)" } (**Recommended cross-platform** — either engine pulls the same pre-configured OpenFOAM 14 image automatically; Auto-detect prefers Podman and falls back to Docker)
    - **Docker** — larger ecosystem, most familiar tooling; Docker Desktop needs a paid subscription for larger companies and runs containers through a privileged background daemon.
    - **Podman** — free, open-source, no licensing restrictions; daemonless and rootless by default, which keeps the attack surface smaller on shared or locked-down machines.
- **WSL (Windows Only):** [WSL Installation guide for Windows](https://learn.microsoft.com/en-us/windows/wsl/install){ target="_blank" rel="noopener noreferrer" aria-label="WSL Installation guide for Windows (opens in a new tab)" } (Ubuntu 24.04 + `openfoam14`; Eddy3D Setup compiles `urbanMicroclimateFoam` on demand)

The **MRT** component uses [Radiance](https://github.com/LBNL-ETA/Radiance){ target="_blank" rel="noopener noreferrer" aria-label="Radiance on GitHub (opens in a new tab)" }. The **Install Engines** component downloads and installs it automatically (Windows &amp; Mac, release `rad6R0P2`) under the per-user Eddy3D folder &mdash; no manual install needed.

## Anonymous Usage Analytics

Eddy3D is free for all users. To keep it that way, the plugin collects anonymous usage statistics: which components are used, which simulation engine runs, the Rhino and plugin versions, a salted one-way hash of the machine name (not reversible to any person), and the network organization (e.g. a university name). These numbers demonstrate real-world usage to research funders and guide development priorities. No geometry, file names, project content, or personal data are ever sent.

The analytics server also derives country, region and city from the IP address. Network organization and city together are the most identifying pair: a small institution in a small town can single out one lab.

From version 1.28.1, Eddy3D also sends run timings after a simulation or analysis, so that run times can be compared between computers. Each record holds the Eddy3D version, the engine or analysis, the mesh size, iterations, timings and whether the run finished, the processor and graphics card models, core count, memory, operating system, the time of the run, and a random ID created on your computer. File names, folder paths, geometry, results and log text are not sent. As with any connection, the server receives your IP address.

Both are on by default. To switch both off, set the environment variable `EDDY3D_ANALYTICS=0` before starting Rhino or `eddy3d-cli`. To switch off only the run timings, set `EDDY3D_BENCHMARKS=0`, or run `eddy3d-cli bench --off` once.

## Requirements

| Module   | Overview                                                     | Core engine            | Package | Rhino (ver) | OS support  | OpenFOAM (ver) | Radiance (ver) |
|----------|--------------------------------------------------------------|------------------------|-----------------------|-------------|----------------|----------------|----------------|
| Outdoor  | Decoupled wind + mean radiant temp                           | OpenFOAM; Radiance     | **Eddy3D**            | 8.27        | Windows / Mac     | 14 (Foundation) |  Auto (rad6R0P2)  |
| Outdoor+ | Fully coupled (wind, radiation, heat, moisture) | OpenFOAM   | **Eddy3D** | 8.27                  | Windows / Mac | 14 (Foundation) | —              |
| Indoor   | Airflow, moisture, passive scalars (indoor)                  | OpenFOAM               | **Eddy3D**            | 8.27        | Windows / Mac     | 14 (Foundation) | -              |

## Downloads

Install **Eddy3D** from the Rhino Package Manager (run `PackageManager` in Rhino 8 and search for **`Eddy3D`**). For the current version and release notes, see the [**Eddy3D download page**](https://eddy3d.com/download/){ target="_blank" rel="noopener noreferrer" aria-label="Eddy3D download page (opens in a new tab)" }.

!!! tip "Previous Versions"
    View the [**required Rhino 8.27 build details (8.27.26019.16022, en-us)**](https://rhinoversions.github.io/?version=8.27.26019.16022&locale=en-us){ target="_blank" rel="noopener noreferrer" aria-label="required Rhino 8.27 build details (8.27.26019.16022, en-us) (opens in a new tab)" }.

!!! note "One package"
    All modules &mdash; Outdoor, Outdoor+, Indoor, MRT, and FluidX3D &mdash; now ship in the single **`Eddy3D`** package on the Rhino Package Manager (`yak`). The former separate **`UMCF`** package (Outdoor+) has been retired.

## Getting Started

!!! tip "Start from a template"
    Eddy3D ships with starter templates for every module. Right-click the **`Template`** component in Grasshopper to browse and load one, then follow the numbered markers through the canvas.

![Starter template selection dialog](assets/home/template_selection.png){ loading=lazy }

## Modules

<details class="module-details" markdown="1" id="outdoor-wind-mrt">
<summary><strong>Outdoor &mdash; Wind &amp; MRT</strong></summary>

Decoupled microclimate simulations via wind (OpenFOAM) and mean radiant temperature (Radiance).

### Parallel computation

Parallel FoamWin runs on Windows use **Microsoft MPI** (`mpiexec`), which Eddy3D Setup installs on demand. Containerized (Podman / Docker) and WSL runs use OpenMPI (`mpirun`) automatically.

### Simple workflows

We value efficient workflows! See below for a one-directional urban CFD setup.

![Example of a one-directional urban CFD setup canvas](assets/home/canvas-setup.png){ loading=lazy }

*Video walkthroughs are on the [Video Tutorials](tutorials.md) page.*

</details>

<details class="module-details" markdown="1" id="outdoor-coupled-microclimate">
<summary><strong>Outdoor+ &mdash; Coupled microclimate</strong></summary>

![urbanMicroclimateFoam simulation preview](assets/home/outdoorplus/umcf.gif){ loading=lazy }

**Outdoor+** is the fully coupled microclimate module of the **Eddy3D** plugin, built on the open-source **`urbanMicroclimateFoam`** (UMCF) solver for `OpenFOAM`.

### Key Features

 🌊 **CFD** - Solves turbulent, convective airflow

- Handles heat and moisture transport in the `air` subdomain

 🏗️ **HAM** - Manages absorption and transport

- Controls storage of heat and moisture in porous building materials

☀️ **RAD** - Calculates net longwave and shortwave radiative heat fluxes

- Uses view factor approach

🌳 **VEG** - Solves heat balance for urban trees

- Handles green surfaces

![Analysis & Visualization showing wind patterns](assets/home/outdoorplus/image38.gif){ loading=lazy }

![Analysis & Visualization showing temperature and humidity distributions](assets/home/outdoorplus/image39.gif){ loading=lazy }

### Acknowledgments

Outdoor+ is based on the `urbanMicroclimateFoam` (UMF) open-source solver based on OpenFOAM, developed by the [Chair of Building Physics at ETH Zürich](https://carmeliet.ethz.ch/){ target="_blank" rel="noopener noreferrer" aria-label="Chair of Building Physics at ETH Zürich (opens in a new tab)" } the [Canada Research Chair Tier I in Multiscale Building Physics](https://www.usherbrooke.ca/recherche/en/udes/clusters/chairs/canada/multiscale-building-physics) at Université de Sherbrooke, Canada.

- [urbanMicroclimateFoam GitHub repository](https://github.com/OpenFOAM-BuildingPhysics/urbanMicroclimateFoam){ target="_blank" rel="noopener noreferrer" aria-label="urbanMicroclimateFoam GitHub repository (opens in a new tab)" }

![ETH Zurich logo](assets/home/outdoorplus/eth.png){ loading=lazy }

This project is partially funded by [Perkins&Will Research](https://perkinswill.com/research/){ target="_blank" rel="noopener noreferrer" aria-label="Perkins&Will Research (opens in a new tab)" }. Their support has been instrumental in advancing this tool.

![Perkins&Will logo](assets/home/outdoorplus/PW-logo-black.png){ loading=lazy }

This project originated from the VIP - Surrogate Models for Urban Regeneration during Fall 2024. Visit the [VIP - Surrogate Models for Urban Regeneration documentation](https://vip-smur.github.io/24fa-microclimate-umcf/){ target="_blank" rel="noopener noreferrer" aria-label="VIP - Surrogate Models for Urban Regeneration documentation (opens in a new tab)" } for more details and view the final presentation.

</details>

<details class="module-details" markdown="1" id="indoor-airflow">
<summary><strong>Indoor &mdash; Airflow</strong></summary>

Modeling airflow, moisture content, and passive scalars in indoor spaces.

*See the [Video Tutorials](tutorials.md) page for the Indoor Wind &amp; COVID-19 walkthrough.*

</details>
