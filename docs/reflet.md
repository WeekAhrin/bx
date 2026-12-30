# Reflet Custom `bx` Fork

This branch (`reflet`) is the dedicated `bx` fork maintained for the [Reflet](https://github.com/reflet-cpp/reflet) 2D UI and vector graphics engine and [reflet-buildtools](https://github.com/reflet-cpp/reflet-buildtools). It replaces the former patch series in `forma/third_party/patches/bx/`.

## Upstream Base & Specialization

- **Upstream repository:** `https://github.com/bkaradzic/bx`
- **Base commit:** `c2be5e0797dcca980bbaa9cd78ad55b643108f6f`
- **Primary goal:** Reduce binary footprint and runtime allocator overhead for embedded/mobile and real-time 2D UI builds, plus a Windows thread-naming fix.

## Changes

| File | Change |
| --- | --- |
| `include/bx/config.h` | Adds `BX_CONFIG_HEAP_CRT_ONLY` (default `0`) and `BX_CONFIG_CALLSTACK_RESOLVE` (default `1`). |
| `src/heap.cpp` | When `BX_CONFIG_HEAP_CRT_ONLY=1`, compiles a lightweight aligned `CrtAllocator` wrapper and omits TLSF, `ThreadSpanAllocator`, `SharedSpanAllocator`, and `LargeAllocator`. |
| `src/debug.cpp` | When `BX_CONFIG_CALLSTACK_RESOLVE=0`, stubs out `bx::resolveCallstack` (omitting `addr2line`/`dladdr`/`ProcessReader`/`Scanner`/`FilePath` code). |
| `src/thread.cpp` | Fixes Windows `RaiseException(0x406d1388, ...)` argument count from `sizeof(tn)/4` to `sizeof(tn)/sizeof(ULONG_PTR)`. |

## Consuming This Fork

Pinned by [WeekAhrin/bgfx.cmake](https://github.com/WeekAhrin/bgfx.cmake) (branch `reflet`) and consumed with zero patches by `reflet` and `reflet-buildtools`.
