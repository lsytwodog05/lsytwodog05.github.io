---
title: AI Infra 01：并行程序的基本概念与常用指标
categories:
  - AI-Infra
  - MUSA
tags:
  - AI Infra
  - MUSA
  - GPU
  - 并行计算
description: 从串行、并行与并发出发，建立 GPU 并行程序的性能语言：延迟、吞吐量、加速比、并行效率、带宽、算术强度与占用率。
abbrlink: 4873
date: 2026-10-06 10:00:00
---

> 这是 AI Infra 专栏的第 1 篇笔记。本文先建立一套描述并行程序的共同语言，后续再把这些概念落到摩尔线程 MUSA 的 Kernel 编写和性能优化上。

## 学习参考专栏

本系列的学习过程重要参考了杜子源的 [CUDA 学习之路](https://dlog.com.cn/columns/cuda/) 专栏。该专栏从 GPU 并行编程基础出发，逐步深入到逐元素算子、Reduce、Softmax、Normalization 和矩阵乘等主题，适合结合本系列对照学习。

## 一、为什么 AI Infra 离不开并行计算？

深度学习中的矩阵乘、卷积、Attention 和集合通信，都会对大量数据执行结构相似的操作。如果一次只处理一个元素，数据规模稍大就会耗费很长时间。GPU 的思路是把问题拆成许多相互独立或只需少量协作的任务，再用大量线程同时执行。

可以先区分三个概念：

| 概念 | 关心的问题 | 例子 |
| :--- | :--- | :--- |
| 串行（Serial） | 任务按顺序一个接一个执行 | 单线程循环遍历数组 |
| 并发（Concurrency） | 多个任务在同一时段中都在推进 | CPU 在多个请求之间切换 |
| 并行（Parallelism） | 多个任务在同一时刻真正同时执行 | GPU 的数千个线程同时处理数组元素 |

并发是组织任务的方式，并行是执行任务的方式。实际系统往往同时存在两者。

## 二、并行从哪里来？

### 1. 数据并行

对不同数据执行同一种操作。例如向量相加中，每个输出元素都可以独立计算：

$$C_i=A_i+B_i$$

这是 GPU 最擅长的模式，可以让一个线程负责一个或多个元素。

### 2. 任务并行

同时执行不同种类的任务。例如一个流执行计算，另一个流传输下一批数据，用通信和计算的重叠减少等待。

### 3. 流水线并行

将任务分成多个阶段，不同数据批次同时处于不同阶段。大模型训练中的 Pipeline Parallelism 就是典型例子。

### 4. 模型并行与数据并行

在多卡训练中，“数据并行”还特指每张卡保存一份模型副本、处理不同样本；“模型并行”则把同一个模型拆到多张卡上。两者都会引入额外通信，并不是卡越多就一定越快。

## 三、GPU 程序的基本执行模型

MUSA 采用 Host/Device 异构编程模型：CPU 是 Host，GPU 是 Device。Host 负责准备数据、启动 Kernel 和协调执行，Device 使用大量线程执行 Kernel。

MUSA 将线程组织为三层：

```text
Grid（一次 Kernel 启动）
├── Block 0
│   ├── Thread 0
│   ├── Thread 1
│   └── ...
├── Block 1
└── ...
```

- **Thread**：编程模型中的最小执行单元，拥有自己的索引和寄存器状态。
- **Block**：一组可以通过共享内存交换数据、通过屏障同步的线程。
- **Grid**：一次 Kernel 启动中的所有 Block。
- **Warp**：硬件实际调度和执行的一组线程，属于 SIMT（单指令多线程）模型。

一个 Block 必须能够独立执行，不能依赖其他 Block 的执行先后顺序。这一约束让同一份程序可以自动适配不同数量的硬件计算单元。

> **注意**：Warp 宽度是硬件属性，不应在可移植代码中写死。摩尔线程官方文档列出的不同产品可能采用不同 Warp 宽度，应通过设备属性获取实际值。

## 四、怎样判断“变快了”？

### 1. 延迟与吞吐量

- **延迟（Latency）**：完成一次任务需要多久。在线推理常关心首 Token 延迟和单 Token 延迟。
- **吞吐量（Throughput）**：单位时间完成多少工作，例如 samples/s、tokens/s 或 requests/s。

二者不等价。增大 Batch Size 往往可以提高吞吐量，却可能增加单个请求的排队和处理延迟。

### 2. 加速比

设串行版本的执行时间为 $T_1$，使用 $p$ 个处理单元时的时间为 $T_p$，则：

$$S_p=\frac{T_1}{T_p}$$

例如 CPU 串行版需要 100 ms，GPU 版需要 10 ms，加速比为 $10\times$。比较时必须使用相同输入、相同精度和相同正确性标准。

### 3. 并行效率

并行效率衡量处理资源有多少真正转化成了加速：

$$E_p=\frac{S_p}{p}$$

若用 8 张卡只得到 $4\times$ 加速，并行效率就是 50%。损失通常来自通信、同步、负载不均和未并行化的串行部分。

### 4. Amdahl 定律

若程序中可并行的比例为 $f$，使用 $p$ 个处理单元时，理论加速比上限为：

$$S_p=\frac{1}{(1-f)+\frac{f}{p}}$$

当 95% 可并行时，即使并行资源无限，总加速比也不会超过 $20\times$。所以优化不只是“再加一张卡”，还要找到关键路径上的串行瓶颈。

## 五、GPU 性能的常用指标

### 1. 计算吞吐量（FLOPS）

FLOPS 表示每秒可完成的浮点运算数。需要区分：

- **理论峰值**：根据硬件单元数、频率和每周期运算数估算。
- **实测吞吐量**：用实际完成的运算量除以时间。

不同数值精度（FP32、FP16、BF16、INT8 等）的峰值不能直接混比，稀疏算力和稠密算力也应分开。

### 2. 内存带宽

带宽表示单位时间可以搬运多少数据，常用 GB/s。

$$\text{Effective Bandwidth}=\frac{\text{Bytes Read}+\text{Bytes Written}}{\text{Time}}$$

理论带宽是硬件上限，有效带宽是 Kernel 真正实现的值。访存不合并、重复搬运和随机访问都会让有效带宽降低。

### 3. 算术强度与 Roofline

算术强度（Arithmetic Intensity）表示每从内存搬运一字节数据，执行了多少浮点运算：

$$I=\frac{\text{FLOPs}}{\text{Bytes}}$$

Roofline 模型给出了性能上限：

$$P\leq\min(P_{peak},\ B_{peak}\times I)$$

- 算术强度低：通常是 **Memory-bound**，应关注访存合并、数据复用和传输。
- 算术强度高：更可能是 **Compute-bound**，应关注指令吞吐、精度和计算单元利用率。

### 4. Occupancy（占用率）

Occupancy 是计算单元上活跃 Warp 数与硬件允许的最大活跃 Warp 数之比。它反映了隐藏访存延迟的潜力，但不是越高越好的终极目标。

Occupancy 可能受以下资源限制：

- 每个线程使用的寄存器数；
- 每个 Block 使用的共享内存；
- Block 的线程数；
- 硬件允许同时驻留的 Block 和 Warp 上限。

很多 Kernel 在 Occupancy 达到一定程度后就不再加速，因此它更适合作为诊断指标，而不是单独的优化目标。

### 5. 扩展性

- **强扩展（Strong Scaling）**：固定总问题规模，增加资源后能加速多少。
- **弱扩展（Weak Scaling）**：资源增加时按比例增加问题规模，观察执行时间能否保持稳定。

多卡性能报告应明确说明测的是哪一种，否则“线性扩展”很容易被误解。

## 六、性能测量的常见坑

1. **GPU 是异步执行的**：只测量 Kernel 启动 API 的 CPU 耗时，通常会严重低估真实时间。应使用 GPU Event，或在 CPU 计时前后显式同步。
2. **首次运行有额外开销**：可能包含上下文初始化、模块加载和缓存预热，应先 warm-up 再重复测量。
3. **只报平均值会隐藏抖动**：在线系统应同时报告 P50、P95 和 P99 延迟。
4. **忘记数据传输**：端到端时间应视场景包含 Host/Device 拷贝、预处理和后处理。
5. **没有校验正确性**：优化后先与参考实现比较误差，再谈速度。

## 七、一个实用的性能分析顺序

```text
确认结果正确
    ↓
测量端到端时间，找到最热 Kernel
    ↓
判断 Compute-bound / Memory-bound / Latency-bound / Communication-bound
    ↓
针对瓶颈优化
    ↓
用相同输入和测量方法复测
```

摩尔线程的 Moore Perf Compute 可用于观察 Kernel 时间、全局内存读写吞吐和实际 Occupancy。关键不是记住尽可能多的指标，而是用指标回答“时间究竟花在了哪里”。

## 八、小结

- GPU 主要用大量轻量线程获取吞吐量，并用可执行的 Warp 隐藏高延迟。
- 并行优化的目标是缩短端到端时间或增大有效吞吐，不是单独追求某一个硬件指标。
- 加速比、并行效率、有效带宽、算术强度和 Occupancy 构成了定位瓶颈的基础工具箱。
- 所有性能数据都必须附带测试环境、输入规模、数据精度和计时边界。

## 参考资料

- [摩尔线程 MUSA 编程指南：GPU 并行计算](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/what_is_musa/gpu_parallel_basics/)
- [摩尔线程 MUSA 性能优化快速开始](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/performance_tuning/quickstart_optimization/)
- [NVIDIA CUDA Programming Guide：Programming Model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)
