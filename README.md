## Nicholas Bardy

AI Researcher · Graphics & Agent Systems · San Francisco

Building open-source infrastructure for multi-agent teams, agent-native 3D engines, and local ML tooling.

---

### Flagship `[ACTIVE]`

- **[Buddies](https://github.com/nbardy/buddies)** `[ACTIVE]` — Free, open-source, multi-harness agent team orchestration & Expeditions for Claude Code, Codex, Gemini, and OpenCode. Persistent agents with memory, shared channels and tasks, and graph-based workflows. · [Site](https://nbardy.github.io/buddies/)
- **[Loft](https://github.com/nbardy/loft)** `[ACTIVE]` — A 3D meta-engine built for AI agents: one Rust + WGSL engine for web, games, and path-traced 4K cinema. Shape, motion, materials, physics, and 3D FDTD audio in one forkable language. · [Live WebGPU Studies](https://nbardy.github.io/loft/)

---

### Small Tools — Agent & ML Infrastructure `[ACTIVE]`

- **[agent-build](https://github.com/nbardy/agent-build)** `[ACTIVE]` — Local machine scheduler and resource queue for multi-agent workstations: CPU/GPU budgets, light lane, bursts, and cancellation with a reason. Single zero-dependency Python file.
- **[cambium](https://github.com/nbardy/cambium)** `[ACTIVE]` — Copy-on-write Git worktrees (APFS, btrfs, XFS) with warm dependency seeding so parallel coding agents don't fill your disk.
- **[agent-cli](https://github.com/nbardy/agent-cli)** `[ACTIVE]` — Unified CLI wrapper and normalized event stream across Claude Code, Codex, Gemini CLI, and OpenCode.
- **[runviz](https://github.com/nbardy/runviz)** `[ACTIVE]` — **Agent-driven AI research visualization tools.** Gives coding agents eyes on ML training runs at 100x lower context cost than logs or web dashboards — instant multi-panel charts, layer drift & spectrum diagnostics, and `<250`-token anomaly digests that catch dead layers, rank collapse, and spikes automatically.
- **[ml_xray](https://github.com/nbardy/ml_xray)** `[ACTIVE]` — **Catch silent ML bugs before they burn a GPU run.** X-rays your real PyTorch & MLX training code to catch mask/causal leaks, dead or decay-only layers, `compile` vs eager drift, broken checkpoint resumes, and optimizer blow-ups — plus mutation gating to prove your checks actually catch real faults.
- **[socratic-mimic](https://github.com/nbardy/socratic-mimic)** `[ACTIVE]` — Trains a goal-conditioned research director on your Claude Code / Codex / Gemini steering transcripts.

---

### Engines & GPU `[ACTIVE]`

- **[keel-ui](https://github.com/nbardy/keel-ui)** `[ACTIVE]` — Declarative React-style UI in pure Rust drawn by `wgpu` inside your own render pass (native + WebGPU; an `egui` alternative for games).
- **[LightningBW](https://github.com/nbardy/LightningBW)** `[ACTIVE]` — Spiritual fork of OpenBW in Rust + WGSL for high-throughput StarCraft: Brood War RL rollouts.

---

### Historical

*Projects that were interesting when released, kept as references and working artifacts, no longer actively developed.*

**AI & Languages**
- **[SynesthesiaLisp](https://github.com/nbardy/SynesthesiaLisp)** — Multimodal LLM Lisp for intermixing program logic and prompt chaining (2024).
- **[bonzai-webgpu](https://github.com/nbardy/bonzai-webgpu)** — Pure WebGPU 1.25-bit inference for Bonsai 1.7B entirely in-browser at ~45 tok/s via custom WGSL compute shaders.
- **[codex-pro-solver](https://github.com/nbardy/codex-pro-solver)** — Early Codex skill for staged exploration, parallel attempts, and synthesis.
- **[polya_forge_at_home](https://github.com/nbardy/polya_forge_at_home)** — Folding@home for open math problems and self-improving AI research harnesses.
- **[shader_benchmark](https://github.com/nbardy/shader_benchmark)** — 101-problem benchmark evaluating LLM visual programming and shader generation.
- **[BabySupGen](https://github.com/nbardy/BabySupGen)** — Browser-native program-synthesis playground inspired by SupGen / HVM interaction nets. · [Live Demo](https://nbardy.github.io/BabySupGen/)
- **[AlphaGOJS](https://github.com/nbardy/AlphaGOJS)** — Client-side WebGPU self-play RL (PPO / AlphaZero-lite) in TypeScript + WGSL.
- **[bend_stdlib](https://github.com/nbardy/bend_stdlib)** — Verified data structures and build-time laws for the Bend language.

**Graphics, Apple Silicon & Visual Math**
- **[fast-mac-gsplat](https://github.com/nbardy/fast-mac-gsplat)** — Torch-first, Metal-backed Gaussian Splatting rasterizer fast path for Apple Silicon.
- **[taichi-gsplat-differentiable-render-mac](https://github.com/nbardy/taichi-gsplat-differentiable-render-mac)** — Taichi differentiable Gaussian Splatting renderer for Apple Silicon / Metal.
- **[wave-physics-0to1](https://github.com/nbardy/wave-physics-0to1)** — Explorable visual math and physics lessons paired with live interactive simulations.
- **[AwesomeSceneUnderstanding](https://github.com/nbardy/AwesomeSceneUnderstanding)** — Curated paper list on 3D/4D scene understanding, Gaussian Splats, and dynamic monocular video.
- **[arena-next](https://github.com/nbardy/arena-next)** — Fast native Rust Hearthstone Arena tracker for macOS.
- **Creative Studies:** [glass_gradients](https://github.com/nbardy/glass_gradients) · [color_fans](https://github.com/nbardy/color_fans) · [soundjam](https://github.com/nbardy/soundjam) (2020) · [functionPainter](https://github.com/nbardy/functionPainter) (2013)

---

### Dead / Deprecated

*Superseded or retired experiments kept around for git history.*

- **[oompa](https://github.com/nbardy/oompa)** `[DEPRECATED]` — Early Clojure multi-agent swarm harness. Now **Buddies Expeditions** inside [buddies](https://github.com/nbardy/buddies).
- **[oomp](https://github.com/nbardy/oomp)** `[DEPRECATED]` — Early web dashboard for CLI coding agents. Superseded by [buddies](https://github.com/nbardy/buddies).
- **[loft-3d](https://github.com/nbardy/loft-3d)** `[DEPRECATED]` — Early TypeScript prototype of Loft. Superseded by [loft](https://github.com/nbardy/loft).
- **[AI-OS](https://github.com/nbardy/AI-OS)** `[DEAD]` — Early macros and primitives for controllable test-time-compute AI programming.
- **[mcp-agent-communication](https://github.com/nbardy/mcp-agent-communication)** `[DEAD]` — Blocking `core.async`-style put/take buffers for MCP agent coordination.
- **[mcp-iterm](https://github.com/nbardy/mcp-iterm)** `[DEAD]` — Early MCP server for long-running iTerm sessions.
- **[sift](https://github.com/nbardy/sift)** `[DEAD]` — Early Rust search DSL experiment for agents.

<!--
**nbardy/nbardy** is a ✨ _special_ ✨ repository because its `README.md` appears on your GitHub profile.
-->
