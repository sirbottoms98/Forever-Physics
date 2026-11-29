# Architecture Baseline

**Status:** Proposed architecture. The compute API and physics solver are intentionally undecided.

## Design principle

Separate Minecraft integration, simulation rules, compute backends and rendering. The same scenario and data contract must be usable by the CPU reference implementation and each GPU backend.

## Logical components

1. **NeoForge client adapter** — lifecycle, configuration, client events, chunk-change notifications and bounded world snapshots.
2. **Simulation core** — object state, forces, time stepping, spatial partitioning contracts and validation rules. It must not depend on CUDA, ROCm or a vendor-specific engine.
3. **Backend interface** — capability detection, buffer lifecycle, dispatch, synchronization and error reporting.
4. **CPU reference backend** — simple, testable implementation used for fallback and correctness comparison.
5. **GPU compute backend(s)** — portable compute implementation(s), selected only when required capabilities are actually available.
6. **Render adapter** — consumes simulation output without forcing a full GPU-to-CPU readback each frame.

## Data ownership

- Minecraft remains authoritative for world blocks, entities, inventories and player state.
- The client adapter supplies bounded, read-only snapshots of static terrain/collision information.
- The simulation owns transient cosmetic object state.
- GPU buffers own the high-frequency state for GPU-backed simulations.
- CPU readback is limited to explicit boundaries where gameplay/client integration requires it; the initial cosmetic milestone should avoid per-frame full-state readback.

## Compute API feasibility

**OpenGL compute is a candidate, not yet an approved decision.** Minecraft 1.21.1 uses an existing OpenGL context; the existence of an OpenGL 4.3-capable driver does not prove that the context exposed by the running game provides compute shaders or shader storage buffers.

The first technical spike must query the live context on both target machines:

- OpenGL version, vendor and renderer strings.
- Availability of compute-shader and shader-storage-buffer functionality, including relevant extensions.
- Successful compilation and dispatch of a minimal compute shader.
- Correct synchronization and data visibility to the rendering path.
- Behavior when the capability is absent.

If the live context cannot provide a suitable portable compute path, compare alternatives such as a separately managed Vulkan compute device and the cost/complexity of sharing data with Minecraft's renderer. Do not choose an API based only on theoretical driver support.

## GPU simulation pipeline (candidate)

1. Receive bounded object creation/update events.
2. Upload changed object and terrain data, not the complete world every frame.
3. Dispatch integration and other independent per-object work.
4. Perform bounded broad-phase collision candidate generation.
5. Add narrow-phase collision and constraints only after the basic path is validated.
6. Expose GPU-resident results to the renderer.
7. Use explicit synchronization and minimal readback.

The order and algorithms remain subject to benchmarking. A GPU path that spends more time dispatching, synchronizing or transferring data than it saves is not a successful implementation.

## Initial workload boundaries

**First:** independent cosmetic particles and simple debris with bounded lifetimes.

**Later:** static voxel-terrain collision, block fragments and interacting rigid bodies.

**Deferred:** cloth, deformable bodies, complex constraints, authoritative multiplayer physics and any feature requiring world mutation.

## Backend policy

- Shared behavior and data contracts remain vendor-neutral.
- Do not require CUDA or ROCm for the core implementation.
- Query device limits and capabilities; never assume subgroup width, workgroup limits or memory behavior.
- Provide CPU fallback and safe recovery after GPU initialization/dispatch failure.
- Hardware-specific optimizations may be added behind backend interfaces only when measured and tested on both vendors.

## Main risks

| Risk | Mitigation |
| --- | --- |
| Minecraft's context does not expose compute functionality | Prove capability in a real client before committing to an API. |
| CPU/GPU transfer overhead erases gains | Keep transient state GPU-resident and measure end-to-end cost. |
| CPU remains the bottleneck in world/event integration | Profile the Java and native boundary; keep the first workload independent and bounded. |
| Vendor driver differences | Continuous validation on RX 9070 XT and RTX 3090. |
| Shader/render pipeline conflicts | Keep simulation backend separate from rendering and test with the target Sodium setup. |
| GPU device loss or unsupported hardware | CPU fallback and graceful disablement. |
| Licensing/provenance contamination | Follow the clean-room policy and review every dependency. |

## Decision gate

No production backend is selected until the feasibility spike passes on both target GPUs or documents a justified portable fallback plan.
