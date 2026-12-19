# S10 build and simulation measurements

**[Latest results for 5732798](5732798/README.md)** — All nine paired x86 comparisons met both time limits. Hardware verification is pending.

## Original four comparisons for 0c94d97

[Source and tests](https://github.com/shubhambitw02/sdk_deploy/tree/0c94d977c816145d40d1d99a67af0eff275f25f0) · [DEEP Robotics task 2](https://developer.deeprobotics.cn/community/t/2-10-000-s10-sdk/337)

Both six-job runs with the original built first passed both local thresholds. The six-job and eight-job runs with the candidate built first missed the clean threshold. All four gain edits passed. Build order, OS file caches and host load were not isolated from one another. The local clean speedup is variable. A controlled same-robot comparison is still needed.

| Jobs and log | First build | Clean, original → candidate (s) | Ratio | Gains, original → candidate (s) | Ratio |
|---|---|---|---|---|---|
| [8 jobs](fcdfd81a62494e5193e6e2255e4c4084/pair.log) | candidate | 74.121 → 19.211 | 25.918% miss | 44.537 → 2.198 | 4.935% pass |
| [6 jobs](843219da748647f393ce02992659b83f/pair.log) | original | 81.374 → 13.664 | 16.792% pass | 49.923 → 1.234 | 2.472% pass |
| [6 jobs](9a9191e0234347929f3118ea187a014a/pair.log) | candidate | 64.028 → 18.052 | 28.194% miss | 40.525 → 1.199 | 2.959% pass |
| [6 jobs](70c6e7e2b93542cf93b33102726c8c60/pair.log) | original | 60.317 → 11.138 | 18.466% pass | 40.701 → 1.166 | 2.865% pass |

Host was a Core i5-9600KF with Docker Desktop and WSL2. Each pair used one offline x86_64 container with six CPU equivalents, 10 GiB memory limit, Ubuntu 22.04, ROS 2 Humble, GCC 11.4, CMake 3.22.1, GNU Make and disabled ccache. The eight-job run also used six CPUs. Full commands include configuration, generation, compile, link and installation. Source extraction and the test edit are outside timing. Background load was uncontrolled and filesystem caches were not flushed.

Each scenario starts with an equivalent source tree. Clean builds begin without prior build outputs. Incremental builds retain their own build trees and edit only the first kp and kd per leg from 80 and 2 to 81 and 2.25. Each pair is evaluated independently using the unrounded 20% and 10% limits. No timings are pooled across pairs.

See the [reproduction instructions](https://github.com/shubhambitw02/sdk_deploy/tree/0c94d977c816145d40d1d99a67af0eff275f25f0/tools/s10_benchmark) for both command lines, Docker setup and the simulation procedure. The [source changes](https://github.com/shubhambitw02/sdk_deploy/commit/cc1f8a02cb2e15c4efd03ab955eca3d53b1274bf) are based on [aebe93a](https://github.com/DeepRoboticsLab/sdk_deploy/commit/aebe93a7db39ecfec01af40ba269b8456b733d94). The follow-up commit adds the checks only. Each pair.log starts with the SHA-256 of the same source patch.

Each run directory contains the measured wall times, command lines, object lists and incremental build logs. The ROS checks include generated-file hashes, installed headers, symbol-name inventories, dependency lists and bidirectional decoding for 22 samples. Full inventories are generated locally by the harness. All measurements are x86 simulation results. Real hardware, native ARM builds, control latency and physical behavior need separate validation.

[Edited-gain policy comparison](fcdfd81a62494e5193e6e2255e4c4084/policy.log) · [Input modes](fcdfd81a62494e5193e6e2255e4c4084/modes.log) · [Active stop](fcdfd81a62494e5193e6e2255e4c4084/active-edited.log) · [Restored defaults](fcdfd81a62494e5193e6e2255e4c4084/default.log) · [Packet test](fcdfd81a62494e5193e6e2255e4c4084/frames.log) · [Worker failure](fcdfd81a62494e5193e6e2255e4c4084/worker.log) · [Incremental invalidation](fcdfd81a62494e5193e6e2255e4c4084/cache-check.log)

The first three pairs used a local PowerShell wrapper with a saved patch. The last pair used the repository wrapper, which derives the same patch from Git. Timing and functional checks are separate. The eight-job run and the [last six-job run](70c6e7e2b93542cf93b33102726c8c60/modes.log) exercised the controller with mode-specific rebuilds. The six-job measurements produced the same original and candidate executable hashes before and after the gain edit. This comparison covers the four measured binaries in each pair, excluding the separate mode-specific builds.
