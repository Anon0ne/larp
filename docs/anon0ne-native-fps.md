# Native FPS on the RTX 5070 Ti Laptop GPU

These are native game-frame measurements from the development builds used to investigate frame pacing. The combined fork build starts from upstream `712074e`. It has no measured gameplay result yet.

## Hardware and settings

- Intel Core Ultra 9 275HX, GeForce RTX 5070 Ti Laptop GPU (12 GiB), 32 GiB system RAM, Windows 11, NVIDIA driver 621.47.
- Series S preset, 1920×1080 output, DLSS Balanced, a 60 FPS cap, frame generation off, and a 2048 MiB NVIDIA shader heap on each test executable.
- The two runs below used 60-second Tracy captures with fine zones on. FPS is calculated from successive title frame markers. The GPU telemetry came from NVIDIA driver counters sampled at roughly 350 ms intervals.

| Dec. 9–10 driving captures | Main `a5d03aa` | Main + lighting PR #2750 |
|---|---:|---:|
| Average native FPS | 27.13 | 20.80 |
| Median frame time | 40.30 ms | 46.23 ms |
| 95th percentile frame time | 57.64 ms | 67.77 ms |
| 99th percentile frame time | 64.49 ms | 80.65 ms |
| Longest frame interval | 430.93 ms | 198.46 ms |
| CPU bind calls per title frame | 4,673 | 7,781 |
| Samples with GPU software thermal slowdown | 158 / 184 | 127 / 187 |
| Median GPU graphics clock | 2,205 MHz | 2,295 MHz |
| Average GPU power | 61.94 W | 69.90 W |

The lighting run had about 67% more bind calls per frame. The workload and GPU conditions differed, so these runs do not establish a gain or regression from #2750. A separate lighting capture taken during a cutscene was excluded. The record for the 431 ms hitch includes a 337 ms fence wait and a 281 ms gap in recorded GPU work. Several mip workers were inside upload preparation for 570–603 ms around that hitch. [Hitch evidence on upstream #3571](https://github.com/larpcity/larp/pull/3571#issuecomment-7573532701)

## Fixes included in this branch

| Upstream PR | What the fork carries |
|---|---|
| [#3131](https://github.com/larpcity/larp/pull/3131) | Opt-in NVIDIA shader-heap setup for the selected runner. Existing profiles are protected, and the launcher checks the setting after setup. |
| [#3035](https://github.com/larpcity/larp/pull/3035) | Check retained mip textures once per title frame, including the inside-lock concurrency fix. |
| [#2930](https://github.com/larpcity/larp/pull/2930) | Separate Tracy zones for the mip-store lock wait, actual trim, and copy preparation. These zones coexist with #3035. |
| [#2891](https://github.com/larpcity/larp/pull/2891) | Record pending descriptor work as table entries are rebuilt. |
| [#2776](https://github.com/larpcity/larp/pull/2776) | Pack raw descriptor-list words into scratch buffers while preserving constant-buffer alignment. |
| [#2750](https://github.com/larpcity/larp/pull/2750) | Remove masks that preserve all 16 bits consumed by half-to-float conversion. |
| [#2652](https://github.com/larpcity/larp/pull/2652) | The base already merges watched heap ranges in the input allocation, including adjacent ranges. [Equivalent implementation](https://github.com/larpcity/larp/commit/fbe7875b64c1f621ea2286a218da71f1acf8c1a7) |
| [#1902](https://github.com/larpcity/larp/pull/1902) | Reuse frame-generation queue capacity and preserve the per-picture late and dropped counts. |
| [#1891](https://github.com/larpcity/larp/pull/1891) | Opt-in on-foot movement easing, bypassed for vehicle and flight controls. |
| [#1890](https://github.com/larpcity/larp/pull/1890) | Restore the mouse clip when Windows drops it. Keeps current upstream raw-input handling. |
| [#1889](https://github.com/larpcity/larp/pull/1889) | Release mouse buttons when Windows misses the up message. Uses the [#3527](https://github.com/larpcity/larp/pull/3527) successor with a generation check so a new click is preserved. |
| [#2117](https://github.com/larpcity/larp/pull/2117) | Skip descriptor snapshots on persistent table rebuilds while keeping #2891's pending-work bookkeeping. The original microbenchmark measured the snapshot loop. Gameplay impact is still open. |

The upstream base also includes the F9 slow-frame calculation [#1903](https://github.com/larpcity/larp/pull/1903), Tracy-compatible warm pipeline manifests [#2667](https://github.com/larpcity/larp/pull/2667), and PresentMon fallback hitch accounting [#2847](https://github.com/larpcity/larp/pull/2847).

The older [#1887](https://github.com/larpcity/larp/pull/1887) and [#2142](https://github.com/larpcity/larp/pull/2142) were multi-change integration snapshots. This branch uses the individual patches and their current equivalents listed above.

## Roadmap to native 60 FPS

1. **Establish a repeatable baseline.** Run main and lighting back to back from the same save and route, with warmed caches and fine Tracy zones off for both. For smaller shader changes, repeat a fixed-camera scene. Log clocks, temperature, power, and the number of binds so differences in scene load are visible.
2. **Reduce descriptor work.** Test [#3072](https://github.com/larpcity/larp/pull/3072) separately. Measure the bind path at similar draw counts and verify how much recording-thread time is actually saved on this laptop.
3. **Reduce lighting and phase 67 work.** The main trace recorded median GPU durations of 6.87 ms for lighting and 3.89 ms for phase 67. Profile individual shaders and pipeline stages before changing them. Check rendered output and measure the passes individually, since GPU zones can overlap.
4. **Remove streaming hitches.** Track the texture-upload allocation and exact fence behind the worst stalls. Test heap changes with the same route and compare p99, the longest frame, and memory use. [Upload-heap PR #3571](https://github.com/larpcity/larp/pull/3571)

The 27.13 FPS run averaged about 36.9 ms per title frame. Native 60 FPS requires 16.7 ms. At this baseline, saving 4 ms on the frame's critical path would add about 3.3 FPS. The immediate goal is to verify gains a few milliseconds at a time and submit each upstream fix on its own.
