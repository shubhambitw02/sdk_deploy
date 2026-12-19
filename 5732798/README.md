# S10 build measurements for 5732798

[PR #26](https://github.com/DeepRoboticsLab/sdk_deploy/pull/26) · [Build and simulation instructions](https://github.com/shubhambitw02/sdk_deploy/tree/573279867b6f91eb366219df1e80502fe1b09c96/tools/s10_benchmark) · [Score for each pair](series.log) · [Earlier four comparisons](../README.md)

I ran nine new comparisons after two candidate-first clean builds missed the target in the [original submission](https://github.com/shubhambitw02/sdk_deploy/tree/019c6e971571c7566cdb4d562d00adac5849765f). An intermediate revision, 7b0fd7b, passed six of nine clean builds. The table below includes all nine comparisons for the final SDK patch. All passed the 20% clean and 10% incremental limits on x86. Each percentage is elapsed time divided by that row's original time. The decisions use integer nanoseconds.

| Pair | Built first | Clean, original → updated (s) | % of original | Edit, original → updated (s) | % of original |
|---|---|---|---|---|---|
| [1](affb238850994f2c9d207ec790917844/pair.log) | candidate | 56.771 → 10.072 | 17.741% | 39.402 → 0.607 | 1.540% |
| [2](ae4af371f75a4b5da2ba9d39973cd769/pair.log) | original | 55.774 → 10.254 | 18.384% | 38.650 → 0.599 | 1.550% |
| [3](d10903077fb54e0d943735da0c068a93/pair.log) | candidate | 56.341 → 10.056 | 17.849% | 38.764 → 0.600 | 1.547% |
| [4](f50c57a74947466fbfeb77a0555ede8d/pair.log) | original | 56.491 → 9.765 | 17.286% | 38.725 → 0.591 | 1.525% |
| [5](43fd0e99b5f043c996e96e7ea488ea43/pair.log) | candidate | 56.391 → 10.104 | 17.919% | 40.711 → 0.587 | 1.443% |
| [6](107f6cc111c44551adfa1bd02b63fa26/pair.log) | original | 61.920 → 9.676 | 15.627% | 39.172 → 0.594 | 1.517% |
| [7](e86ecaf289a844259c9fa6833f818146/pair.log) | candidate | 56.634 → 11.114 | 19.624% | 39.390 → 0.606 | 1.539% |
| [8](42b7b342bb1f4967be9fb45bd06197ea/pair.log) | original | 56.810 → 10.158 | 17.880% | 38.860 → 0.600 | 1.545% |
| [9](993c1a24d558435e909eb214da834123/pair.log) | candidate | 56.231 → 10.604 | 18.859% | 38.840 → 0.583 | 1.502% |

Pair 7 was closest to the clean limit, with 213 ms to spare. Pair 6 had the slowest baseline. Load and OS file caches can affect the timings. The host was mostly idle during this series. Changes in load as well as code may explain the difference from the earlier results.

## Reproduction

Start with [the tested checkout](https://github.com/shubhambitw02/sdk_deploy/tree/573279867b6f91eb366219df1e80502fe1b09c96). Run the [benchmark wrapper](https://github.com/shubhambitw02/sdk_deploy/tree/573279867b6f91eb366219df1e80502fe1b09c96/tools/s10_benchmark) nine times with `-Jobs 8`, adding `-OriginalFirst` for pairs 2, 4, 6 and 8 and `-Functional` for pair 9. Each fresh container used six CPU equivalents and 10 GiB on an i5-9600KF running Docker Desktop with WSL2, x86-64 Ubuntu 22.04, ROS 2 Humble, GCC 11.4, CMake 3.22.1 and GNU Make. Both builds used eight jobs, disabled ccache and a five-second wait before each clean build. OS file caches were left intact.

The baseline was `aebe93a7db39ecfec01af40ba269b8456b733d94`. The SDK patch SHA-256 was `ba1ee7786dd161aeb9d54d2218cba45acebafb739f78e8313c7f825510172d6d` throughout. The source in 96a55f7 and 5732798 is identical under both SDK package paths. The latter adds documentation and extends the Python lookup test.

- Original command — `colcon build --packages-up-to s10_sdk_deploy --cmake-args -DBUILD_PLATFORM=x86`
- Updated command — `bash src/S10_sdk_deploy/build-s10.sh 8`

Each command includes installation. Clean builds start without prior build products. Each incremental run uses its own build tree. I changed only kp from 80 to 81 and kd from 2 to 2.25 on the first joint of each leg. The original rebuild compiled [main.cpp](993c1a24d558435e909eb214da834123/original/gains.objects). The updated rebuild compiled [s10_gains.cpp](993c1a24d558435e909eb214da834123/candidate/gains.objects), relinked and installed a different executable. Each folder includes the two commands, raw times, object lists, build logs and ROS inventories.

## Checks

Each side decoded 22 samples from the other in every pair. Generated source hashes, installed header hashes, installed file paths, library names and the checked exported symbol names matched. The final pair also includes the [ONNX output comparison](993c1a24d558435e909eb214da834123/policy.log), [input modes](993c1a24d558435e909eb214da834123/modes.log), [active shutdown](993c1a24d558435e909eb214da834123/active-edited.log), [restored defaults](993c1a24d558435e909eb214da834123/default.log), [packet handling](993c1a24d558435e909eb214da834123/frames.log), [worker failure](993c1a24d558435e909eb214da834123/worker.log), [Python lookup](993c1a24d558435e909eb214da834123/find-python.log), [rebuild and installation recovery](993c1a24d558435e909eb214da834123/cache-check.log) and [adapter probe](993c1a24d558435e909eb214da834123/callbacks.log). The [compile error](993c1a24d558435e909eb214da834123/failure.log) was injected to test recovery.

The simulation covers entry into lie-down and termination during control. Native ARM timings, control deadlines, physical inputs and stopping behavior still need verification on the S10.
