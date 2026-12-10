# Riverline HU Solver — Offline heads-up poker solver for Windows

Riverline is a Windows x64 study workbench for **heads-up no-limit Texas Hold’em (HU NLHE)**. Build a postflop action tree, solve it locally on the CPU, inspect hand-level action frequencies, equity and EV, and save the result for later. A virtual-chip practice table lets you send the postflop action from a completed hand into a study.

**Public download status:** no executable is available yet. Check [GitHub Releases](https://github.com/tyRant-yun/riverline-releases/releases) for a public build, its SHA-256 checksum and matching source instructions when it is ready.

[Official English site](https://tyrant-yun.github.io/riverline-releases/en/) · [Chinese README](README.md) · [First river study](docs/quick-start.md#english-quick-start) · [Report an issue](https://github.com/tyRant-yun/riverline-releases/issues/new/choose)

## Your first solve

Use the starter river template if available, or follow the [manual example](docs/quick-start.md#english-quick-start). The board, stack, ranges and one half-pot bet are enough to reproduce the study without a strategy database. After preflight, solve; select the 1 bb bet to inspect the IP response. Save the study if you want to reopen the native result without solving again.

![Example local HU poker solver study with action tree, strategy matrix and per-combination values](assets/riverline-guided-river.png)

The first candidate is CPU-first and does not require CUDA, a separate Node.js or Python installation, or an account. It does not ship multiway solving, third-party charts or paid ranges. More details are in the [Windows installation and troubleshooting guide](docs/windows-installation.md) and [solver repository](https://github.com/tyRant-yun/riverline-solver).
