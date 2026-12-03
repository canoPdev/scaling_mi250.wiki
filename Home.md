# canoP strong and weak scaling on MI250X (Adastra)

This campaign measures how canoP scales on the MI250X partition of Adastra, from 1 to 128 GCDs (16 nodes).
It contains one weak-scaling series and two strong-scaling series in a single canoP studio campaign.
It repeats, run for run, the [MI300A campaign](https://github.com/canoPdev/scaling_mi300/wiki).
The campaign itself (ini files, physics, analysis) is in [the repository](https://github.com/canoPdev/scaling_mi250).
The timings below come from the `canoP.log` of each run, which is not versioned.

**Status (2026-12-03):** all 19 runs are done.

![Parallel efficiency and time per step against the number of GCDs](images/scaling_mi250.png)

## Summary

- **One GCD**: 218 Mcell-updates/s, that is 4.59 ns per cell and per time step. That is 3.4 times slower than one MI300A APU (745 Mcell-updates/s). The run has 16.8 M cells and uses 3D Euler, MUSCL order 2.
- **Weak scaling efficiency is 0.68 at 128 GCDs.** Each GCD always computes 77 ms per step. The overhead on top of that grows from 5 ms per step on 2 GCDs to 18 ms on one full node (8 GCDs). It stays flat up to 32 GCDs and reaches 35 ms on 64 and 128 GCDs.
- **Strong scaling stops at about 10 ms per step.** With 16.8 M cells, the time per step does not go below 9.9 ms from 32 GCDs on (524 k cells per GCD). The speedup peaks at 7.8 on 64 GCDs, and 128 GCDs are slower than 64.
- **The overhead per step looks like the one on MI300A**: a floor of 8 to 10 ms in strong scaling, about 35 ms in weak scaling at 64 ranks and above. It therefore seems to come from canoP and not from the machine. Because a GCD computes 3.4 times slower than an APU, the same overhead weighs less. The efficiencies are therefore higher on MI250X, but the total throughput is lower.

## Setup

| | |
|---|---|
| Machine | Adastra, partition `mi250`: 4 MI250X per node, that is 8 GCDs (64 GB HBM each), 64-core AMD Trento CPU, Slingshot |
| Software | ROCm 6.4.3 (`GCC-GPU-6.0.0`), Cray MPICH with GPU support (`MPICH_GPU_SUPPORT_ENABLED=1`, GTL `amd_gfx90a`), Kokkos HIP backend |
| Build | `kokkos_arch_gpu = AMD_GFX90A` |
| Versions | canoP `530f358`, kalypsso-core `a5070cb`, pykokkos `a1878c9`, physics `db0209e` (campaign repository) |
| Problem | `onephase` model, `blast` initial condition, periodic box, Euler 3D, `space_order = 2`, `time_order = 1`, CFL 0.5 |
| Mesh | uniform level 7 (`min_refine = max_refine = 7`, 128³ cells per tree), blocks of 8³ cells, the domain grows with the number of trees (`amr.ntree_x/y/z`) |
| Run | 1000 time steps, no output (`io.save_count = 0`), 1 MPI rank per GCD, `--gpus-per-node=8`, no CPU binding |

### Series

| Series | Cells | GCDs N | Trees |
|---|---|---|---|
| Weak | 16.8 M × N | 1, 2, 4, …, 128 | 2×2×2 → 4×2×2 → 4×4×2 → 4×4×4 → 8×4×4 → 8×8×4 → 8×8×8 → 16×8×8 |
| Strong S1 | 16.8 M | 1, 2, 4, …, 128 | 2×2×2 |
| Strong S2 | 134 M | 8, 16, 32, 64, 128 | 4×4×4 |

### Measures

- **Time**: the `Kalypsso::ALL` timer. It covers the time loop and the conservation checks, not the mesh construction. With `save_count = 0`, it includes no I/O. A pilot run (campaign `scaling_mi250_jit`, 50 steps on 1 GCD) compiled the 4 pykokkos kernels for GFX90A before the campaign, and no run of the campaign compiled any.
- **Throughput**: `Total number of Mcell-updates/s`, that is cells × steps / time.
- **Efficiency**: (Mcups / N) / (Mcups_ref / N_ref), where the reference is the run of the series with the fewest GCDs. It is equal to T_ref N_ref / (T N) for strong scaling and to T_ref / T for weak scaling.
- **Overhead per step**: time per step minus the compute time of the cells of one GCD at the throughput of one GCD (4.59 ns per cell).

## Results

### Weak scaling: 16.8 M cells per GCD

| N | Nodes | Cells | Time (s) | Mcups | Efficiency | ms/step | Overhead ms/step |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 16.8 M | 77.0 | 218 | 1.00 | 77.0 | — |
| 2 | 1 | 33.6 M | 81.9 | 410 | 0.94 | 81.9 | +4.9 |
| 4 | 1 | 67.1 M | 88.4 | 759 | 0.87 | 88.4 | +11.4 |
| 8 | 1 | 134 M | 94.8 | 1416 | 0.81 | 94.8 | +17.7 |
| 16 | 2 | 268 M | 95.2 | 2820 | 0.81 | 95.2 | +18.2 |
| 32 | 4 | 537 M | 98.4 | 5458 | 0.78 | 98.4 | +21.3 |
| 64 | 8 | 1.07 G | 111.9 | 9597 | 0.69 | 111.9 | +34.9 |
| 128 | 16 | 2.15 G | 112.4 | 19101 | 0.68 | 112.4 | +35.4 |

### Strong scaling S1: 16.8 M cells

| N | Nodes | Cells/GCD | Time (s) | Speedup | Efficiency | ms/step | Overhead ms/step |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 16.8 M | 77.0 | 1.00 | 1.00 | 77.0 | — |
| 2 | 1 | 8.39 M | 44.1 | 1.75 | 0.87 | 44.1 | +5.6 |
| 4 | 1 | 4.19 M | 27.9 | 2.76 | 0.69 | 27.9 | +8.7 |
| 8 | 1 | 2.10 M | 16.5 | 4.68 | 0.58 | 16.5 | +6.8 |
| 16 | 2 | 1.05 M | 12.3 | 6.28 | 0.39 | 12.3 | +7.4 |
| 32 | 4 | 524 k | 10.0 | 7.70 | 0.24 | 10.0 | +7.6 |
| 64 | 8 | 262 k | 9.9 | 7.80 | 0.12 | 9.9 | +8.7 |
| 128 | 16 | 131 k | 10.9 | 7.07 | 0.06 | 10.9 | +10.3 |

### Strong scaling S2: 134 M cells (reference N = 8)

| N | Nodes | Cells/GCD | Time (s) | Speedup | Efficiency | ms/step | Overhead ms/step |
|---|---|---|---|---|---|---|---|
| 8 | 1 | 16.8 M | 94.8 | 1.00 | 1.00 | 94.8 | +17.7 |
| 16 | 2 | 8.39 M | 51.6 | 1.84 | 0.92 | 51.6 | +13.1 |
| 32 | 4 | 4.19 M | 37.5 | 2.52 | 0.63 | 37.5 | +18.3 |
| 64 | 8 | 2.10 M | 25.9 | 3.66 | 0.46 | 25.9 | +16.2 |
| 128 | 16 | 1.05 M | 20.7 | 4.58 | 0.29 | 20.7 | +15.9 |

Against the time of 134 M cells on a single GCD, extrapolated as 8 × 77.0 s = 616 s, the efficiency of S2 is 0.81 on 8 GCDs and 0.19 on 128.

## Comparison with MI300A

Same problem, same runs, 1 rank per device. MI300A: 4 APUs per node, results from [scaling_mi300](https://github.com/canoPdev/scaling_mi300/wiki), where the 128-APU runs were cancelled.

| | MI250X (GCD) | MI300A (APU) |
|---|---|---|
| Throughput of one device | 218 Mcups | 745 Mcups |
| Compute per step, 16.8 M cells | 77 ms | 22.5 ms |
| Weak overhead, 8 devices | +17.7 ms (1 node) | +15.9 ms (2 nodes) |
| Weak overhead, 64 devices | +34.9 ms | +40.9 ms |
| Weak efficiency, 64 devices | 0.69 | 0.35 |
| Strong S1, best time per step | 9.9 ms (64 GCDs) | 8.3 ms (32–64 APUs) |
| Strong S1, best throughput | 1.70 Gcups | 2.03 Gcups |
| Strong S2 on 64 devices | 25.9 ms/step | 18.0 ms/step |

## To discuss

1. **The overhead per step is about the same on both machines** (8–10 ms floor, 35–40 ms in weak scaling at 64 ranks), whereas the GPUs, the node and the CPU differ. This points to canoP itself: global reductions, synchronisations, launch of the pykokkos kernels from Python, or host work in the ghost exchange. A Kokkos Tools kernel-timer profile on 1 and 8 nodes of each machine would tell.
2. **Within a node the overhead already grows with the number of ranks** (5 → 11 → 18 ms for 2, 4, 8 GCDs), and it barely grows from 1 to 4 nodes. The 8 GCDs of a node share the host, so host work or contention on the node is a candidate.
3. **The jump from 32 to 64 ranks** (+21 → +35 ms) appears on both machines (16 → 32 APUs on MI300A). Global operations that grow with the number of ranks, or the network topology, are candidates.
4. **S1 on 128 GCDs is slower than on 64**: 131 k cells per GCD is below the size where the GPU is busy.

## Reproduce

In canoP studio:
1. Clone this repository into `_campaigns/` of canoP.
2. Build canoP `530f358` with the HIP backend and `kokkos_arch_gpu = AMD_GFX90A`. The build took 18 min on a GENOA node, but two earlier attempts stopped at their 1 h limit while compiling the pykokkos-base sources. Ask for more time, e.g. `#SBATCH --time=03:00:00` in the build lines.
3. Use the Slurm lines `--constraint=MI250`, `gpu_request = gpus-per-node` with 8 GPUs.
4. Run one short run first, to compile the pykokkos kernels, then launch the prepared runs.

The Analyse tab of the campaign (`analysis.py`) reads the logs and draws the figure above.
