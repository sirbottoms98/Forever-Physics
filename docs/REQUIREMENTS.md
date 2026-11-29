# Requirements and Acceptance Criteria

**Status:** Initial requirements baseline; technical feasibility remains unverified.

## Functional requirements

| ID | Requirement | Acceptance evidence |
| --- | --- | --- |
| FPG-REQ-001 | Target Minecraft Java 1.21.1 and NeoForge 21.1.x for the first implementation. | Client loads the mod in a clean target instance. |
| FPG-REQ-002 | Provide a shared simulation contract independent of the compute backend. | Identical scenario can run through CPU and GPU backends. |
| FPG-REQ-003 | Provide a CPU reference backend. | Correctness tests pass without GPU compute support. |
| FPG-REQ-004 | Provide a vendor-neutral GPU backend usable on AMD and NVIDIA. | Target hardware tests pass without CUDA- or ROCm-only requirements. |
| FPG-REQ-005 | Detect compute capabilities at runtime and select a supported backend safely. | Unsupported or incomplete capability detection selects CPU fallback without crashing. |
| FPG-REQ-006 | Keep GPU-resident simulation data resident where practical. | Profiling shows transfers are bounded and documented; no avoidable full-state readback every frame. |
| FPG-REQ-007 | Begin with cosmetic client-side particles and debris. | Simulated effects do not alter server-authoritative world state. |
| FPG-REQ-008 | Support collision against a bounded snapshot of static Minecraft terrain in a later milestone. | Collision tests pass against sampled voxel geometry without modifying blocks. |
| FPG-REQ-009 | Expose safe controls for enabling GPU simulation, selecting fallback and bounding simulation load. | Settings persist and unsupported combinations fail safely. |

## Cross-vendor requirements

| ID | Requirement | Acceptance evidence |
| --- | --- | --- |
| FPG-REQ-010 | AMD Radeon RX 9070 XT is a first-class development and validation target. | GPU backend test report on CachyOS, including driver and runtime versions. |
| FPG-REQ-011 | NVIDIA GeForce RTX 3090 is a first-class validation target. | GPU backend test report on Windows, including driver and runtime versions. |
| FPG-REQ-012 | Shared algorithms and data contracts must not assume a vendor-specific wave size, subgroup width, memory layout or scheduling behavior. | Code review plus tests on both vendors. |
| FPG-REQ-013 | Device limits, extensions and compute capabilities must be queried rather than assumed. | Capability report and negative-path tests. |

## Performance and correctness requirements

| ID | Requirement | Acceptance evidence |
| --- | --- | --- |
| FPG-REQ-014 | Compare CPU and GPU backends with equivalent initial conditions and workloads. | Reproducible benchmark scenarios and recorded seeds/input data. |
| FPG-REQ-015 | Measure simulation time separately from total frame time. | CPU timing and GPU timestamp/query results where supported. |
| FPG-REQ-016 | Record average FPS, 1% lows or frame-time percentiles, CPU main-thread time, GPU time, memory use and object counts. | Benchmark report for each target GPU. |
| FPG-REQ-017 | Validate numerical behavior against the CPU reference within documented tolerances. | Automated deterministic or tolerance-based test suite. |
| FPG-REQ-018 | Bound active objects, memory use and per-frame simulation work. | Stress tests establish safe limits and behavior at saturation. |

## Safety and compatibility requirements

| ID | Requirement | Acceptance evidence |
| --- | --- | --- |
| FPG-REQ-019 | Initial implementation must not write blocks, inventories, player data or other authoritative world state. | Code review and multiplayer/disposable-world test. |
| FPG-REQ-020 | No required CUDA or ROCm runtime. | Clean launch and GPU tests on both target vendors without those vendor compute stacks as mandatory dependencies. |
| FPG-REQ-021 | Rendering integration must not assume a particular shader pack. | Tests with shaders disabled and with the selected Sodium-based client setup. |
| FPG-REQ-022 | All third-party libraries and generated contributions must have reviewed provenance and compatible terms. | Dependency and provenance register maintained before release. |

## Deferred decisions

- Compute API and minimum capability requirements.
- Whether the first GPU backend uses OpenGL compute, Vulkan compute, or another portable option.
- Physics solver and collision algorithm.
- Public code license.
- Minimum GPU tier and supported operating systems beyond the two initial test systems.
- Quantitative performance targets.

These decisions require evidence from the feasibility and profiling milestones.
