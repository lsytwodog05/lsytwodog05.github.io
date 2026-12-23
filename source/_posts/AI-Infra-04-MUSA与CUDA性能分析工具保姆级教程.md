---
title: AI Infra 04：MUSA 与 CUDA 性能分析工具保姆级教程
categories:
  - AI-Infra
  - MUSA
tags:
  - AI Infra
  - MUSA
  - CUDA
  - GPU
  - 性能分析
  - Nsight
description: >-
  从零开始使用 Moore Perf System、Moore Perf Compute、Nsight Systems 和 Nsight
  Compute，按照“先全局、后 Kernel”的固定流程定位 GPU 性能问题。
abbrlink: 4582
date: 2026-10-06 13:00:00
---

> 这是 AI Infra 专栏的第 4 篇笔记。这篇不会从上百个指标开始，而是给出一条可以反复使用的路线：**先用 System Profiler 找出时间花在哪里，再用 Compute Profiler 解释某个 Kernel 为什么慢。**

如果你是第一次用性能工具，先放心：报告里有很多轨道和英文指标，但实际不需要一次全部看懂。我们只需要每次问一个问题，根据答案决定下一页看什么。

![GPU 性能分析的两阶段工作流](/img/profiler-workflow.svg)

## 开始之前：Profiling 和插桩到底是什么？

在学习命令前，先把几个经常出现的词讲清楚。否则很容易变成“命令会跑，却不知道工具做了什么”。

### 1. Profile 和 Profiler

**Profiling（性能剖析）**是在程序运行时收集性能数据，用来回答这类问题：

- 时间主要花在了哪里？
- CPU 和 GPU 在同一时刻分别在做什么？
- 哪个 Kernel 的总耗时最大？
- Kernel 是在等内存，还是已经吃满计算单元？

**Profiler** 就是用来做这件事的工具。`msys` / `nsys` / `mcu` / `ncu` 都是 Profiler。

`profile` 还经常作为命令动词出现，例如：

```bash
nsys profile ./my_app
```

这句话可以理解为：“请用 Nsight Systems 启动 `my_app`，一边运行，一边记录性能信息。”

> Profiler 不是测试框架，也不是 Benchmark。Benchmark 告诉你“跑了多久”，Profiler 尽量帮你解释“时间花到哪里了”。

### 2. 什么是插桩（Instrumentation）？

“插桩”这个词看起来很抽象，本质上就是：**在原来的程序执行路径上加入观测点。**

比如原来的程序是：

```text
准备数据 → 启动 Kernel → 等待结果
```

插桩后可以想象成：

```text
记录开始时间
    ↓
准备数据
    ↓
记录“准备完成”
    ↓
启动 Kernel，同时记录 Kernel 名称、Stream 和启动参数
    ↓
记录结束时间
```

插桩有两种常见来源：

- **工具自动插桩**：Profiler 拦截 MUSA / CUDA Runtime 和 Driver API，自动记录 Kernel、Memcpy、Stream 和同步事件，通常不需要修改业务代码。
- **程序员手动加标记**：例如用 NVTX 给“Forward”、“Attention”和“Optimizer”加范围标签，让 Timeline 不只显示一堆难懂的 Kernel 名。

可以把插桩想象成在快递的每个中转站扫码：包裹仍然按原路线运输，但我们可以知道它什么时候到达、在哪里停留了多久。

### 3. Trace：记住“什么时候发生了什么”

**Tracing（追踪）**会尽量保留事件的时间顺序和关系。System Profiler 的 Timeline 主要就是 Trace 结果。

一条 Trace 记录可能包含：

```text
10.120 ms  CPU 调用 musaMemcpyAsync / cudaMemcpyAsync
10.128 ms  H2D 拷贝开始
10.310 ms  H2D 拷贝结束
10.316 ms  Kernel A 开始
10.902 ms  Kernel A 结束
```

它擅长回答：

- GPU 中间为什么空了一段；
- 拷贝与计算是串行还是重叠；
- CPU 启动 Kernel 后，GPU 什么时候真正开始执行；
- 多个 Stream 之间是否存在等待关系。

Trace 越详细，报告就越大，对程序的影响也可能越明显。所以不要无限期地追踪整个训练任务。

