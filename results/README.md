# JARPart experiment data

[Project overview](../README.md) · [中文说明](../README_CN.md) · [Configuration index](configurations.csv)

Use `case_id` to join the files. The [index](configurations.csv) maps each of the 120 configurations to a circuit, topology, assignment mode, hop limit and paper table. For example, `table4__sparcT1_core` appears in **Table III**. The prefixes `table4` through `table11` follow the baseline study's numbering. Use `manuscript_table` for JARPart.

**Table I** defines the capacity per FPGA as a multiple of the number of netlist vertices divided by the number of FPGAs.

| Placement | Hop limit | Titan23 on MFS1 | Synthetic on MFS2 |
| --- | ---: | --- | --- |
| Fixed | 1 | 5× (III) | 35× (IV) |
| Fixed | 2 | 5× (V) | 35× (VI) |
| Non-fixed | 1 | 2× (VII) | 8× (VIII) |
| Non-fixed | 2 | 2× (IX) | 8× (X) |

| Metric | Run records | Paper tables |
| --- | --- | --- |
| Cut | Driver–sink cut cost | `Cut_K = Cut / 1000` |
| Con | Connectivity | `Con_K = Con / 1000` |
| Hop | Mean communication hop count | `Hop_x1000 = Hop * 1000` |

A run is feasible when its final violation count is zero. All three metrics are minimized. Times are in seconds.

## RQ1 · Partition quality

**Table II** reports [percentage reductions](rq1/reductions.csv) against [published baseline results](rq1/baselines.csv) from [MFSPart and its ensemble extension](https://doi.org/10.1109/TCAD.2026.3656070). The label `Ensemble` refers to MFSPart-Ensemble.

1. Group the [1,200 runs](rq1/runs.csv) by configuration. Keep feasible candidates from the ten seeds.
2. Use the [frozen references](rq1/selection.json) for that configuration. Minimize `(Cut/M_cut + Con/M_con + Hop/M_hop) / 3`, breaking ties by smaller seed. For 116 configurations the references are frozen medians of feasible runs. The four `bitcoin_miner` configurations use frozen MFSPart values.
3. Take all three metrics and the elapsed time from the [same selected run](rq1/selected.csv). The [120 results in paper units](../RQ1_selected_results/RQ1_results.csv) retain precision before display rounding. See the [runtime definition](../RQ1_selected_results/README.md).
4. For each metric, divide the selected value by the baseline value in the same units. Compute `100 × (1 − geometric mean of ratios)` over the configurations in each table and over all 120 configurations. Positive values indicate a reduction.

**Tables III–X** give [per-circuit values](rq1/circuits.csv) and [normalized averages](rq1/normalized.csv) as displayed in the paper. MFSPart is the reference for the normalized rows. A dash denotes an unavailable measurement. Use the unrounded selected results for the Table II calculation.

## RQ2 · Component ablations

[Table XI](rq2/ablation.csv) compares JARPart with three controls. Match the [paired results](rq2/pairs.csv) by control, configuration and seed. Keep rows where `jointly_feasible` is true. The [coverage file](rq2/coverage.csv) lists all 120 configurations for each control, including those with no retained pairs.

| Control | Pairs in the source table | Jointly feasible pairs | Configurations retained |
| --- | ---: | ---: | ---: |
| Shuffled communities | 360 | 331 | 116 |
| Without sequential refinement | 360 | 327 | 116 |
| Without joint assignment | 149 | 148 | 111 |

For each metric, divide the full method's value by the control's value. Take the geometric mean over retained seeds within each configuration, then over configurations. This gives every retained configuration equal weight. Each control is normalized to 1.000.

## RQ3 · Feasibility recovery

The [stage records](rq3/stages.csv) trace the same 1,200 runs used in RQ1. Of the [144 runs with initial violations](rq3/violations.csv), [47 became feasible](rq3/recovered.csv). Local repair recovered 36 and joint repair recovered another 11. The [overall feasible count](rq3/recovery.csv) rose from 1,056 to 1,103.

[Table XII](rq3/quality.csv) follows those 47 recovered runs. For each run and metric, divide the value after repair or final refinement by its value at the input checkpoint. Take the geometric mean over the 47 runs. The checkpoint is 1.000.

## RQ4 · Budget sensitivity

[Figure 2](rq4/figure2.csv) contains 57 points across four panels. The [complete sweep summary](rq4/sweeps.csv) also includes 19 runtime measurements. Bold values below are the defaults.

| Panel | Sweep | Budgets in seconds | Retained pairs | Configurations |
| --- | --- | --- | ---: | ---: |
| (a) Sequential, ordinary | `C_ordinary` | 10, 20, **30**, 45, 60 | 271 | 97 |
| (b) Sequential, extended | `C_large_engine` | 10, 20, **30**, 45, 60 | 55 | 19 |
| (c) Total, ordinary | `T_ordinary` | 60, **120**, 180, 240 | 271 | 97 |
| (d) Large tier, extended | `T_large_engine` | 150, 240, 360, **480**, 720 | 55 | 19 |

The [2,937 runs](rq4/runs.csv) include a shared default for the two sweeps in each group. Use the [eligibility flags](rq4/eligibility.csv) to retain configuration–seed pairs feasible at every setting in a sweep. Divide each measurement by its matched default. As in RQ2, take geometric means within configurations and then across configurations.

Figure 2 plots `100 × (ratio − 1)`. Negative values indicate lower communication cost. In the runtime rows, negative values indicate a shorter partitioning run.
