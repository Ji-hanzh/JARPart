# JARPart

**Community-Guided Joint Refinement for Constrained Multi-FPGA Partitioning**

Hanzhang Ji, Shikai Guo, Wen Zhao, Yabin Lei, Yuxing Li, Xinnian Wang, Hui Li, and He Jiang

[中文说明](README_CN.md) · [Quick start](#quick-start) · [Experiment data](results/README.md) · [Input formats](docs/INTERFACE.md) · [Citation](CITATION.cff)

JARPart refines a circuit partition under fixed assignments, FPGA capacity limits, and a maximum hop count. When two FPGAs are full, moving a group of modules in either direction can exceed capacity. JARPart can exchange both groups in one decision and check the resulting loads together.

[![JARPart framework showing multilevel partitioning, subcommunity construction, sequential refinement, joint assignment, and feasibility recovery](docs/figures/framework.png)](docs/figures/framework.pdf)

*Figure 1. JARPart in a multilevel partitioner. [Open the vector PDF](docs/figures/framework.pdf).*

## Core implementation

| Component | What it does |
| --- | --- |
| [Subcommunity construction](core/subcommunity.py) | Splits Louvain communities by current FPGA assignment and aggregates resource demands and connections. |
| [Joint assignment](core/joint_assignment.py) | Refines groups sequentially, then uses CP-SAT to coordinate moves under topology and capacity constraints. |
| [Feasibility recovery](core/feasibility_recovery.py) | Repairs hop violations locally and proposes a joint repair when violations remain. |

The [command-line interface](run.py) runs these components on graph checkpoints. The [engine](core/_engine/) builds and solves the optimization models. The host partitioner supplies the checkpoint after coarsening and initial placement, and verifies the final candidate. See the [integration contract](docs/INTERFACE.md).

**Model inputs.** JARPart uses Louvain community detection and CP-SAT optimization. It requires no training or pretrained weights. The [precomputed community labels](#circuit-data) are indexed by circuit and vertex order.

## Experiments

The table reports geometric-mean reductions across 120 configurations.

| Baseline | Driver–sink cut cost | Connectivity | Mean hop count |
| --- | ---: | ---: | ---: |
| MFSPart | 9.66% | 30.32% | 14.36% |
| MFSPart-Ensemble | 2.85% | 15.80% | 5.05% |

| Experiment | Paper | Data |
| --- | --- | --- |
| RQ1 · Partition quality | Tables II–X | [Reductions](results/rq1/reductions.csv) · [120 selected runs](RQ1_selected_results/RQ1_results.csv) · [1,200 runs](results/rq1/runs.csv) |
| RQ2 · Component ablations | Table XI | [Ablations](results/rq2/ablation.csv) · [Matched pairs](results/rq2/pairs.csv) · [Coverage](results/rq2/coverage.csv) |
| RQ3 · Feasibility recovery | Table XII | [Recovery counts](results/rq3/recovery.csv) · [Stage metrics](results/rq3/quality.csv) · [47 recovered runs](results/rq3/recovered.csv) |
| RQ4 · Budget sensitivity | Figure 2 | [Plot data](results/rq4/figure2.csv) · [Sweep summary](results/rq4/sweeps.csv) · [2,937 runs](results/rq4/runs.csv) |

The [experiment guide](results/README.md) maps each table to its source files and explains seed selection, units, feasibility filters, and aggregation. The [configuration index](results/configurations.csv) connects the run IDs to the paper's table numbers.

## Quick start

From the repository root on Linux x86-64 or WSL, create a Python 3.10+ environment and run the two-FPGA swap example.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python tools/verify.py
python run.py refine --request examples/swap.request.tsv \
  --fixed examples/swap.fixed.tsv --membership examples/swap.membership.u32 \
  --profile ordinary120 --output outputs/refined.json
```

In this synthetic example, the joint move reduces cut cost from **10 to 0** while respecting capacity and fixed assignments. Each invocation needs a fresh output path.

### Construct subcommunities and test recovery

```bash
python run.py construct --request examples/swap.request.tsv \
  --fixed examples/swap.fixed.tsv --membership examples/swap.membership.u32 \
  --output outputs/subcommunities.json

python run.py recover --request examples/recovery.request.tsv \
  --fixed examples/recovery.fixed.tsv --membership examples/recovery.membership.u32 \
  --table table5 --output outputs/recovery.json

python tests/public_components.py
python tests/search_invariants.py
```

The `ordinary120` profile gives sequential and joint refinement a shared 120-second window. Under `large480`, Large models get 480 seconds and smaller models retain 120 seconds. Sequential refinement is capped at 30 seconds and each solver stage at 120 seconds. The solver weights normalized connectivity, cut cost, and total hops by 0.50, 0.25, and 0.25, respectively.

## Circuit data

The study uses 22 Titan23 circuits on MFS1 (8 FPGAs) and eight synthetic circuits on MFS2 (43 FPGAs). Each circuit has four configurations combining fixed or non-fixed placement with a hop limit of one or two.

- **Benchmark inputs** · [TopoPart benchmark folder](https://drive.google.com/drive/folders/14cXR0dZA-3H5BY0BcZ6KFvDf4E1NeTon?usp=sharing) and [original publication](https://doi.org/10.1109/ICCAD51958.2021.9643481). A host partitioner converts netlists and placements into [checkpoint files](docs/INTERFACE.md).
- **Community labels** · The [cache archive](JARPart_circuit_caches_20260929.tar.gz) contains 60 arrays, one per circuit and placement mode. Match the [graph identity](config/cache_lock.json) and vertex order before use. Coarsened graphs need labels for their own vertices.

```bash
python tools/install_caches.py JARPart_circuit_caches_20260929.tar.gz
python tools/verify.py --caches
```

Run the installer once. To check an existing installation, run only the verification command.

## Citation

Use [CITATION.cff](CITATION.cff) for the author list and software citation. See [third-party acknowledgments](THIRD_PARTY.md) for dependencies and benchmark provenance.
