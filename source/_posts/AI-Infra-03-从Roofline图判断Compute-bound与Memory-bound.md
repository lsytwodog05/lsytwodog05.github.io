---
title: AI Infra 03：从 Roofline 图判断 Compute-bound 与 Memory-bound
categories:
  - AI-Infra
  - MUSA
tags:
  - AI Infra
  - MUSA
  - GPU
  - Roofline
  - 性能优化
description: 从屋顶线为什么“先斜后平”出发，逐步学会判断 GPU Kernel 是 Compute-bound 还是 Memory-bound，并避免常见误判。
abbrlink: 44988
date: 2026-10-06 12:00:00
---

> 这是 AI Infra 专栏的第 3 篇笔记。本文集中回答一个问题：看到那条“先斜着上升、后来变平”的 Roofline 曲线时，怎样判断 Kernel 是被计算还是被内存限制？

![Roofline 模型中的 Memory-bound 与 Compute-bound 区域](/img/roofline-model.svg)

## 一、先记住最简单的结论

Roofline 的拐点将图分为两部分：

- **点在拐点左侧**：算术强度低，属于 **Memory-bound 区域**。
- **点在拐点右侧**：算术强度高，属于 **Compute-bound 区域**。

可以用一句话记忆：

> **看横坐标和拐点的关系：左边缺数据，右边缺算力。**

但这只是“模型判断”。一个实测点即使位于左区，也可能由于延迟、Occupancy 或并行度不足而远低于斜线。所以后面还要看它是否真的“撞上屋顶”。

## 二、两个坐标轴到底表示什么？

### 1. 横轴：算术强度

算术强度（Arithmetic Intensity，AI）表示从某层内存搬运每个字节时，做了多少浮点运算：

$$I=\frac{\text{FLOPs}}{\text{Bytes Transferred}}$$

单位是 FLOP/Byte。

- $I$ 小：数据搬运很多，计算很少。
- $I$ 大：一份数据被反复利用，搬运一次后做了很多计算。

例如对 FP32 向量做 `y[i] = a * x[i] + y[i]`：

- 读取 `x[i]`：4 Byte；
- 读取 `y[i]`：4 Byte；
- 写回 `y[i]`：4 Byte；
- 一次乘法和一次加法：按 2 FLOPs 计。

忽略缓存、write allocate 等细节时：

$$I\approx\frac{2}{12}=0.167\ \text{FLOP/Byte}$$

这是很低的算术强度，因此 SAXPY 通常更容易受内存带宽限制。

### 2. 纵轴：实际计算性能

纵轴表示每秒实际完成多少运算：

$$P_{achieved}=\frac{\text{FLOPs}}{\text{Execution Time}}$$

单位通常是 GFLOP/s 或 TFLOP/s。同一个 Kernel 的运算量固定时，运行时间越短，图上的点就越高。

Roofline 的横纵轴通常都是对数坐标。所以图上看起来一样的距离，实际可能代表 $10\times$ 甚至 $100\times$ 的差距。

## 三、为什么屋顶线“先斜后平”？

Kernel 的可达性能同时受两个上限约束：

$$P_{attainable}=\min(P_{peak},\ B_{peak}\times I)$$

其中：

- $P_{peak}$：GPU 在某种数据类型和指令路径下的计算峰值；
- $B_{peak}$：选定内存层次的带宽上限；
- $I$：Kernel 的算术强度。

### 1. 左侧为什么是斜线？

在算术强度很低时，$B_{peak}\times I$ 小于 $P_{peak}$，因此：

$$P_{attainable}=B_{peak}\times I$$

如果算术强度翻倍，可达计算性能也翻倍，因此形成一条上升斜线。

这一阶段像是一家厨房“食材送不过来”：厨师再快也没用，改善送菜速度或让一批食材多做几道菜才能提速。

### 2. 右侧为什么是水平线？

当算术强度足够高，$B_{peak}\times I$ 超过 $P_{peak}$ 后：

$$P_{attainable}=P_{peak}$$

此时数据供应已经充足，限制来自计算单元每秒最多能执行的运算数。继续提高算术强度，上限也不再上升，因此是水平线。

这时厨房里食材已经堆满，瓶颈变成了厨师的烹饪速度。

