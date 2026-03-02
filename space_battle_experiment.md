# Space Battle Simulation — Experiment Documentation

**Author:** Leo Chen
**Date:** February 27, 2026
**Environment:** Jupyter Notebook + Python 3 / HTML5 Canvas Visualizer

---

## Overview

This experiment explores the use of **iterative simulation** and **genetic algorithms** to discover optimal warship designs for space combat. Rather than reasoning toward a solution, the system lets thousands of simulated battles determine which ship configurations actually win — converging on designs that are empirically dominant under the physics rules of the simulation.

The core question: *given a configurable space of ship attributes, which combinations of size, weapons, propulsion, and heat management produce the most effective combatants?*

---

## Why Space Combat?

Space warfare differs fundamentally from ground or naval combat in ways that make intuition unreliable:

**No atmosphere.** Projectiles travel indefinitely without drag. Lasers don't scatter. There is no cover from terrain.

**Heat is a weapon system constraint.** With no convective cooling available in vacuum, every weapon fired heats the ship. Sustained fire rates are physically bounded by how fast a ship can radiate that heat away.

**Propulsion determines engagement geometry.** A faster ship chooses whether to fight — it can close to its preferred range or disengage at will. This makes thrust-to-mass ratio potentially more decisive than raw firepower.

**Detection happens at vast distances.** Cold space against hot ships means infrared signatures are visible far beyond weapon range. Sensor range and stealth (minimizing thermal output) shape who gets first-strike advantage.

These compounding factors make space combat a high-dimensional optimization problem — ideal for simulation-driven discovery rather than analytical reasoning.

---

## Simulation Design

### Arena

Battles are fought in a 2000 × 2000 unit 2D arena. Ships start 1,400 units apart and close or retreat based on their preferred engagement range. The arena has soft boundaries — ships experience repulsive forces near edges to prevent escape.

### Ship Attributes (Genes)

Each ship design is encoded as 12 continuous/discrete genes:

| Gene | Range | Effect |
|---|---|---|
| `mass` | 20 – 200 | Affects inertia, hit radius, armor capacity |
| `thrust` | 5 – 80 | Engine force; drives maneuverability and speed cap |
| `armor` | 10 – 150 | Hull hit points before destruction |
| `max_heat` | 50 – 300 | Total heat capacity before damage begins |
| `heat_dissipation` | 2 – 20 | Heat shed per tick; controls sustained fire rate |
| `sensor_range` | 200 – 1200 | Detection and targeting range |
| `preferred_range` | 50 – 900 | Target engagement distance; drives tactical movement |
| `railgun_mounts` | 0 – 3 | Kinetic turrets; high speed, straight-line projectiles |
| `laser_mounts` | 0 – 3 | Directed energy; instant hit, heat-intensive, range-limited |
| `missile_tubes` | 0 – 4 | Guided munitions; high damage, limited ammo, interceptable |
| `pd_mounts` | 0 – 2 | Point defense; intercepts incoming missiles |
| `missile_ammo` | 0 – 12 | Total missiles carried; non-replenishable during battle |

### Weapon Physics

**Railguns** fire kinetic projectiles at 80 units/tick. They travel in straight lines with slight spread, expire after 60 ticks, and generate 15 heat per shot. Multiple mounts increase fire rate.

**Lasers** deal instant damage with distance falloff — full damage at point blank, 10% at maximum range (300 units). They generate 20 × mount count heat per firing cycle, making them heat-limited at longer ranges.

**Missiles** are guided munitions that steer toward their target each tick. They travel at 25 units/tick, deal 30 damage on impact, and can be intercepted by point defense systems. Ships carry a finite supply.

**Point Defense** operates automatically — when an incoming missile enters 60 units of the ship, PD turrets intercept and destroy it.

### Tactical AI

Ships move according to a simple range-preference loop each tick:

- If distance to enemy exceeds preferred range by more than 20%, thrust toward enemy
- If distance is less than 70% of preferred range, thrust away (retreat/kite)
- Otherwise, strafe perpendicular to the line to the enemy (orbiting behavior)

This creates distinct behavioral archetypes: snipers that hold long range, brawlers that close aggressively, and kiters that maintain a precise standoff distance.

### Battle Resolution

A battle runs tick by tick until one ship is destroyed or 600 ticks elapse. If both ships survive the time limit, the ship with higher remaining HP percentage wins. Each tick: ships move, fire weapons, projectiles update and check collisions, heat dissipates.

---

## Genetic Algorithm

### Population and Generations

The population consists of 20 ship designs per generation. Each generation runs 10 battles per ship against random opponents from the same population, producing fitness scores. Over 30 generations this yields up to **6,000 total simulated battles**.

### Fitness Function

Fitness is a weighted combination of three signals:

```
fitness = (win_rate × 0.60) + (damage_efficiency × 0.25) + (survival_margin × 0.15)
```

Win rate is the primary driver. Damage efficiency rewards ships that deal damage even in losses — encouraging aggressive designs that don't just survive. Survival margin rewards ships that win decisively rather than barely.

### Selection and Reproduction

**Elitism:** The top 20% of ships by fitness are carried into the next generation unchanged. This preserves discovered solutions while the rest of the population evolves.

**Tournament selection:** Parent ships are chosen by running small random tournaments — 3 ships compete and the highest-ranked one is selected. This gives better ships more reproductive chances while keeping diversity.

