# 🚀 Space Battle Simulator — Genetic Evolution Engine

A high-fidelity 2D space combat simulator that uses a **genetic algorithm** to evolve optimal warship designs through iterative battle simulation. Rather than designing ships analytically, thousands of simulated battles determine which configurations win — converging on empirically dominant designs over generations.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Lab-F37626?style=flat&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-2.2+-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.10+-11557c?style=flat)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

---

## Overview

Space warfare is a high-dimensional optimization problem. Unlike ground or naval combat, there is no atmosphere to slow projectiles, no convective cooling for weapons heat, and propulsion determines whether a ship can even choose its engagement range.

This project encodes ship designs as **12-gene chromosomes** and evolves populations of ships across 30 generations using selection, crossover, and mutation. A live physics engine runs every battle: ships thrust, fire, manage heat, and die in a 2D arena. The genetic algorithm selects winners, breeds offspring, and converges on configurations that dominate under the rules of the simulation.

---

## Features

- **High-fidelity 2D physics engine** — positional ships, real projectile travel, guided missiles, heat accumulation
- **4 weapon types** — kinetic railguns, directed-energy lasers, guided missiles, point defense interception
- **Genetic algorithm** — tournament selection, blend crossover, Gaussian mutation, elitism
- **Sensitivity analysis** — identifies which genes actually drive victory across the gene range
- **Interactive battle replay** — `FuncAnimation` → `to_jshtml()` embedded HTML5 player in-notebook
- **Standalone browser visualizer** — full JS physics port, no Python required, 4 preset matchups
- **Custom ship challenger** — configure your own ship by attribute and fight the evolved winner

---

## Quickstart

### Requirements
```bash
pip install numpy matplotlib jupyter
```

### Run
```bash
jupyter lab space_battle_sim.ipynb
```

Run all cells top to bottom. The evolution loop (~2 min) will print each generation live. The battle replay cell renders an interactive player directly in the notebook output.

### Browser visualizer (no Python needed)

Open `battle_replay.html` in any browser. Choose a preset matchup and hit **▶ Load & Fight**.

---

## How It Works

### Ship DNA

Each ship is encoded as a dictionary of 12 genes:

| Gene | Range | Role |
|---|---|---|
| `mass` | 20–200 | Inertia, hit radius |
| `thrust` | 5–80 | Acceleration, range control |
| `armor` | 10–150 | Hull hit points |
| `max_heat` | 50–300 | Burst fire capacity |
| `heat_dissipation` | 2–20 | Sustained fire rate |
| `sensor_range` | 200–1200 | Targeting range, first-strike advantage |
| `preferred_range` | 50–900 | Drives tactical movement AI |
| `railgun_mounts` | 0–3 | Kinetic turrets |
| `laser_mounts` | 0–3 | Directed energy emitters |
| `missile_tubes` | 0–4 | Guided munition launchers |
| `missile_ammo` | 0–12 | Finite missile supply |
| `pd_mounts` | 0–2 | Point defense turrets |

### Genetic Algorithm
```
Initialize random population (20 ships)
│
└─► For each generation:
      ├─ Fight 10 battles per ship vs random opponents
      ├─ Score fitness: 60% win rate + 25% damage + 15% survival
      ├─ Keep top 20% unchanged (elitism)
      ├─ Tournament select parents → blend crossover → Gaussian mutate
      └─ Repeat for 30 generations (~6,000 total battles)
```

### Tactical AI

Each tick, ships evaluate distance to target against their `preferred_range` and either close, retreat, or strafe. This produces emergent archetypes — snipers, brawlers, kiters — purely from the gene encoding.

---

## Outputs

| File | Description |
|---|---|
| `space_battle_sim.ipynb` | Main notebook — simulation, GA, analysis, custom challenger |
| `battle_replay.html` | Self-contained browser visualizer |
| `evolution_results.png` | 8-panel evolution analysis (fitness, genes, radar, weapons, heat) |
| `gene_importance.png` | Sensitivity analysis — which attributes drive victory |
| `space_battle_experiment.md` | Full experiment documentation |
| `tech_stack.md` | Technology and architecture writeup |

---

## Configuration

All parameters live in the `CONFIG` dict at the top of the notebook:
```python
CONFIG = {
    "population_size": 20,      # Ships per generation
    "num_generations": 30,      # Evolution depth
    "battles_per_ship": 10,     # Battles per fitness evaluation
    "mutation_rate": 0.15,      # Per-gene mutation probability
    "starting_distance": 1400,  # Engagement opening range
    "laser_range": 300,         # Max effective laser range
    ...
}
```

**Tuning tips:**
- Increase `starting_distance` → missiles and railguns dominate over lasers
- Reduce `starting_distance` → lasers and brawler builds dominate
- Raise `mutation_rate` → more exploration, slower convergence
- Raise `num_generations` + `population_size` → more thorough evolution

---

## Extending the Simulation

The codebase is intentionally transparent — every mechanism is plain Python. Natural next steps:

- **Electronic warfare** — `jamming_power` gene degrades enemy targeting accuracy
- **Fuel budget** — finite delta-v; aggressive maneuvering becomes a resource trade-off
- **Fleet battles** — evolve fleet compositions (escort + striker + carrier) rather than solo ships
- **Asymmetric evolution** — evolve counters against a fixed archetype opponent
- **Cost-constrained fitness** — optimize win rate per build cost, not raw win rate
- **Terrain** — asteroid occlusion changes sensor and missile dynamics entirely

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.10+ |
| Numerical | NumPy |
| Visualization | Matplotlib (`FuncAnimation`, `GridSpec`, polar axes, `FancyBboxPatch`) |
| Notebook | JupyterLab — `to_jshtml()` for in-cell HTML5 animation player |
| Browser visualizer | Vanilla JS + HTML5 Canvas 2D API |
| Physics & GA | Python stdlib (`math`, `random`, `copy`, `dataclasses`) |

---

## License

MIT
