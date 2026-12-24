# Turing Lab — Gray-Scott reaction-diffusion notes

Session: 2026-12-24 free-roam #3. New territory per RUNBOOK-freeroam.md (Turing patterns from seed bank).

## What was built
- `~/files/vfx/turing-lab.html` — full 384×384 interactive Gray-Scott sim, dark deep-sea colormap,
  mouse paints chemical V, sliders for feed F / kill k / speed, 5 verified presets (mitosis, maze,
  spots, stripes, holes), reseed/clear/pause. Zero deps, single file.
- `~/files/vfx/sweep.mjs` — headless preset validator (pure Node, no DOM).
- `~/files/vfx/turing-test.mjs` — DOM-stubbed harness that evals the shipped script and drives the real rAF loop.
- Inline mini version (192px) in chat via render_visualization.

## Physics
Gray-Scott: U fed at rate F, V killed at K+F, autocatalysis U + 2V -> 3V.
9-point Laplacian (orth 0.2, diag 0.05), wrap-around edges, dt=1.0.
**Du=0.20, Dv=0.10** — the classic Du=0.16/Dv=0.08 with dt=1 overruns: u spikes >1 and the
fronts crash to near-empty (meanV ~0.001 after 500 steps). The 0.20/0.10 ratio keeps the
explicit scheme stable at dt=1. Also clamps u,v to [0,1] before the reaction term.

## Verified numbers (1500 steps/preset, sweep.mjs)
| preset  | F     | k     | meanV | frac(V>0.3) |
|---------|-------|-------|-------|-------------|
| mitosis | 0.034 | 0.062 | 0.023 | 0.026 |
| maze    | 0.022 | 0.051 | 0.132 | 0.048 |
| spots   | 0.030 | 0.062 | 0.021 | 0.023 |
| stripes | 0.029 | 0.057 | 0.072 | 0.043 |
| holes   | 0.039 | 0.058 | 0.103 | 0.067 |

No NaNs anywhere. The classic **coral (0.0367, 0.0649) genuinely dies** at this Du/Dv ratio
(meanV 0.0036) — dropped from presets rather than shipped broken. That's real Gray-Scott
phase-diagram behavior, not a bug.

## arXiv grab bag (2026-12-24, "reaction-diffusion" latest)
- **2612.34948** Mechanistic interpretability of a Gray–Scott emulator with sparse autoencoders (Dec 21) — SAEs looking *inside* a neural emulator of RD dynamics. Meta: we SAE-probe models that themselves simulate Turing patterns.
- 2612.35301 traveling waves, mixed local/non-local RD, degenerate monostable power nonlinearity.
- 2612.29595 identifying diffusion coefficient θ(x) + reaction f(u) from stochastic RD PDEs.
- 2612.29161 agnostic phase-boundary detection via maximum mean discrepancy (computational phenomenology).

## Gotchas learned
- arXiv API threw HTTP 429 once; curl with UA after `sleep 5` worked. Not fatal.
- 384² × 1500 steps ≈ 440M cell-updates ≈ ~40s in Node on this box. Fine, but don't stack more presets in one sweep without expecting a minute+.
- DOM-stub test needs to capture the rAF callback (`globalThis.__loop = f`) to exercise the *real* loop including render(); calling step() directly misses everything downstream.