# lqg-macroscopic-coherence

Research code in two parts:

1. **Warp-metric energy-condition checks** (`src/phase_d/warp_eval/`). These compute averaged null energy (ANEC) and quantum-inequality (QI) quantities for a set of warp-drive metric classes, and report how often and by how much those tested configurations violate the conditions.
2. **Loop-quantum-gravity coherence studies** (`src/01_*` to `src/08_*`, with demos in `examples/`). These model effective polymer couplings, spin-network dynamics, resonance and coupling-engineering questions, and topology effects.

## What the first part does and does not show

The repo's earlier README described its results as a "definitive" or "rigorous proof" that faster-than-light travel is impossible in GR + QFT. That wording overstates the work. What the code supports is narrower:

- It tests a finite set of warp-metric ansätze (Alcubierre, Natário, Van den Broeck, pulsed profiles, and an f(R) variant). For each, it computes energy-condition quantities on a numerical grid.
- For the configurations tested, the author reports ANEC or QI violations. Those counts depend on the grid, the metric parameters and the QI sampling-time convention (τ₀).
- The tests do not cover all metrics. A general no-go theorem would need a proof that every FTL trajectory in asymptotically flat spacetime violates ANEC or QI. The repo does not contain that proof.
- The analysis has not been peer-reviewed.

The conclusion the author draws from these checks (that the tested classes all violate the conditions) is a claim to assess against the code and the literature. It is not settled by this repo.

## What the second part does and does not show

The coherence studies are exploratory models. The author's own open questions, recorded in the old README and still open, are:

- Q1: the reduction factor f_eff, which needs a first-principles coarse-graining derivation.
- Q2: whether macroscopic coherence of quantum geometry is possible at all. No mechanism is identified, and spin-network states decohere quickly in the models.
- Q3: which matter fields couple strongly to polymer-modified geometry. No experimental data exists.
- Q4: whether resonances or phase transitions occur in spin-network phase space.
- Q5: which parameter regime gives the lowest energy per unit curvature.

Enhancement factors reported in the repo's docs, such as topology-dependent coupling boosts, are outputs of these models. The author also reports an observability gap of many orders of magnitude between the modelled geometric scale and matter scales. Treat both as model results.

## Layout

| Area | Location |
|---|---|
| Warp-metric ANEC/QI code | `src/phase_d/warp_eval/` (metrics in `metrics/`, energy conditions in `energy_conditions.py`, geodesics in `geodesics*.py`) |
| Warp-metric runners | `src/phase_d/warp_eval/run_multimetric_anec.py`, `run_qi_pulse_optimization.py`, `run_phase_a_complete.py` |
| Coherence studies | `src/01_effective_coupling/` to `src/08_floquet_instability/` |
| Demos | `examples/demo_*.py` (for example `demo_coarse_graining.py`, `demo_resonance_search.py`, `demo_topology_comparison.py`) |
| Tests | `tests/` |
| Docs | `docs/` (the summaries and implementation notes; many are historical status reports) |

## Setup

```bash
pip install numpy scipy matplotlib sympy
mkdir -p outputs
```

## Running

```bash
# Warp-metric ANEC comparison across the tested metrics
python src/phase_d/warp_eval/run_multimetric_anec.py

# Effective-coupling and coarse-graining demo
python examples/demo_coarse_graining.py

# Resonance search demo
python examples/demo_resonance_search.py
```

## Licence

See [LICENSE](LICENSE).