## 四、拐点是怎样算出来的？

在拐点（Ridge Point）上，内存上限和计算上限刚好相等：

$$B_{peak}\times I^*=P_{peak}$$

所以拐点的算术强度为：

$$I^*=\frac{P_{peak}}{B_{peak}}$$

假设一张 GPU 对目标数据类型的峰值是 20 TFLOP/s，实测显存带宽是 800 GB/s：

$$I^*=\frac{20\times10^{12}}{800\times10^9}=25\ \text{FLOP/Byte}$$

因此：

- Kernel 的 $I<25$ FLOP/Byte：落在拐点左侧，模型认为它处于 Memory-bound 区域；
- Kernel 的 $I>25$ FLOP/Byte：落在拐点右侧，模型认为它处于 Compute-bound 区域。

这个分界值不是通用常数。换一张 GPU、换一种数值精度，甚至换一个实际运行频率，$P_{peak}$ 和 $B_{peak}$ 都可能改变，拐点也会跟着移动。

## 五、实际看图时的四步判断法

### 第 1 步：确认看的是哪条屋顶

先看图使用的数据类型和执行路径：FP32、FP16、BF16、INT8，还是矩阵 / Tensor 计算。用 FP32 屋顶分析 Tensor Core 类路径，结论会失真。

再看斜线对应哪一层存储：DRAM、L2 还是 L1。“内存瓶颈”并不一定发生在显存，也可能发生在某一级缓存。

### 第 2 步：看点在拐点左边还是右边

这一步判断“在当前算术强度下，哪个硬件上限更低”：

```text
AI < Ridge Point  →  带宽上限更低  →  Memory-bound 区域
AI > Ridge Point  →  计算上限更低  →  Compute-bound 区域
```

### 第 3 步：看点离对应的屋顶有多远

这是最容易被忽略的一步。

- 点在左边且接近斜线：内存带宽确实已接近极限，是典型 Memory-bound。
- 点在右边且接近水平线：计算单元吞吐已接近极限，是典型 Compute-bound。
- 点远低于屋顶：只凭左右位置还不能断言实际性能已被该资源饱和。

图中的 C 点虽然在左区，但它离带宽斜线很远。这时不能直接说“显存带宽打满了”；它可能是小 Kernel 启动开销、访存延迟、不规则访问、低 Occupancy、分支发散或依赖链限制。

### 第 4 步：用计数器验证，不要只凭图形

对于疑似 Memory-bound 的 Kernel，继续检查：

- DRAM / L2 / L1 实际吞吐占可达带宽的比例；
- Cache Hit Rate 与实际字节流量；
- Warp 是否大量等待内存；
- 访存是否合并，是否存在 Bank Conflict。

对于疑似 Compute-bound 的 Kernel，继续检查：

- 目标计算管线的利用率；
- 是否真正使用了预期的向量 / 矩阵指令；
- 指令混合中是否存在转换、整数、特殊函数等其他瓶颈；
- 是否有足够的指令级并行来填满计算管线。

## 六、两个完整算例

继续使用上面的假设硬件：

- $P_{peak}=20$ TFLOP/s；
- $B_{peak}=800$ GB/s；
- $I^*=25$ FLOP/Byte。

### 例 1：算术强度为 2 FLOP/Byte

内存带宽给出的上限：

$$P_{memory}=800\ \text{GB/s}\times2\ \text{FLOP/Byte}=1.6\ \text{TFLOP/s}$$

取两个上限的较小值：

$$P_{attainable}=\min(20,1.6)=1.6\ \text{TFLOP/s}$$

即使计算单元能做 20 TFLOP/s，内存也只能供给足够支持 1.6 TFLOP/s 的数据，因此该 Kernel 位于 Memory-bound 区域。

如果实测只有 0.3 TFLOP/s，说明它还没有接近 1.6 TFLOP/s 的带宽屋顶，需要继续查低并行度、访存效率和延迟等原因。

### 例 2：算术强度为 100 FLOP/Byte

$$P_{memory}=800\ \text{GB/s}\times100\ \text{FLOP/Byte}=80\ \text{TFLOP/s}$$

$$P_{attainable}=\min(20,80)=20\ \text{TFLOP/s}$$

