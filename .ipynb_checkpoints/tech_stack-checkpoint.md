# Space Battle Simulation — Technology & Tech Stack

**Date:** February 27, 2026

---

## Overview

This experiment is built entirely in Python with a browser-based companion visualizer written in vanilla JavaScript. No external simulation frameworks, game engines, or ML libraries were used — the genetic algorithm and physics engine are implemented from scratch to keep every mechanism transparent and configurable.

---

## Core Language

### Python 3
The entire simulation, genetic algorithm, and analysis pipeline runs in Python 3. Python was chosen for its rapid iteration speed, native support for Jupyter, and the quality of its scientific computing ecosystem. The simulation engine uses only the standard library for physics logic — no physics framework dependencies.

---

## Notebook Environment

### Jupyter (JupyterLab / Jupyter Notebook)
The experiment is structured as a `.ipynb` notebook, making it a live document where code, outputs, charts, and animations coexist in a single file. Jupyter's cell-by-cell execution model is well suited to iterative simulation work — you can re-run individual stages (e.g., re-run evolution without re-running the class definitions) without restarting the entire pipeline.

JupyterLab is the recommended interface. It adds a file browser, markdown preview via right-click, and a more modern tab-based layout over classic Jupyter Notebook.

---

## Scientific Computing

### NumPy
Used for numerical operations throughout the analysis layer — computing generation-level statistics (mean fitness, std dev), normalizing gene values for radar charts, generating linearly-spaced test values for the sensitivity sweep, and seeding the random number generator for reproducibility (`np.random.seed`).

NumPy is the foundational array library for scientific Python. Nearly every data science and simulation workflow in Python depends on it either directly or as a dependency of higher-level libraries.

### Python `math` module (standard library)
All per-tick physics calculations — distance, angle, thrust vector decomposition, trigonometry for orbital maneuvering — use Python's built-in `math` module rather than NumPy. For scalar operations on individual ships, `math.hypot`, `math.atan2`, `math.cos`, and `math.sin` are faster than NumPy equivalents because they avoid array overhead.

---

## Visualization

### Matplotlib
The primary visualization library for all static and animated outputs.

**Static charts** use `matplotlib.pyplot` with `GridSpec` layouts to produce the 8-panel evolution analysis chart and the gene importance bar chart. Matplotlib's polar axes are used for the best-ship radar chart.

**Animation** uses `matplotlib.animation.FuncAnimation`, which drives the battle replay. `FuncAnimation` calls a user-defined update function once per frame, mutating existing plot artists (lines, scatter points, patches) in place rather than redrawing from scratch — this is the standard pattern for performant Matplotlib animations.

**`to_jshtml()`** converts the `FuncAnimation` object into a self-contained HTML5 string with an embedded JavaScript player (play/pause, scrubber, speed control). Wrapping this in `IPython.display.HTML` renders it inline in the notebook output cell. This is the standard Jupyter pattern for shareable, kernel-independent animation playback.

### `matplotlib.patches`
Used to draw the HP bars overlaid above each ship in the battle animation. `FancyBboxPatch` objects are created once and mutated each frame (position, width, color) rather than recreated — a requirement for Matplotlib's `blit=True` optimization mode.

---

## Python Standard Library

### `dataclasses`
The `ShipDNA` class is implemented as a Python dataclass. The `@dataclass` decorator auto-generates `__init__`, `__repr__`, and other boilerplate, keeping the gene container clean and readable. The `field(default_factory=dict)` pattern is used to safely initialize the mutable genes dictionary.

### `random`
Python's built-in `random` module handles all stochastic elements of the genetic algorithm and physics: gene initialization, mutation offsets (`random.gauss`), crossover blending (`random.random`), tournament sampling (`random.sample`), and opponent selection (`random.choice`). A fixed seed (`random.seed(42)`) is set before evolution to make runs reproducible.

### `copy`
`copy.deepcopy` is used when storing the best-ever DNA each generation. Because `ShipDNA.genes` is a mutable dictionary, a shallow copy would share the same dictionary object — deepcopy ensures the snapshot is independent of future mutations.

### `math`
Covered above under scientific computing — handles all per-ship trigonometry and distance calculations.

### `typing`
Type hints (`List`, `Tuple`, `Dict`) are used throughout function signatures. This improves code readability and enables IDE autocompletion, particularly useful when working in JupyterLab with the LSP extension.

---

## Browser Visualizer

### Vanilla JavaScript (ES6+)
The standalone `battle_replay.html` file re-implements the full simulation physics engine in JavaScript — the same ship AI, projectile mechanics, missile guidance, and heat system — so battles can be replayed live in any browser with no Python runtime required.

The simulation runs entirely in the JavaScript main thread. `requestAnimationFrame` drives the render loop, and a configurable speed multiplier adjusts how many simulation ticks advance per animation frame.

### HTML5 Canvas
All rendering in the browser visualizer uses the Canvas 2D API. Ships, projectiles, laser flashes, engine glow, HP bars, and the star field are all drawn directly to a `<canvas>` element each frame using `CanvasRenderingContext2D` primitives (`fillRect`, `arc`, `beginPath`, `createRadialGradient`, etc.). Canvas was chosen over SVG for this use case because it handles a high volume of small, frequently-updated elements (projectiles) more efficiently than a retained-mode DOM-based approach.

### CSS Flexbox
The browser visualizer layout — sidebar, arena panel, controls bar — is structured with CSS Flexbox. No CSS framework or build toolchain is used; the entire visualizer is a single self-contained `.html` file.

---

## Data Flow Summary

```
CONFIG dict
    │
    ▼
ShipDNA.random() × population_size
    │
    ▼
run_generation() ──► evaluate_fitness() ──► run_battle() [×battles_per_ship]
    │                       │
    │                       └──► Projectile physics, Ship AI, heat model
    │
    ▼
Tournament selection + Blend crossover + Gaussian mutation
    │
    ▼
Next generation  [repeat × num_generations]
    │
    ▼
gen_log[]  ──► Matplotlib charts (FuncAnimation, GridSpec, polar axes)
    │
    ▼
run_battle(best_ever_dna, challenger, record_history=True)
    │
    ▼
FuncAnimation ──► to_jshtml() ──► IPython.display.HTML  [in notebook]
                                                         [battle_replay.html for browser]
```

---

## Dependency Summary

| Library | Version Tested | Role |
|---|---|---|
| Python | 3.10+ | Core language |
| NumPy | 2.2.6 | Numerical analysis, stats |
| Matplotlib | 3.10.8 | Charts, animation, radar plots |
| Jupyter | Latest | Notebook environment |
| IPython | (bundled with Jupyter) | `display`, `HTML`, `clear_output` |
| `math`, `random`, `copy`, `dataclasses`, `typing` | stdlib | Physics, GA, data structures |

No deep learning frameworks, no external simulation engines, no frontend build tools.

---

## Why This Stack

This combination — Python + NumPy + Matplotlib + Jupyter — is the standard data science toolkit for simulation, optimization, and exploratory analysis. It prioritizes transparency (every mechanism is readable Python), interactivity (notebook cells let you re-run any stage), and portability (no infrastructure dependencies beyond a Python environment). The vanilla JS browser visualizer adds a zero-dependency replay layer that works for anyone with a browser, regardless of whether they have Python installed.
