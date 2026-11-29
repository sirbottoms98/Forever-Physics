# Roadmap and Validation Plan

**Current stage:** M0 — project definition complete; implementation has not started.

## M1 — Compute feasibility spike

**Purpose:** Verify a portable compute path in the actual Minecraft 1.21.1 NeoForge client.

Tasks:
- Record OS, GPU, driver, Java, NeoForge, graphics-context version/vendor/renderer.
- Query compute-shader and shader-storage-buffer capabilities from the live context.
- Compile and dispatch a minimal compute workload.
- Verify synchronization and data visibility without stalling the render loop.
- Repeat on RX 9070 XT / CachyOS and RTX 3090 / Windows.
- If the first candidate is unavailable or unsuitable, compare alternative portable backends before choosing.

Exit criteria:
- A written capability report for each target system.
- A reproducible minimal dispatch on both systems, or a documented backend decision and fallback plan.
- No code path assumes unsupported capabilities.

## M2 — CPU reference simulation

Implement a small, independent CPU simulation for deterministic particles and simple debris.

Exit criteria:
- Unit tests cover integration, lifetime, bounds and reset behavior.
- Reproducible scenarios and fixed seeds.
- Baseline CPU timing and object-count scaling recorded.

## M3 — First GPU workload

Port the same bounded workload to the selected GPU backend.

Exit criteria:
- CPU/GPU output agrees within documented numerical tolerances.
- Dispatch, synchronization, transfer and simulation times are measured separately.
- GPU path demonstrates an end-to-end benefit at a defined workload size on both target GPUs.
- CPU fallback continues to pass.

## M4 — NeoForge client integration

Add lifecycle, settings, bounded object events and render integration.

Exit criteria:
- Client loads and shuts down cleanly.
- Unsupported GPU paths fall back safely.
- No authoritative world-state changes.
- Tests pass with shaders disabled and with the target Sodium configuration.

## M5 — Static terrain collision and block debris

Introduce read-only terrain snapshots and collision with static voxel geometry.

Exit criteria:
- Collision test scenes pass on CPU and GPU.
- Chunk changes invalidate/update bounded collision data correctly.
- No block changes, inventory changes or server writes occur.

## M6 — Advanced simulation evaluation

Evaluate interacting rigid bodies, constraints, cloth or vegetation only after profiling demonstrates a useful need and a viable design.

## Benchmark protocol

For each comparable run, record:

- Exact commit/build, Minecraft and NeoForge versions, mod list and configuration.
- GPU model, driver, OS, Java runtime and compute backend.
- Workload, object count, duration, fixed seed and warm-up method.
- Simulation time per step, CPU main-thread time, GPU time, dispatch/synchronization time and data-transfer time.
- Average FPS, 1% lows or frame-time percentiles, GPU utilization/clock, CPU thread utilization, memory use and active-object count.
- Correctness result and any visual or stability defect.

Use the same initial conditions and scenario for CPU/GPU and AMD/NVIDIA comparisons. Do not compare runs where multiple variables changed.

## Test safety

Run in disposable client instances and test worlds. Initial milestones are cosmetic and client-side. Never connect an experimental build to the live Forever World server or deploy it there without Patrick's explicit approval.