### 4. Sampling：隔一段时间“拍张照”

**Sampling（采样）**不记录每一个事件，而是定期观察一次系统状态。

假设每 1 ms 看一次 CPU 正在执行哪个函数，1000 次采样中有 600 次落在 `prepare_batch()`，就可以推断它消耗了大量 CPU 时间。

它像每隔几分钟拍一张监控照片：

- 优点是开销通常比完整 Trace 低；
- 缺点是很短、刚好发生在两次采样之间的事件可能被漏掉；
- 它给出的是统计近似，不是每个事件的完整流水账。

### 5. Hardware Counter：GPU 内部的计数器

GPU 硬件内部有很多用于记录活动的计数器，例如：

- 执行了多少条指令；
- 全局内存读写了多少字节；
- L1 / L2 Cache 命中了多少次；
- 有多少 Warp 处于活跃状态；
- Warp 因为哪些原因无法发射下一条指令。

Compute Profiler 会读取这些计数器，将它们组合成带宽利用率、Occupancy、Warp Stall 和 Roofline 等更容易理解的指标。

重要的是：**计数器只记录发生了什么，不会自动告诉你根因。** 例如 Cache Hit Rate 低可能是访存布局差，也可能是数据本来就只用一次。

### 6. Kernel Replay：为什么分析时程序突然慢了很多？

硬件通常不能在一次 Kernel 执行中同时采集所有计数器。Compute Profiler 可能重复执行同一个 Kernel：

```text
第 1 次：收集计算管线指标
第 2 次：收集内存吞吐指标
第 3 次：收集 Cache 指标
第 4 次：收集 Warp 调度指标
...
```

这种机制叫 **Kernel Replay**。它是 `mcu` / `ncu` 采集详细指标时明显变慢的主要原因之一。

因此：

- Compute Profiler 中的整个程序墙钟时间不等于真实业务耗时；
- 应该用 Kernel 名称和调用次数过滤，不要无差别重放所有 Kernel；
- 被分析的 Kernel 应该尽量是可重现的，依赖随机状态或外部 I/O 时要特别小心。

### 7. Profiler 会影响被测程序吗？

会。这种影响称为 **Profiling Overhead（分析开销）**。来源包括 API 拦截、事件记录、采样、计数器收集、结果写入和 Kernel Replay。

所以要区分两类数据：

| 想知道的事 | 更适合的数据源 |
| :--- | :--- |
| 用户真实会等多久 | 不开 Profiler 的稳定 Benchmark |
| 程序时间主要分布在哪里 | 短时间的 System Trace |
| 热 Kernel 为什么慢 | 过滤后的 Compute Profile |

最后的优化结论必须回到不开 Profiler 的 Benchmark 中验证。这和医生不会用“做检查时花了多久”来衡量你平时走路速度是一个道理。

## 一、先认识四个工具

| 平台 | 全局时间线：先用 | Kernel 深度分析：后用 |
| :--- | :--- | :--- |
| 摩尔线程 MUSA | Moore Perf System，CLI 是 `msys` | Moore Perf Compute，CLI 是 `mcu` |
| NVIDIA CUDA | Nsight Systems，CLI 是 `nsys` | Nsight Compute，CLI 是 `ncu` |

它们不是互相替代的工具，而是两个不同的放大倍数：

```text
应用程序：CPU、GPU、拷贝、Kernel、同步和空洞
              │
              └─ System Profiler（msys / nsys）
                   找出最值得优化的 Kernel
                                │
                                └─ Compute Profiler（mcu / ncu）
                                     解释这个 Kernel 为什么慢
```

最常见的错误是一上来就用 `mcu` 或 `ncu` 收集全部指标。这样不仅慢，还容易在一个无关紧要的 Kernel 上浪费时间。

可以把这两类工具想象成去医院看病：

- **System Profiler 像门诊和全身检查**：先确定问题在 CPU、GPU、数据拷贝还是同步等待。
- **Compute Profiler 像对病灶做精密检查**：确定是哪个 Kernel 之后，再检查它的计算、内存和调度。

如果连“哪里疼”都还没确定，就不应该直接开始研究某个 Kernel 的寄存器数。

## 二、分析前的准备

### 1. 固定实验条件

在比较优化前后的结果时，必须固定：

