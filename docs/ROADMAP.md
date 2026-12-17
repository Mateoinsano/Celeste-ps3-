# Roadmap

## Milestone 1 — toolchain validation
- [ ] Run GitHub Actions with the PS3DEV SDK.
- [ ] Build RSXKit and its demo.
- [ ] Preserve build logs and generated artifacts.
- [ ] Install and test the demo on a real PS3 with HEN.

## Milestone 2 — hardware bring-up
- [ ] Confirm video output and resolution handling.
- [ ] Confirm DualShock input.
- [ ] Measure frame pacing and VSync behavior.
- [ ] Evaluate audio output and an audio backend.
- [ ] Add clean shutdown and useful logging.

## Milestone 3 — native 2D foundation
- [ ] Sprite/texture loading.
- [ ] Camera and coordinate system.
- [ ] Fixed-step game update and collision primitives.
- [ ] Input mapping.
- [ ] Audio abstraction.

## Milestone 4 — Celeste feasibility
- [ ] Document the supplied game's managed runtime and native dependencies.
- [ ] Assess whether a usable Mono runtime can run on PS3/HEN.
- [ ] If not, estimate the scope of a native engine/runtime adaptation.
- [ ] Test a small original sample scene before integrating proprietary game data.

## Release criteria
Do not call this a playable port until the game boots and actual gameplay has been verified on physical PS3 hardware.
