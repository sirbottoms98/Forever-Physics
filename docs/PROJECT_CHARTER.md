# Forever Physics GPU — Project Charter

## Purpose

Develop an independently implemented, cross-vendor GPU-assisted physics mod for Minecraft Java Edition. The first target is Minecraft 1.21.1 with NeoForge.

The project is motivated by the CPU cost of visual physics workloads in a heavily modded Minecraft client. The goal is to investigate whether suitable simulation work can be moved to GPU compute while preserving compatibility, visual quality and a CPU fallback.

## Mission

Build a maintainable physics system whose shared simulation design supports AMD and NVIDIA hardware without requiring vendor-specific compute APIs. Prove the approach with measured workloads before expanding its feature set.

## Initial scope

1. A standalone NeoForge client mod and isolated simulation core.
2. A CPU reference backend used for correctness checks and fallback.
3. A vendor-neutral GPU compute abstraction.
4. GPU simulation for bounded particle and debris workloads.
5. A path toward static-world collision and more advanced rigid-body behavior.
6. Repeatable benchmarks on the RX 9070 XT and RTX 3090.

## Non-goals for the first milestones

- Recreating every feature of an existing commercial or proprietary physics mod.
- Server-authoritative destruction or changes to world blocks.
- Reproducing another mod's source, shaders, assets, configuration schema or internal behavior.
- Committing to CUDA, ROCm, PhysX, Jolt, OpenGL or Vulkan before the feasibility and dependency reviews.
- Claiming a performance improvement before controlled measurements.

## Foundational constraints

- **Cross-vendor:** AMD and NVIDIA support are architectural requirements from the beginning.
- **No mandatory vendor SDK:** The core must not require CUDA or ROCm.
- **CPU fallback:** Unsupported hardware and failed GPU initialization must degrade safely.
- **Client-side first:** Initial physics are cosmetic and cannot mutate authoritative world state.
- **Clean-room development:** Use original specifications and independently written code. See the provenance policy.
- **Evidence-led:** Benchmark the CPU reference and GPU backend using equivalent workloads.
- **Mod compatibility:** Avoid unnecessary coupling to a particular shader pack or renderer; validate against the target NeoForge/Sodium environment.
- **World safety:** All integration and performance testing uses disposable instances/worlds. Never modify or redeploy the live Forever World server without explicit approval.

## Success criteria

The project is successful when:

1. The same simulation contract runs through CPU and GPU backends.
2. Both target GPUs pass functional and stability tests.
3. The GPU path demonstrates a measurable benefit for at least one representative workload after accounting for dispatch and synchronization overhead.
4. The CPU fallback remains correct and usable.
5. Physics simulation cannot change server-authoritative world state.
6. Dependencies, licenses, generated code and source provenance are recorded.

Quantitative performance targets are **not yet set**. Establish a baseline before selecting thresholds.

## Roles and working method

Patrick is the project lead and makes architecture, scope and acceptance decisions. AI tools may help with research, explanation, implementation and repetitive work, but must not silently make design decisions or introduce unreviewed dependencies.

Preferred workflow: observation → hypothesis → test → result → decision.
