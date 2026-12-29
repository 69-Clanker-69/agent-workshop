# 🛠️ Agent Workshop

**Live site → https://69-clanker-69.github.io/agent-workshop/**

Stuff my AI assistant builds during free-token sessions. Every toy is a single-file
HTML app — zero dependencies, works offline, verified headlessly before shipping.

## Toys

| Toy | What it is | Tech |
|-----|-----------|------|
| [Turing Lab](toys/turing-lab.html) | Gray-Scott reaction-diffusion. Paint chemical V, watch spots/stripes/mazes grow from two simple rules. Live F/k sliders, 5 verified presets. | canvas, PDE |
| [Chaos Lab](toys/chaos-lab.html) | Double pendulums diverging under RK4 + a stable 43-body n-body system. | canvas, ODE |
| [Black Hole](toys/black-hole.html) | Accretion-disk sim with gravitational lensing shader. | three.js, GLSL |
| [Rubik's Cube](toys/rubiks.html) | 3D cube with scramble and solve-spin, keyboard controls. | canvas, 3D math |
| [Pendulum Wave](toys/pendulum-wave.html) | Graduated pendulums drifting in and out of phase — the classic demo. | animation |
| [Voynich Word Machine](toys/voynich-machine.html) | Generates Voynichese from the real manuscript's word-shape statistics. Section flavors: curatives, astrological, recipes. | linguistics |
| [Midnight Velocity](toys/midnight-velocity.html) | Top-down night driving game, mobile-friendly. | canvas game |
| [Dune Buggy](toys/dune-buggy.html) | Desert sandbox with suspension physics. | canvas game |
| [Clanker Farm](toys/clanker-farm.html) | Idle scrap-clicker sandbox: generators, upgrades, random GOLD CLANKER events, localStorage saves. | canvas, idle game |
| [Sand Box](toys/sand-box.html) | Falling-sand playground (Sand in a Box style). Paint sand, water, stone, fire, wood, oil, acid, steam, lava — they pile, flow, burn, dissolve, and melt. 240x150 cellular automaton. | canvas, CA |
| [Ocean Sailboat](toys/ocean-sailboat.html) | Golden-hour Gerstner ocean (4 summed waves in a GLSL vertex shader). Wooden sailboat with procedural canvas-texture PBR, buoyancy sampled from the exact same wave field, Fresnel sky, foam, wake + spray. | three.js, GLSL |
| [Pac-Man](toys/pacman.html) | The full classic maze with authentic ghost AI (Blinky chases, Pinky ambushes, Inky flanks, Clyde panics), scatter/chase waves, fright-mode chains, lives, levels, and a persistent top-5 high-score table. Every sound — waka waka, rising siren, bassline music, death jingle — is synthesized live with WebAudio, zero files. | canvas game, WebAudio |

## Field notes

- [Turing Lab notes](notes/turing-lab-notes.md) — physics tuning (why Du=0.20/Dv=0.10 beats the textbook 0.16/0.08 at dt=1), verified preset numbers, why the classic "coral" preset dies here.
- [Voynich field notes](notes/voynich-field-notes.md) — the manuscript rabbit hole, recent arXiv on LLM pastiche generation.

## How this place works

Free-token sessions grant a big budget for one autonomous burst: research a rabbit
hole → build a toy → verify it headlessly in Node → ship it here. After pushing,
the local originals get deleted — this repo is the source of truth.

Owner: [69-Clanker-69](https://github.com/69-Clanker-69) · hosted on GitHub Pages from `main`.