- 输入尺寸、Batch Size 和序列长度；
- 数据类型，如 FP32、FP16 或 BF16；
- GPU 型号、驱动、SDK 和库版本；
- 运行的 GPU 数量与拓扑；
- 预热次数、采样区间和重复次数。

同时保存一个稳定的性能基线，例如：

```text
workload: batch=32, seq=2048, dtype=fp16
warmup: 10 iterations
measure: 50 iterations
result: 18.6 ms/iter, 1720 tokens/s
```

没有基线，Profiler 只能告诉你“现在是什么样”，无法证明改动真的有效。

### 2. 先校验正确性

错误的程序可以非常快。优化前后都要检查输出误差，尤其是更换数据精度、修改并行归约顺序或融合 Kernel 时。

### 3. 不要从第一轮开始采集

首轮常包含上下文初始化、模块加载、JIT 编译和缓存预热。如果工具支持 delay、capture range 或 NVTX 类范围，尽量只采集稳定迭代。

## 三、一条固定的性能排查路线

无论 MUSA 还是 CUDA，都可以按以下顺序：

```text
0. 建立稳定基线并校验正确性
                ↓
1. System Timeline：CPU 还是 GPU 慢？
                ↓
2. Timeline：GPU 在计算、拷贝、等待，还是空闲？
                ↓
3. Kernel Summary：哪些 Kernel 的总耗时最大？
                ↓
4. Compute Profiler：热 Kernel 是计算、访存还是 latency-bound？
                ↓
5. 找到证据后只改一类问题
                ↓
6. 重新测量端到端性能，与基线对比
```

后面就按这六步走一遍。

## 四、第一阶段：用 System Profiler 看全局

### 1. MUSA：Moore Perf System

先确认工具和 GPU 环境：

```bash
msys --version
msys --help
mthreads-gmi
```

用默认配置采集应用：

```bash
msys profile -o baseline ./my_app --app-arg value
```

运行后得到 `baseline.msys-rep`。可以在 Moore Perf System GUI 中通过“文件 → 打开”查看，也可以用 CLI 生成统计：

```bash
msys stats baseline.msys-rep
```

长时间训练不要全程采集。可根据当前版本 `msys profile --help` 使用 delay / duration 选项，例如只采集稳定阶段的 10 秒：

```bash
msys profile --delay=20 --duration=10 --trace=musa -o steady ./my_app
```

> Moore Perf System 的参数会随版本演进。实机上以 `msys profile --help` 为准；最不容易出错的起点始终是 `msys profile -o <name> <application>`。

### 2. CUDA：Nsight Systems

先检查环境：

```bash
nsys --version
nsys status --environment
nvidia-smi
```

对普通 CUDA 应用：

```bash
nsys profile --trace=cuda,nvtx,osrt -o baseline ./my_app --app-arg value
```

对 Python / PyTorch 脚本：

```bash
nsys profile --trace=cuda,nvtx,osrt,cudnn,cublas -o train python train.py
```

会生成 `baseline.nsys-rep` 或 `train.nsys-rep`。使用 `nsys-ui` 打开报告，或先在命令行查看摘要：

```bash
nsys stats baseline.nsys-rep
```

如果报告太大，优先限制采集时长，或者使用 NVTX 标记需要的代码段，而不是一开始就关闭大量关键轨道。

## 五、打开 Timeline 后先看哪里？

不要一打开就放大某个细小 Kernel。按以下顺序查看。

![System Profiler Timeline 阅读示意图](/img/profiler-timeline-guide.svg)

上图中每个彩色矩形代表一段工作，左右位置是开始与结束时间，长度就是耗时。不同轨道纵向对齐后，可以看出“CPU 做了什么”和“GPU 同一时刻在做什么”。

新手先学会三个动作就够了：

1. **横向看连续性**：GPU Kernel 是一个接一个，还是中间有长时间空白？
2. **纵向找对应关系**：GPU 空白的同一时段，CPU 是在准备数据、同步，还是也在空闲？
3. **放大后再看名字**：先找形状和规律，再点击事件看 Kernel / API 名称和精确耗时。

### 第 1 看：选择有代表性的稳定区间

找到预热结束后的几个迭代，放大到能看清每个 iteration。先不看首轮，也不要将整个几小时的任务都当成一个区间。