内存能提供的数据已足够支持 80 TFLOP/s，但计算单元最多只能完成 20 TFLOP/s，因此该 Kernel 位于 Compute-bound 区域。

## 七、判断后应该怎么优化？

### Memory-bound 的优化方向

目标是减少慢内存流量、提高有效带宽，或者增加每字节数据完成的有效计算：

- 让相邻线程访问相邻地址，促进合并访问；
- 通过 Tiling 把重复使用的数据留在共享内存或缓存；
- 融合相邻 Kernel，避免中间结果反复写回显存；
- 在精度允许时使用更窄的数据类型；
- 减少不必要的拷贝、转置和临时数组。

这些优化可能让实测点向上移（带宽利用更好），也可能让它向右移（算术强度增大）。

### Compute-bound 的优化方向

目标是减少指令数、使用更高吞吐的计算路径，并让计算单元持续有工可做：

- 使用 muBLAS、muDNN 等高性能库中的优化算子；
- 在精度允许时选择 FP16、BF16 等更高吞吐的路径；
- 减少分支发散、冗余计算和数据类型转换；
- 提高指令级并行，减少连续依赖；
- 根据实测调整 Block Size、寄存器和共享内存使用。

## 八、五个常见误区

### 误区 1：在左边就等于带宽已打满

不对。左边只表明在这个算术强度下，带宽屋顶比计算屋顶低。只有点接近斜线，且性能计数器也证明某层带宽接近饱和时，才能说是带宽饱和。

### 误区 2：Memory-bound 只能买带宽更高的 GPU

不对。程序可以通过数据复用、缓存友好访问和 Kernel 融合减少实际显存流量，把点向右和向上移。

### 误区 3：Compute-bound 就已经优化到最好

不对。一个点可以处于右区却远低于水平屋顶。这意味着理论上计算上限更低，但实现中还可能存在指令路径、依赖链或并行度问题。

### 误区 4：算术强度是算法永久不变的属性

不完全对。理论 FLOP 数可能不变，但实际从 DRAM、L2 和 L1 看到的字节流量不同；输入尺寸、缓存命中、融合和 Tiling 都会改变实测算术强度。

### 误区 5：用产品宣传页的峰值画图就足够

理论峰值是很好的上界，但它可能依赖频率、数值精度和特定指令。工程分析中更可操作的方法是配合微基准获得实测带宽和可达计算吞吐，画出 Empirical Roofline。

## 九、放到 MUSA 性能分析中

在 MUSA 开发中，可以按以下流程使用 Roofline 思路：

```text
Moore Perf System 观察端到端 Timeline
                  ↓
找到占时最多或调用频繁的 Kernel
                  ↓
Moore Perf Compute 采集 Kernel 计算、访存和 Occupancy 指标
                  ↓
估算 / 测量 FLOPs、字节流量和实际执行时间
                  ↓
确定所用屋顶的精度、内存层次和硬件上限
                  ↓
判断区域 + 与屋顶的距离 + 计数器验证
```

不要把 Roofline 当作一个只输出“Memory”或“Compute”的二分类器。它更有价值的用法是：告诉我们当前最低的理论上限是什么，实际性能距这个上限还有多远，下一步应该查哪类证据。

## 十、最终判断口诀

```text
1. 先看横轴：点在拐点左还是右？
2. 再看纵向距离：它真的接近对应屋顶吗？
3. 最后看硬件计数器：带宽或计算管线真的饱和吗？
```

- **拐点左边 + 贴近斜线 + 带宽接近饱和**：有力证据表明 Memory-bound。
- **拐点右边 + 贴近平线 + 目标计算管线接近饱和**：有力证据表明 Compute-bound。
- **离屋顶很远**：先不要急着二分，继续检查 latency、Occupancy、同步、分支和访存效率。

## 参考资料

- [摩尔线程 MUSA 性能优化快速开始](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/performance_tuning/quickstart_optimization/)
- [NVIDIA Nsight Compute Profiling Guide：Roofline Charts](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html#roofline-charts)
- [Berkeley Lab：The Roofline Model](https://amcr.lbl.gov/departments/computer-science-department/ppan/roofline-performance-model/)

