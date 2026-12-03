# canoP strong and weak scaling on MI250X (Adastra)

This campaign measures how canoP scales on the MI250X partition of Adastra, from 1 to 128 GCDs (16 nodes).
It has one weak-scaling series and two strong-scaling series, all in a single canoP studio campaign.
The time integration is second order (RK2), and each GCD carries close to the largest load that fits in its memory: 50.3 M cells.
The campaign itself (ini files, physics, analysis) is in [the repository](https://github.com/canoPdev/scaling_mi250).
The timings below come from the `canoP.log` of each run, which is not versioned.

**Status (2026-12-03):** all 19 runs are done.
An earlier version of this page reported first-order runs with 16.8 M cells per GCD. Those runs have been removed, and that version is still in the history of this page.

![Parallel efficiency and time per step against the number of GCDs](images/scaling_mi250_rk2.png)

## Summary

- **One GCD**: 116 Mcell-updates/s, that is 8.59 ns per cell and per time step. The run has 50.3 M cells and uses 3D Euler, MUSCL, RK2.
- **Weak scaling efficiency is 0.77 at 128 GCDs.** Most of the loss happens inside the first node: the efficiency is 0.84 on 8 GCDs. Beyond one node it drops only to 0.77 on 128 GCDs.
- **Strong scaling reaches a speedup of 17.7 on 128 GCDs** for 50.3 M cells (S1), and 7.3 from 8 to 128 GCDs for 403 M cells (S2). The time per step levels off at about 25 ms, that is about 12 ms per RK2 stage.
- **The efficiency stays above about 0.7 while each GCD keeps more than about 10 M cells.** Below that, the cost per step outside the cell computation dominates (ghost exchanges, synchronisation, Python around the kernels).
- **Filling the GPU pays off.** With first-order runs at 16.8 M cells per GCD, the weak efficiency at 128 GCDs was 0.68 and the strong speedup on 128 GCDs was 7.1.

## Setup

| | |
|---|---|
| Machine | Adastra, partition `mi250`: 4 MI250X per node, that is 8 GCDs (64 GB HBM each), 64-core AMD Trento CPU, Slingshot |
| Software | ROCm 6.4.3 (`GCC-GPU-6.0.0`), Cray MPICH with GPU support (`MPICH_GPU_SUPPORT_ENABLED=1`, GTL `amd_gfx90a`), Kokkos HIP backend |
| Build | `kokkos_arch_gpu = AMD_GFX90A` |
| Versions | canoP `530f358`, kalypsso-core `a5070cb`, pykokkos `a1878c9`, physics `db0209e` (campaign repository) |
| Problem | `onephase` model, `blast` initial condition, periodic box, Euler 3D, `space_order = 2`, `time_order = 2`, CFL 0.5 |
| Mesh | uniform level 7 (`min_refine = max_refine = 7`, 128³ cells per tree), blocks of 8³ cells, 24 trees (50.3 M cells) per GCD, the domain grows with the number of trees (`amr.ntree_x/y/z`) |
| Run | 1000 time steps, no output (`io.save_count = 0`), 1 MPI rank per GCD, `--gpus-per-node=8`, no CPU binding |

### Load per GCD

A GCD has 64 GB. In short test runs (RK2, 30 steps), 20 and 24 trees per GCD ran on 1, 2 and 8 GCDs. The campaign uses 24 trees (50.3 M cells). A Kokkos memory profile of a first-order run with 16.8 M cells per GCD showed 21.2 GB on the device, about 1.26 kB per cell. 82 % of it is in arrays with ghost cells (`Qg`, `Ug`, slopes, `Ug_mg`).

### Series

| Series | Cells | GCDs N | Trees |
|---|---|---|---|
| Weak | 50.3 M × N | 1, 2, 4, …, 128 | 4×3×2 → 8×3×2 → 8×6×2 → 8×6×4 → 16×6×4 → 16×12×4 → 16×12×8 → 32×12×8 |
| Strong S1 | 50.3 M | 1, 2, 4, …, 128 | 4×3×2 |
| Strong S2 | 403 M | 8, 16, 32, 64, 128 | 8×6×4 |

### Measures

- **Time**: the `Kalypsso::ALL` timer. It covers the time loop and the conservation checks, not the mesh construction. With `save_count = 0`, it includes no I/O. No run compiled pykokkos kernels: they were in the cache of the build.
- **Throughput**: `Total number of Mcell-updates/s`, that is cells × steps / time.
- **Efficiency**: (Mcups / N) / (Mcups_ref / N_ref), where the reference is the run of the series with the fewest GCDs. It is equal to T_ref N_ref / (T N) for strong scaling and to T_ref / T for weak scaling.
- **Overhead per step**: time per step minus the compute time of the cells of one GCD at the throughput of one GCD (8.59 ns per cell).

## Results

### Weak scaling: 50.3 M cells per GCD

| N | Nodes | Cells | Time (s) | Mcups | Efficiency | ms/step | Overhead ms/step |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 50.3 M | 432.4 | 116 | 1.00 | 432 | — |
| 2 | 1 | 101 M | 446.6 | 225 | 0.97 | 447 | +14 |
| 4 | 1 | 201 M | 482.3 | 417 | 0.90 | 482 | +50 |
| 8 | 1 | 403 M | 516.4 | 780 | 0.84 | 516 | +84 |
| 16 | 2 | 805 M | 527.2 | 1528 | 0.82 | 527 | +95 |
| 32 | 4 | 1.61 G | 541.8 | 2972 | 0.80 | 542 | +109 |
| 64 | 8 | 3.22 G | 560.1 | 5751 | 0.77 | 560 | +128 |
| 128 | 16 | 6.44 G | 564.0 | 11423 | 0.77 | 564 | +132 |

### Strong scaling S1: 50.3 M cells

| N | Nodes | Cells/GCD | Time (s) | Speedup | Efficiency | ms/step | Overhead ms/step |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 50.3 M | 432.4 | 1.00 | 1.00 | 432 | — |
| 2 | 1 | 25.2 M | 253.4 | 1.71 | 0.85 | 253 | +37 |
| 4 | 1 | 12.6 M | 151.4 | 2.86 | 0.71 | 151 | +43 |
| 8 | 1 | 6.29 M | 80.4 | 5.38 | 0.67 | 80.4 | +26 |
| 16 | 2 | 3.15 M | 53.0 | 8.16 | 0.51 | 53.0 | +26 |
| 32 | 4 | 1.57 M | 40.2 | 10.75 | 0.34 | 40.2 | +27 |
| 64 | 8 | 786 k | 28.6 | 15.11 | 0.24 | 28.6 | +22 |
| 128 | 16 | 393 k | 24.5 | 17.67 | 0.14 | 24.5 | +21 |

### Strong scaling S2: 403 M cells (reference N = 8)

| N | Nodes | Cells/GCD | Time (s) | Speedup | Efficiency | ms/step | Overhead ms/step |
|---|---|---|---|---|---|---|---|
| 8 | 1 | 50.3 M | 516.4 | 1.00 | 1.00 | 516 | +84 |
| 16 | 2 | 25.2 M | 287.3 | 1.80 | 0.90 | 287 | +71 |
| 32 | 4 | 12.6 M | 174.1 | 2.97 | 0.74 | 174 | +66 |
| 64 | 8 | 6.29 M | 105.8 | 4.88 | 0.61 | 106 | +52 |
| 128 | 16 | 3.15 M | 71.2 | 7.25 | 0.45 | 71.2 | +44 |

Against the time of 403 M cells on a single GCD, extrapolated as 8 × 432.4 s, the efficiency of S2 is 0.84 on 8 GCDs and 0.38 on 128.

## Where the time goes

A Kokkos Tools profile (`space-time-stack`, first-order runs with 16.8 M cells per GCD, canoP with extra profiling regions, campaign `profile_mi250_regions`) splits a time step:

- **The GPU kernels scale perfectly**: 78 ms per step per GCD on 1 node as on 8 nodes. The largest kernel fills the ghost cells of the 8³ blocks (33 ms), ahead of the fluxes (19 ms) and the slopes (15 ms).
- **The loss is outside the kernels, mostly in three MPI ghost exchanges per step**: 17 ms per step on 1 node and 47 ms on 8 nodes. The largest exchange sends the blocks of the mirror octants with their 2 ghost layers (12³ values per block of 8³ cells).
- **With few cells per GCD, the Python calls around the pykokkos kernels add 1 to 3 ms per step**, with 20–50 % variation between ranks.
- **One exchange per step is redundant**: `compute_dt` and the first stage both exchange the ghosts of the same state. Removing the second one gives the same results bit for bit, at order 1 and 2, but saves only about 3 ms per step on 8 nodes. The waiting time moves to the next exchange, because most of the cost of an exchange is waiting for the slowest rank. This change is not in the canoP version used here.

## To discuss

1. **The loss inside the first node** (efficiency 0.97 → 0.84 from 2 to 8 GCDs) is larger than the loss from 1 to 16 nodes (0.84 → 0.77). The 8 GCDs of a node share the host, the CPU and the Infinity Fabric. Candidates are host work and contention for intra-node GPU communication.
2. **The volume of the ghost exchanges.** canoP sends whole blocks, and for the mirror blocks also their ghost layers: about 20 times the two layers the scheme needs. Options are a second p4est ghost layer with local filling, or an exchanger that packs only the faces.
3. **Overlap of communication and computation.** All exchanges are synchronous; the interior octants could be computed while the ghosts are exchanged.
4. **Larger blocks (`bx = 16`).** They halve the ghost overhead (20³/16³ = 1.95 instead of 12³/8³ = 3.4), which reduces memory, the ghost-filling kernel and the number of octants, and would allow more cells per GCD.
5. **CPU binding.** In tests with `-c 16` and `SLURM_GPU_BIND=closest`, the run times were very reproducible (±1 %). Small loads were slower than without binding. To be measured with the same code and settings.

## Reproduce

In canoP studio:
1. Clone this repository into `_campaigns/` of canoP.
2. Build canoP `530f358` with the HIP backend and `kokkos_arch_gpu = AMD_GFX90A`. The build took 18 min on a GENOA node. Two attempts stopped at a 1 h limit while compiling pykokkos-base, so ask for `#SBATCH --time=03:00:00` in the build lines.
3. Use the Slurm lines `--constraint=MI250`, `gpu_request = gpus-per-node` with 8 GPUs. Do not set `SLURM_GPU_BIND=closest` without `-c`: the ranks of a node then share one GCD and run out of memory.
4. Run one short run first, to compile the pykokkos kernels, then launch the prepared runs.

The Analyse tab of the campaign (`analysis.py`) reads the logs and draws the figure above. It shows first-order and second-order runs as separate series.