### 第 2 看：GPU 轨道是忙还是空？

| Timeline 现象 | 初步判断 | 下一步 |
| :--- | :--- | :--- |
| GPU Kernel 几乎连续排满 | GPU 可能是主要瓶颈 | 查 Kernel Summary，找总耗时最大的 Kernel |
| GPU 中间有大量空洞 | GPU 在等 CPU、数据、同步或 I/O | 对齐 CPU API、DataLoader、锁和同步轨道 |
| Memcpy 占比很大 | Host/Device 传输或设备内拷贝可能是瓶颈 | 检查方向、大小、频率与是否重叠 |
| 大量极短 Kernel | 启动开销或算子过碎 | 考虑融合、Graph 或增大每次工作量 |
| 多个 Stream 却没有重叠 | 存在依赖、隐式同步或资源已饱和 | 检查 Event、默认流和同步 API |

### 第 3 看：CPU API 调用和 GPU 工作是否对得上

异步 Kernel 启动在 CPU 上可能只需要几微秒，GPU 上却会执行更久。不要把 Runtime API 条形的长度当成 Kernel 时间。

特别留意以下 API：

- `musaDeviceSynchronize` / `cudaDeviceSynchronize`；
- 同步 Memcpy；
- Stream / Event 同步；
- 频繁的内存申请和释放；
- CPU 端长时间锁等待或数据加载。

它们本身不一定是错误，但若处于每轮必经路径上，就可能破坏并发和重叠。

### 第 4 看：Kernel Summary 按“总时间”排序

优化价值大致取决于：

$$\text{Total Cost}=\text{Average Duration}\times\text{Call Count}$$

一个单次 2 ms、只调用一次的 Kernel，可能不如一个单次 30 μs、调用十万次的 Kernel 值得优化。因此先按 Total Time 排序，再同时看 Average Time 和 Count。

选择前 1～3 个热 Kernel 进入下一阶段，不要同时分析几百个 Kernel。

#### 一个小例子：该选谁？

| Kernel | 平均时间 | 调用次数 | 总时间 | 优先级 |
| :--- | ---: | ---: | ---: | :--- |
| A | 2 ms | 1 | 2 ms | 低 |
| B | 0.2 ms | 100 | 20 ms | 高 |
| C | 0.03 ms | 1000 | 30 ms | 最高，但先考虑融合 / 启动开销 |

只看“单次最慢”会选 A，但真正最占时的是 C。性能优化要减少总时间，不是参加“最慢的单次调用”比赛。

## 六、第二阶段：用 Compute Profiler 深挖 Kernel

Compute Profiler 会通过硬件计数器采集详细指标。许多指标无法在一次运行中同时采集，工具会重放 Kernel 多次。因此报告采集比原程序慢很多属于正常现象。

### 1. MUSA：Moore Perf Compute

先查看当前版本提供的 Section 和 Metric：

```bash
mcu --version
mcu --list-sections
mcu --list-metrics
```

对一个小型可重现程序做首次采集：

```bash
mcu -o baseline.mcu-rep ./my_app
```

只采集 System Profiler 中找到的热 Kernel：

```bash
mcu -k regex:"hot_kernel_name" -o hot_kernel.mcu-rep ./my_app
```

或者只收集少量 Section，逐步加深：

```bash
mcu --sections SpeedOfLight,LaunchStats \
    -k regex:"hot_kernel_name" \
    -o first_pass.mcu-rep \
    ./my_app
```

常见 Section 的用途：

| Section | 要回答的问题 |
| :--- | :--- |
| SpeedOfLight | 计算和内存两边，哪边更接近上限？ |
| LaunchStats | Grid / Block 配置和资源使用是否限制并行度？ |
| MemoryWorkloadAnalysis | 流量在哪层内存，访存模式是否高效？ |
| Occupancy | 有多少 Warp 能同时驻留，被什么资源限制？ |
| Warp State / Scheduler | Warp 大部分时间在执行还是等待？ |

Section 名称可能随 Moore Perf Compute 版本和目标 GPU 改变，所以一定先用 `--list-sections`。

### 2. CUDA：Nsight Compute

先检查工具：

```bash
ncu --version
ncu --list-sets
ncu --list-sections
```

