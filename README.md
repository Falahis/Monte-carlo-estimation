# Monte Carlo Estimation of Pi
### Sequential vs. Parallel Processing

## 1. Overview

A Java implementation of the **Monte Carlo method for estimating π**, comparing sequential and parallel processing.

The project investigates how distributing computational workloads across multiple threads affects execution time, performance, and estimation accuracy.

It includes a terminal interface, a browser-based dashboard, automated benchmarking, and performance visualization.

## 2. Monte Carlo Method

The method estimates π by generating random points inside a square containing a quarter-circle.

A point (x, y) is inside the quarter-circle if:

**x² + y² ≤ 1**

The estimation formula is:

**π ≈ 4 × (Points inside the circle / Total points)**

Increasing the number of random points generally improves estimation accuracy.

## 3. Sequential vs. Parallel Processing

**Sequential:** Processes all points using a single thread, serving as the performance baseline.

**Parallel:** Divides the workload among multiple threads using Java's `ExecutorService`, `Callable`, and `Future`.

Each task independently generates random points and counts those inside the quarter-circle. Results are collected and aggregated to calculate the final estimate.

The workload is distributed as evenly as possible, including when the total number of points is not divisible by the thread count. Each task uses its own random number generator.

## 4. Project Architecture

| File | Responsibility |
|---|---|
| `PiEstimator.java` | Common estimator interface |
| `SequentialPiEstimator.java` | Sequential implementation |
| `ParallelPiEstimator.java` | Parallel implementation |
| `PiExperimentRunner.java` | Experiment execution and benchmarking |
| `SimulationConfig.java` | Simulation parameters and validation |
| `PiWebServer.java` | Browser-backend communication |
| `PiEstimatorTests.java` | Automated correctness tests |
| `index.html` | Browser dashboard |
| `plot_results.py` | Benchmark chart generation |

## 5. Performance Evaluation

Experiments can be configured using:
- **Points (N):** Total random points per run.
- **Threads:** Number of parallel worker threads.
- **Repetitions:** Number of repeated runs.

The program performs warm-up executions and reports estimation accuracy and performance.

Key metrics:

| Metric | Calculation |
|---|---|
| Absolute Error | `Math.abs(estimatedPi - Math.PI)` |
| Speedup | Sequential Time / Parallel Time |
| Efficiency | Speedup / Number of Threads |

Repeated experiments help account for random variation and provide more meaningful performance comparisons.

## 6. Execution Modes

| Mode | Command | Purpose |
|---|---|---|
| Interactive | `.\run.cmd` | Manually configure and run experiments in the terminal. |
| UI | `.\run.cmd -Ui` | Run experiments through a browser dashboard. |
| Full | `.\run.cmd -Full` | Automatically benchmark multiple point and thread configurations, exporting CSV results and generating charts. |
| Tests | `.\run.cmd -TestsOnly` | Execute six automated correctness tests. |

Full Benchmark Mode uses five point counts (10K–100M), five thread counts (1, 2, 4, 8, 16), and five repetitions per configuration.

## 7. Technologies and Requirements

- **Java (JDK 17+):** Core implementation and concurrency.
- **HTML, CSS, JavaScript:** Browser dashboard.
- **Python 3 + Matplotlib:** Benchmark visualization.

Install Matplotlib for Full Benchmark Mode:

```bash
pip install matplotlib
```

A modern browser is required for UI mode.

## 8. Project Structure

```text
Monte Carlo Estimation/
├── src/pi/
│   ├── PiEstimator.java
│   ├── SequentialPiEstimator.java
│   ├── ParallelPiEstimator.java
│   ├── PiExperimentRunner.java
│   ├── PiWebServer.java
│   └── SimulationConfig.java
├── test/pi/
│   └── PiEstimatorTests.java
├── web/
│   └── index.html
├── scripts/
│   └── plot_results.py
├── run.cmd
└── run.ps1
```

Full Benchmark Mode generates `results/results.csv` and three charts: speedup, runtime, and error.

## 9. Objectives

- Compare sequential and parallel computation.
- Understand workload distribution and thread management.
- Apply Java concurrency utilities.
- Evaluate execution time, speedup, and efficiency.
- Examine numerical accuracy and the impact of increasing sample size.

**The goal is to demonstrate how parallel processing can improve computational performance and understand the trade-offs introduced by concurrency overhead.**
