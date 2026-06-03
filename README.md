# Matrix Accelerator Simulator

A Python and HTML learning project for explaining multiply-accumulate workloads and the execution differences between CPU, GPU, and NPU-style accelerators.

The console simulator compares matrix-like patterns and filters through MAC scoring, while the visual page explains why data movement, parallelism, and memory locality matter for AI workloads.

## Components

| Path | Purpose |
| --- | --- |
| `main.py` | Console simulator for user input, JSON analysis, and benchmark modes |
| `data.json` | Batch input for pattern analysis |
| `benchmark_mac.py` | Standalone MAC benchmark helper |
| `cpu-gpu-npu-journey.html` | Visual explanation of CPU, GPU, and NPU execution models |
| `videos/` | Generated GIFs and supporting visual assets |

## Run

Console simulator:

```bash
python3 main.py
```

Benchmark helper:

```bash
python3 benchmark_mac.py
```

Open the visual explanation:

```bash
python3 -m http.server 5500
```

Then visit `http://localhost:5500/cpu-gpu-npu-journey.html`.

## What It Demonstrates

- Element-wise multiplication and accumulation
- Label normalization for pattern comparison
- Batch analysis from JSON input
- 2D matrix traversal versus flattened 1D traversal
- Timing comparison for different MAC implementations
- Visual explanation of CPU/GPU/NPU tradeoffs

## Design Notes

- The performance numbers are educational comparison points, not hardware claims.
- The simulator keeps parsing, validation, scoring, and reporting paths explicit.
- The visualization frames acceleration as a data-flow problem, not just a raw operation-count problem.
- Benchmark paths make the cost of data layout visible in a small, reproducible way.