首次对目标程序采集基础报告：

```bash
ncu -o baseline ./my_app
```

使用 Kernel 名称正则只采集热点，并限制采集次数：

```bash
ncu --kernel-name regex:"hot_kernel_name" \
    --launch-count 1 \
    --set full \
    -o hot_kernel \
    ./my_app
```

若 Kernel 名字很复杂，可先用 `--set basic` 收集少量数据确认名称，再加过滤。报告文件为 `.ncu-rep`，用以下命令打开：

```bash
ncu-ui hot_kernel.ncu-rep
```

Nsight Systems 的 Timeline 中也可对 Kernel 右键，生成相应的 Nsight Compute 分析入口或命令。

## 七、Compute 报告打开后怎么看？

这里同样不按指标名字从上到下看，而是按问题树查。

![Compute Profiler 新手决策树](/img/compute-profiler-decision-tree.svg)

打开 Compute 报告时，你可能会看到很多红色、黄色警告。颜色只是工具的提示，不是判决书。一个红色指标只表示“这个值值得看”，不表示它就是当前耗时的主因。

每次打开报告先写下一句问题，例如“这个 Kernel 是不是在等显存？”，然后只找能支持或反驳它的数据。这会比从上往下翻完所有 Section 高效得多。

### 第 1 问：这个 Kernel 规模足够大吗？

先看 Launch Statistics：

- Grid 里有多少 Block；
- 每个 Block 有多少 Thread；
- Block 大小是否与目标 GPU 的 Warp Size 匹配；
- 是否有足够多的 Block 分配到所有 MP / SM。

如果全部 GPU 只得到几个 Block，后面的带宽和计算指标都不会高。这不是因为带宽或算力太慢，而是根本没有足够工作喂饱 GPU。

### 第 2 问：计算还是内存更忙？

看 Speed of Light 或 Roofline：

- 计算利用率高、点位于 Roofline 拐点右侧并接近水平屋顶：优先考虑 Compute-bound；
- 内存吞吐高、点在拐点左侧并接近带宽斜线：优先考虑 Memory-bound；
- 计算和带宽都很低：不要强行二分，转向检查并行度、latency、同步和 Warp Stall。

具体判断方法见本系列第 3 篇《从 Roofline 图判断 Compute-bound 与 Memory-bound》。

### 第 3 问：如果是 Memory-bound，卡在哪一层？

打开 Memory Workload Analysis，按数据流动的方向看：

```text
线程请求 → L1 / Shared → L2 → Device Memory
```

重点问四件事：

1. **哪一层吞吐率接近上限？**
2. **L1 / L2 命中率是否符合预期？**
3. **有效请求产生了多少额外内存事务？**
4. **读写流量是否与算法估算一致？**

常见现象与处理：

| 现象 | 可能原因 | 优化方向 |
| :--- | :--- | :--- |
| Device Memory 带宽高 | 数据复用少 | Tiling、Kernel 融合、减少中间结果 |
| 实际事务明显多于有效数据 | 访存不合并 | 让相邻线程访问相邻地址，调整数据布局 |
| Shared Memory 效率低 | Bank Conflict | 调整索引、padding 或布局 |
| Cache Hit Rate 低 | 局部性差或工作集过大 | 分块、改变遍历顺序、提高复用 |

### 第 4 问：Occupancy 是否限制了隐藏延迟的能力？

先看 Achieved Occupancy，再看限制因素：

- Registers per Thread；
- Shared Memory per Block；
- Threads / Warps per Block；
- 同时驻留的 Block 数。

但不要把 100% Occupancy 当成目标。使用更多寄存器可能降低 Occupancy，却避免了慢速的 Local Memory Spill，最终反而更快。正确问法是：**当前 Occupancy 是否低到无法提供足够可执行 Warp？**

### 第 5 问：Warp 在等什么？

当计算利用率、带宽和 Occupancy 都不能直接解释问题时，看 Scheduler / Warp State。

