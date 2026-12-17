# Technical notes

## Target
The target is the 2018 commercial game Celeste, not Celeste Classic or the PICO-8 version.

## Existing PC build
The examined Linux distribution uses a managed C# stack involving Monocle/FNA and Linux-native libraries. Linux binaries and shared libraries cannot simply be copied to PS3.

## Candidate native foundation
[PSL1GHT](https://github.com/ps3dev/PSL1GHT) is an open-source PS3 homebrew SDK/toolchain.

[RSXKit](https://github.com/ricowp81/rsxkit) is a candidate graphics layer built for PSL1GHT. Its demo exercises video output, drawing, UI text, and controller input. It is a candidate to validate, not yet integrated into this repository or verified by this project.

## Runtime risk
Historical Mono support for PowerPC does not establish that a current, usable, HEN-compatible PS3 runtime exists. FNA support on other consoles does not imply PS3 support. This remains a major feasibility question.

## First hardware test
1. Build the upstream RSXKit demo.
2. Install its test PKG on the PS3.
3. Verify image output and controller response.
4. Record firmware/HEN version, display mode, behavior, and logs.
5. Only then decide the next engine step.

## Keep proprietary material out
Do not add commercial game binaries, extracted game assets, proprietary libraries, console firmware, or keys to this repository.