**Blend crossover:** Child genes are computed as a random linear interpolation between two parents. If parent A has thrust = 60 and parent B has thrust = 20, the child could have any value in that range (plus slight extrapolation).

**Gaussian mutation:** Each gene mutates independently with 15% probability, shifted by a random Gaussian offset scaled to 20% of that gene's range. This explores nearby design space without catastrophic jumps.

### Convergence

The algorithm typically converges on a stable best design within 15–20 generations. Later generations refine rather than discover — fitness gains become incremental as the population clusters around the dominant archetype.

---

## Key Dimensions Not Initially Obvious

Several factors emerged as important through simulation that designers often underweight intuitively:

**Engagement range preference is strategic, not just tactical.** A ship optimized for 200-unit combat will consistently lose to the same ship if forced to fight at 800 units — the "best" ship is always relative to engagement range. Designs that force fights at their preferred distance outperform designs with better raw stats at the wrong range.

**Heat management gates sustained performance.** A ship with three laser mounts and poor heat dissipation fires two volleys then goes silent while it cools. The genetic algorithm consistently discovers that heat dissipation relative to weapon heat generation matters more than raw weapon count.

**Point defense shifts the missile calculus entirely.** Missile boats with no PD counter lose decisively to PD-heavy designs. When PD is present in a population, missile tubes become less selected because missile ammo depletes against a target that neutralizes them.

**Sensor range determines who gets first strike.** Ships with sensors that significantly outrange opponents begin firing before the enemy can return fire. In short battles, this early damage accumulation is decisive.

**Mass has non-obvious effects.** Heavier ships are harder to accelerate, making them poor at maintaining preferred range — but they also have larger hit radii. The algorithm often settles on medium mass configurations that avoid both the mobility penalty of heavies and the fragility of lights.

---

## Outputs

### Evolution Charts (`evolution_results.png`)

An 8-panel analysis showing:
- Best and average fitness convergence curves over 30 generations
- Individual gene trajectories for mass, thrust, armor, and sensor range
- Radar chart of the best ship's normalized attribute profile
- Weapon loadout of the final best design
- Heat management efficiency ratio over generations

### Gene Importance Analysis (`gene_importance.png`)

A sensitivity sweep testing each gene across its full range while holding others random. Genes that produce high variance in win rates are identified as most influential. This chart changes with every run as weapon balance and population characteristics shift.

### Battle Replay

Two replay formats are available:

**`battle_replay.html`** — A self-contained browser-based visualizer with the full physics engine ported to JavaScript. Supports 4 preset matchups (Railgun Tank vs Laser Striker, Missile Boat vs PD Fortress, Light Brawler vs Heavy Bruiser, Random vs Random). Features a live combat log, HP bars, heat tracking, and play/pause/speed controls.

**In-notebook animation** — A `matplotlib FuncAnimation` rendered via `to_jshtml()` and embedded as an interactive HTML5 player directly in the Jupyter output cell. Shows the evolved best ship fighting a random challenger with projectile tracking and live HP curves.

---

## Configuration Reference

All simulation parameters are centralized in the `CONFIG` dictionary at the top of the notebook. Key levers for experimentation:

**To make missiles dominant:** increase `missile_speed` (35+), increase starting distance (1800+), reduce `point_defense_range` (30).

**To make lasers dominant:** reduce `starting_distance` (800), increase `laser_range` (500+), reduce arena size.

**To accelerate convergence:** reduce `population_size` to 10, increase `battles_per_ship` to 20, reduce `mutation_rate` to 0.05 after generation 10.

**To maintain diversity longer:** increase `mutation_rate` to 0.25, reduce `elite_fraction` to 0.1.

---

## Suggested Extensions

**Electronic warfare.** Add a `jamming_power` gene that degrades enemy sensor range and targeting accuracy. This introduces a counter to high-sensor designs and creates a new axis of specialization.

**Fuel as a resource.** Give ships a finite delta-v budget. Ships that maneuver aggressively exhaust their fuel and become stationary targets late in battle. This fundamentally changes the thrust tradeoff.

**Fleet composition.** Extend `run_battle` to spawn 3–5 ships per side. DNA now encodes a fleet role (escort, striker, carrier) and the genetic algorithm optimizes team compositions rather than individual ships.

**Asymmetric matchups.** Evolve one population against a fixed opponent archetype (e.g., always fight a PD fortress) to discover specialized counters.

**Multi-objective fitness.** Add a cost constraint based on `dna.cost()` and optimize for win rate per unit cost rather than raw win rate. This produces efficient designs rather than maxed-out ones.

**Terrain.** Add asteroid patches as line-of-sight blockers. Ships with high sensor range lose their advantage; missile boats gain because missiles can navigate around obstacles.

---

## Files

| File | Description |
|---|---|
| `space_battle_sim.ipynb` | Main Jupyter notebook — simulation engine, genetic algorithm, analysis |
| `battle_replay.html` | Standalone browser visualizer — open directly, no Python needed |
| `evolution_results.png` | 8-panel evolution analysis chart |
| `gene_importance.png` | Sensitivity analysis — which genes drive victory |
| `battle_replay_final.png` | Static final frame of the post-evolution battle replay |
| `space_battle_experiment.md` | This document |