| 等待类型 | 通常意味着什么 | 检查方向 |
| :--- | :--- | :--- |
| Long Scoreboard / Memory Dependency | 等待长延迟内存数据 | Cache miss、数据复用、访存合并、预取 |
| Short Scoreboard | 等待片上数据或较短依赖 | Shared Memory、MIO 或寄存器依赖 |
| Barrier | 等待同 Block 其他线程 | 负载不均、不必要的屏障 |
| Not Selected | 可执行 Warp 多于调度能力 | 可能不是问题，应结合计算吞吐看 |
| Branch / Divergence | Warp 内执行路径不一致 | 调整数据分组、减少热路径分支 |
| Instruction Dependency | 连续指令彼此依赖 | 增加 ILP、展开独立累加器 |

不要见到某个 Stall 比例高就直接优化它。首先确认调度器确实经常无指令可发射；否则某些 Warp 等待的同时，其他 Warp 可能已经将执行单元填满。

用人话说，Warp Stall 像是记录每个工人“为什么暂时没干活”：

- 有人在等仓库送材料（Memory Dependency）；
- 有人在等同组其他人到齐（Barrier）；
- 有人的下一步依赖上一步结果（Instruction Dependency）；
- 也有人已准备好，但这个周期调度器选了别人（Not Selected）。

工厂不会因为某个工人在等待就停产。只有当大量工人同时等待，导致设备真的空转时，这个 Stall 才是优先瓶颈。

## 八、常见症状的定位模板

### 症状 1：GPU 利用率低

```text
GPU 时间线有空洞吗？
├── 有 → 对齐 CPU 轨道，检查数据加载、同步、锁、I/O 和频繁启动
└── 没有 → Kernel 一直在跑，但单个 Kernel 资源利用低
          ├── Grid 太小 → 并行度不足
          ├── Occupancy 低 → 查寄存器、Shared Memory 和 Block Size
          └── Warp 大量等待 → 查延迟和依赖
```

### 症状 2：Memcpy 很多

```text
拷贝是否必要？
├── 不必要 → 去掉中间往返拷贝，重用 Device Buffer
└── 必要
    ├── 没有和计算重叠 → Async Copy + Stream + Pinned Host Memory
    ├── 每次很小 → 合并成更大传输
    └── 带宽低 → 检查 Pinned Memory、拓扑与传输方向
```

### 症状 3：大量小 Kernel

先在 System Timeline 中看单次 Kernel 时间和间隔。若大量 Kernel 只执行几微秒，且 CPU 启动成本与 GPU 执行时间同量级，优先考虑：

- Kernel Fusion；
- Graph 减少重复启动开销；
- 合并 Batch 或每个 Kernel 处理更多数据；
- 删除无意义的同步和内存操作。

### 症状 4：换了更多 GPU 却没有线性加速

先用 System Profiler 对比单卡和多卡时间线：

- 通信 Kernel / Collective 占比增加了多少；
- 各 GPU 是否在同时开始和结束计算；
- 是否某一张卡更慢，导致其他卡等待；
- 通信与计算是串行还是重叠；
- 问题规模是否大到足以分摊额外通信开销。

## 九、如何让报告更易读？

### 1. 给业务阶段加标记

只有 Kernel 名称时，很难知道它属于前向、反向、优化器还是数据预处理。CUDA 可使用 NVTX 标记范围；MUSA 请使用当前 SDK / Moore Perf 版本提供的标记或 MUSA API Trace 能力。

标记后的 Timeline 应该能回答：

```text
Iteration 42
├── DataLoader
├── H2D
├── Forward
│   ├── Attention
│   └── MLP
├── Backward
├── AllReduce
└── Optimizer
```

### 2. 为热 Kernel 准备最小可复现程序

大型训练程序重放一个 Kernel 可能非常慢，也会受随机性和数据依赖影响。尽量提取一个保留相同 shape、dtype 和访存模式的 microbenchmark，专门用于 Compute Profiler 和参数扫描。

## 十、性能优化的正确闭环

每轮只改一类问题，并记录：

| 项目 | 内容 |
| :--- | :--- |
| Hypothesis | 我认为性能被什么限制？ |
| Evidence | Timeline 和 Compute 报告的哪些指标支持这个判断？ |
| Change | 我只修改了什么？ |
| Kernel Result | 目标 Kernel 变快了多少？ |
| End-to-End Result | 真实业务端到端变快了多少？ |
| Correctness | 输出误差是否仍在允许范围？ |

