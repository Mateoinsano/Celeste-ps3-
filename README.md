# Celeste for PS3 — research and porting project

An experimental homebrew research project exploring the feasibility of bringing the 2018 game **Celeste** to PlayStation 3.

> **Status:** early bring-up. This repository does not contain a playable Celeste port or a ready-to-install Celeste PKG.

## First milestone

Build the upstream RSXKit PS3 demo in GitHub Actions. This validates the PSL1GHT/PS3DEV toolchain and produces a test PKG. It does **not** yet run Celeste.

## Planned stages

1. Build a reproducible PS3 toolchain in CI.
2. Build and test RSXKit's demo on real PS3 hardware.
3. Develop a native 2D runtime foundation: rendering, controller input, timing, audio, and logging.
4. Investigate the original Celeste C#/Monocle/FNA runtime and content compatibility.
5. Attempt integration only after the native foundation is proven.

## Legal and repository hygiene

Do not commit commercial game files, extracted proprietary assets, firmware, console keys, or proprietary libraries. Keep any game data outside this repository and use only data you are legally entitled to use.

## Current CI output

The workflow builds the upstream RSXKit demo and uploads its generated files as a GitHub Actions artifact. The first successful build is a toolchain milestone, not proof that Celeste itself is compatible.
