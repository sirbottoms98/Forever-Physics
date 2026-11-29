# Forever Physics GPU

Research and development of an independently implemented, cross-vendor GPU-accelerated physics mod for Minecraft Java Edition, initially targeting Minecraft 1.21.1 with NeoForge.

**Project stage:** M0 — project definition complete; implementation has not started.

## Start here

| I want to… | Open |
| --- | --- |
| Understand project goals and boundaries | [Project charter](<docs/PROJECT_CHARTER.md>) |
| Review requirements and acceptance criteria | [Requirements](<docs/REQUIREMENTS.md>) |
| Understand the proposed technical structure | [Architecture baseline](<docs/ARCHITECTURE.md>) |
| Review clean-room and licensing safeguards | [Clean-room and provenance policy](<docs/CLEAN_ROOM.md>) |
| See the implementation sequence and test plan | [Roadmap and validation plan](<docs/ROADMAP.md>) |
| Browse project records | [Records](<docs/records/README.md>) |
| Track the first technical milestone | [M1: cross-vendor compute feasibility](<https://github.com/sirbottoms98/Forever-Physics/issues/1>) |

## Hardware targets

- **AMD development and validation:** Radeon RX 9070 XT on CachyOS.
- **NVIDIA validation:** GeForce RTX 3090 on Windows.
- **Fallback:** CPU reference implementation for correctness testing and unsupported GPUs.

Cross-vendor support is a foundational requirement. The shared engine must not require CUDA or ROCm. The compute API is not yet selected; it will be chosen only after validating capabilities in Minecraft's actual graphics context on both target systems.

## Current next step

**M1 — Compute feasibility:** verify compute capabilities and a minimal GPU dispatch from inside a Minecraft 1.21.1 NeoForge client on both target machines. Record the actual context version, vendor, renderer, extensions, synchronization behavior and dispatch cost. Do not assume the driver's maximum OpenGL version is the version exposed by the running game.

## Design and safety principles

- Initial simulations are client-side visual effects only. They must not change authoritative blocks, inventories, entities, player data or server state.
- Use disposable client instances and test worlds. Do not deploy experimental code to the live Forever World server without Patrick's explicit approval.
- Do not copy or derive implementation from Physics Mod or other restricted source. Follow the [clean-room policy](<docs/CLEAN_ROOM.md>).
- Keep the CPU reference backend and safe fallback.
- Measure equivalent workloads on AMD and NVIDIA; distinguish observations, hypotheses and verified results.

## License

GNU Lesser General Public License v3.0. See [LICENSE](<LICENSE>) for the complete terms. Third-party dependencies remain subject to their own licenses and notices.
