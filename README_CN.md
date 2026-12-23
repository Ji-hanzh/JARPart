# JARPart

**面向受约束多 FPGA 划分的社区引导联合细化方法**

Hanzhang Ji、Shikai Guo、Wen Zhao、Yabin Lei、Yuxing Li、Xinnian Wang、Hui Li、He Jiang

[English](README.md) · [快速运行](#快速运行) · [实验数据说明](results/README.md) · [输入格式](docs/INTERFACE.md) · [引用信息](CITATION.cff)

两块 FPGA 都已满载时，单独把一组模块移到另一块 FPGA 会超出容量。JARPart 可以同时决定两组模块的交换，在满足固定位置、资源容量和最大跳数约束的前提下，减少跨 FPGA 通信。

[![JARPart 框架图，展示多层划分、子社区构建、顺序细化、联合分配和可行性恢复](docs/figures/framework.png)](docs/figures/framework.pdf)

*图 1　JARPart 在多层划分流程中的位置。[查看矢量原图](docs/figures/framework.pdf)*

## 核心代码

| 组件 | 功能 |
| --- | --- |
| [子社区构建](core/subcommunity.py) | 按当前 FPGA 分配拆分 Louvain 社区，聚合资源需求和连接信息。 |
| [联合分配](core/joint_assignment.py) | 先顺序细化，再由 CP-SAT 协调多组模块的移动。 |
| [可行性恢复](core/feasibility_recovery.py) | 先在局部修复超跳连接，必要时求解联合修复方案。 |

[命令行入口](run.py) 读取已有划分的图数据。[求解引擎](core/_engine/) 负责建模和优化。主划分器负责粗化、初始划分和最终方案验收。接入时请参考[接口说明](docs/INTERFACE.md)。

**模型与输入**　JARPart 使用 Louvain 社区检测和 CP-SAT 约束优化，无需训练或加载预训练权重。仓库提供与电路和顶点顺序匹配的[社区标签缓存](#电路数据)。

## 四组实验

在 120 个配置上，JARPart 相对两种基线的几何平均降幅如下。

| 对比方法 | 割代价 Cut | 连通度 Con | 平均通信跳数 Hop |
| --- | ---: | ---: | ---: |
| MFSPart | 9.66% | 30.32% | 14.36% |
| MFSPart-Ensemble | 2.85% | 15.80% | 5.05% |

| 研究问题 | 论文位置 | 数据入口 |
| --- | --- | --- |
| RQ1　分区质量 | 表 II–X | [总体降幅](results/rq1/reductions.csv) · [120 个入选结果](RQ1_selected_results/RQ1_results.csv) · [1,200 次运行](results/rq1/runs.csv) |
| RQ2　各组件的贡献 | 表 XI | [消融汇总](results/rq2/ablation.csv) · [配对明细](results/rq2/pairs.csv) · [逐配置覆盖](results/rq2/coverage.csv) |
| RQ3　可行性恢复 | 表 XII | [恢复率](results/rq3/recovery.csv) · [分阶段质量](results/rq3/quality.csv) · [47 次成功恢复](results/rq3/recovered.csv) |
| RQ4　优化预算的影响 | 图 2 | [曲线数据](results/rq4/figure2.csv) · [质量和运行时间](results/rq4/sweeps.csv) · [2,937 次运行](results/rq4/runs.csv) |

[实验数据说明](results/README.md) 列出了各表对应的文件、单位、选种规则和复算方法。[配置索引](results/configurations.csv) 可以按 `case_id` 查到论文表号、电路、拓扑及约束设置。

## 快速运行

在 Linux x86-64 或 WSL 下进入仓库根目录，用 Python 3.10 或更高版本运行双 FPGA 交换示例。

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python tools/verify.py
python run.py refine --request examples/swap.request.tsv \
  --fixed examples/swap.fixed.tsv --membership examples/swap.membership.u32 \
  --profile ordinary120 --output outputs/refined.json
```

这个合成示例中，两块 FPGA 都已满载。联合交换使割代价从 **10 降到 0**，同时满足容量和固定位置约束。重复运行时请换用新的输出路径。

### 构建子社区、测试修复与运行自检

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

`ordinary120` 模式下，顺序细化和联合分配共享 120 秒。`large480` 模式把 Large 模型的时间窗口延长至 480 秒，其余模型仍为 120 秒。顺序细化上限为 30 秒，单个求解阶段上限为 120 秒。求解目标中，归一化连通度、割代价和总跳数的权重依次为 0.50、0.25 和 0.25。

## 电路数据

22 个 Titan23 电路采用含 8 块 FPGA 的 MFS1 拓扑，8 个合成电路采用含 43 块 FPGA 的 MFS2 拓扑。每个电路分别组合固定与非固定两种分配设置，以及 1 跳和 2 跳两种上限，共 4 个配置。

- **基准输入**　[TopoPart 数据下载目录](https://drive.google.com/drive/folders/14cXR0dZA-3H5BY0BcZ6KFvDf4E1NeTon?usp=sharing) · [原始论文](https://doi.org/10.1109/ICCAD51958.2021.9643481)。主划分器需先将网表和当前划分转换为[接口要求的图文件](docs/INTERFACE.md)。
- **社区标签**　[缓存包](JARPart_circuit_caches_20260929.tar.gz) 包含 30 个电路在两种分配设置下的 60 份社区标签。使用前请核对[输入图校验值](config/cache_lock.json)和顶点顺序。粗化后的图需要匹配该层顶点的标签。

```bash
python tools/install_caches.py JARPart_circuit_caches_20260929.tar.gz
python tools/verify.py --caches
```

缓存只需安装一次。已安装时直接运行最后一条校验命令即可。

## 引用

作者和软件引用信息见 [CITATION.cff](CITATION.cff)，依赖与基准来源见[第三方说明](THIRD_PARTY.md)。
