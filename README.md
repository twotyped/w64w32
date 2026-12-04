# wave64-wave32 (w64w32/WaVeWarp)
A C++ **wave64-to-warp32** lowering and translation library (named **WaVeWarp/WVM**, or **w64w32**) for 32-lane SIMT targets, shader compilers, and GPU emulation.

## Overview
**WaVeWarp** translates 64-lane wavefront semantics (e.g., AMD GCN/RDNA `EXEC`/`VCC` bitmasks) onto 32-lane SIMT execution models (e.g., NVIDIA warps). Rather than acting as an opaque runtime hook, It operates as a modular lowering pass over an explicit intermediate representation, allowing shader lifters, emulators, and custom GPU models to control register budgets, lowering modes, and synchronization trade-offs per kernel.
