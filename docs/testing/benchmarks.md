# Benchmarks and thermals — December 13, 2026

Linux Mint 22.3, Ryzen 5 9600X, 32 GB DDR5 at baseline settings, RTX 3050, NVIDIA 595.112.07. Ambient temperature not recorded.

| Test | Result | Observed peak |
|---|---|---|
| stress-ng CPU, 12 workers, all methods, verify, 300 s | Pass, zero failures; 7,436,481 bogo ops | Tctl 64°C; Tccd1 67°C |
| stress-ng VM, 2 workers, 50% memory, keep, verify, 300 s | Pass, zero failures; 137,072,310 bogo ops | cumulative Tctl 71°C; Tccd1 73°C |
| glmark2 2023.01, 800×600, OpenGL | Completed; score 15245 | GPU 55°C |
| NVMe SMART | No critical warnings or media errors | 31°C at earlier check |

Kernel log review found no matching hardware errors beyond initialization messages. These are short scoped tests, not exhaustive memory, combined-load, gaming, CUDA or long-duration validation. Extended uptime remains open.