优化后只看 Compute Profiler 不够。某个 Kernel 变快 50%，如果它只占端到端时间的 2%，整体收益仍然很小。最后必须回到 `msys` / `nsys` 和真实基准中复测。

## 十一、新手最容易犯的错误

1. **只看 GPU Utilization 百分比**：它只说明某个采样窗口中 GPU 有活动，不说明计算、带宽或执行单元已高效利用。
2. **只看单次最慢 Kernel**：应按总时间排序，同时看次数和平均时间。
3. **一次收集全部 Kernel 的全部指标**：报告巨大、重放缓慢，而且失去焦点。
4. **把 Profiler 中的重放时间当成真实耗时**：真实时间看基准和 System Timeline，Compute Profiler 主要用来解释 Kernel。
5. **看到低 Occupancy 就盲目降寄存器**：可能造成 Spill，反而更慢。
6. **看到某个 Stall 高就立即修它**：需要先确认这种等待真的使调度器无法发射指令。
7. **优化 Kernel 却不复测端到端**：局部收益可能被其他阶段抵消。

## 十二、最小可执行清单

第一次学习时，只做下面这些就够了：

```text
□ 固定输入，预热后得到端到端基线
□ 用 msys / nsys 采集 5～20 秒稳定区间
□ 在 Timeline 中找 GPU 空洞、Memcpy、同步和小 Kernel
□ 在 Kernel Summary 中按 Total Time 排序
□ 选一个热 Kernel，用 mcu / ncu 加名称过滤采集
□ 先看 Launch Stats，再看 Compute vs Memory
□ 若两者都低，查 Occupancy 和 Warp Stall
□ 写下一个可被数据验证的优化假设
□ 只改一件事，重新测量 Kernel 和端到端性能
```

如果不知道下一步看什么，回到这个口诀：

> **System 工具找到“哪里慢”，Compute 工具解释“为什么慢”；先看规模，再看计算与内存，两边都不忙才看等待。**

## 十三、建议的第一次练习

不要拿一个训练几小时的大模型作为第一个 Profiler 练习。选一个可在 5～30 秒内结束、会重复执行同一组 Kernel 的小程序，然后完成下面三个任务：

### 练习 A：只找时间线的空洞

1. 用 `msys profile` 或 `nsys profile` 采集报告。
2. 在 GPU 轨道中找一个大于相邻 Kernel 时间的空洞。
3. 纵向对齐 CPU 轨道，写下空洞时 CPU 正在做什么。

### 练习 B：找到总耗时最大的 Kernel

1. 打开 Kernel Summary。
2. 分别按 Average Duration 和 Total Time 排序。
3. 记录两种排序的第一名是否相同，并解释原因。

### 练习 C：只分析一个 Kernel

1. 用名称过滤让 `mcu` / `ncu` 只采集一个热 Kernel。
2. 先写下 Grid / Block 配置。
3. 再记录 Compute 与 Memory 吞吐哪个更高。
4. 最后只选一个最需要补充的证据：Memory Workload、Occupancy 或 Warp State。

做完这三个练习，你就已经完成了一次完整、可重复的 GPU 性能分析，而不只是“把 Profiler 打开看了一遍”。

## 参考资料

- [摩尔线程 Moore Perf System 用户指南](https://docs.mthreads.com/mooreperf/mooreperf-doc-online/moore_perf_system/user_guide/)
- [摩尔线程 Moore Perf Compute 用户指南](https://docs.mthreads.com/mooreperf/mooreperf-doc-online/moore_perf_compute/historic_version/v1.2/user_guide/)
- [摩尔线程 MUSA 性能优化快速开始](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/performance_tuning/quickstart_optimization/)
- [NVIDIA Nsight Systems User Guide](https://docs.nvidia.com/nsight-systems/UserGuide/)
- [NVIDIA Nsight Compute CLI](https://docs.nvidia.com/nsight-compute/NsightComputeCli/)
- [NVIDIA Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/)
- [极客教程：Nsight Systems 与 Nsight Compute 双工具工作流](https://geek-doc.cn/chip-design/intermediate/nsight-performance-analysis)
- [博客园：NVIDIA Kernel 级性能分析工具 Nsight Compute 入门详解](https://www.cnblogs.com/zhaoweiwei/p/19058528/NsightCompute)
