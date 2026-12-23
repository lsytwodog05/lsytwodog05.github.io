---
title: AI Infra 02：GPU 内存与基本硬件——MUSA 与 CUDA 对照
categories:
  - AI-Infra
  - MUSA
tags:
  - AI Infra
  - MUSA
  - CUDA
  - GPU
  - 内存层次
description: 从 GPU 的计算单元和 SIMT 执行出发，理解寄存器、共享内存、缓存与全局内存，并对照摩尔线程 MUSA 和 NVIDIA CUDA 的编程概念。
abbrlink: 61090
date: 2026-10-06 11:00:00
---

> 这是 AI Infra 专栏的第 2 篇笔记。本文比较的是面向程序员的概念和编程接口，不是对某两张具体显卡跑分。硬件细节会随产品世代变化，实际开发时应以目标设备属性和当前 SDK 文档为准。

## 一、先看整体：CPU、GPU 和显存

在常见的独立 GPU 系统中，CPU 和 GPU 是通过 PCIe 等互联连接的两个处理器：

```text
CPU / Host                         GPU / Device
├── CPU Core                        ├── MP / SM × N
├── Host Memory (DRAM)              │   ├── 调度与执行单元
└── Runtime / Driver  ── PCIe ──── │   ├── 寄存器
                                    │   └── 共享内存 / L1
                                    ├── L2 Cache
                                    └── Device Memory (VRAM)
```

CPU 负责控制流、系统调度和复杂分支；GPU 把更多芯片面积用在并行数据处理上。GPU 的大量线程不只是为了“同时做更多事”，还可以在一批线程等待内存时，切换到另一批可执行线程，隐藏访存延迟。

## 二、从 Grid 到硬件计算单元

程序员启动 Kernel 时指定 Grid 和 Block，硬件把 Block 分配到可用的并行计算单元上。

| 层次 | MUSA 常用术语 | NVIDIA CUDA 常用术语 | 含义 |
| :--- | :--- | :--- | :--- |
| 设备 | MTGPU / Device | NVIDIA GPU / Device | 执行 Device 代码的 GPU |
| 并行计算单元 | MP（MUSA Processor） | SM（Streaming Multiprocessor） | 调度并执行多个 Block / Warp |
| 调度组 | Warp | Warp | 以 SIMT 方式执行的一组线程 |
| 协作组 | Block | Block | 共享片上内存，可做 Block 内同步 |
| 任务整体 | Grid | Grid | 一次 Kernel 启动的所有 Block |

MUSA 与 CUDA 在这层抽象上很相似，但不应把类似的 API 名称误解为底层微架构也一样。调度器、执行管线、缓存配置和特殊计算单元都可能不同。

### SIMT 与分支发散

一个 Warp 内的线程通常共同发射指令，但每个线程拥有自己的寄存器状态。若同一 Warp 的线程走入不同分支，硬件需要分别执行各分支中的有效线程，导致部分通道暂时空闲。

```cpp
// 这类与线程索引强相关的分支，容易造成 Warp 内发散
if (threadIdx.x % 2 == 0) {
    output[i] = expensive_path_a(input[i]);
} else {
    output[i] = expensive_path_b(input[i]);
}
```

## 三、GPU 内存层次

内存层次的核心矛盾是：**容量越大的存储通常离计算越远，延迟越高；越快的存储越稀缺。**

| 内存空间 | 作用域 / 生命周期 | 特点 | 主要用途 |
| :--- | :--- | :--- | :--- |
| 寄存器（Register） | 线程私有 / 线程生命周期 | 最快，总量有限 | 局部变量、累加器 |
| Local Memory | 线程私有 / 线程生命周期 | 名字叫 local，但通常物理上位于设备内存 | 寄存器溢出、动态索引的局部数组 |
| 共享内存（Shared Memory） | Block 内共享 / Block 生命周期 | 片上、延迟低，由程序员管理 | Tiling、Block 内数据复用和通信 |
| L1 / L2 Cache | 由硬件管理 | 缓存对全局内存的访问 | 利用时间和空间局部性 |
| 常量内存（Constant Memory） | Grid 内只读 | 容量小，相同地址访问可高效广播 | 稳定不变的参数 |
| 全局内存（Global Memory） | 整个 Device / 显式释放前持续 | 容量大、高延迟 | 模型权重、激活和主要输入输出 |
| Host Pinned Memory | Host 端 | 页锁定，适合 DMA 和异步传输 | CPU/GPU 传输的中转缓冲区 |

### 一个容易混淆的点：Local Memory 不一定快

“local”表示线程私有的地址空间，不表示数据位于计算单元附近。当寄存器不够用时，部分变量可能 spill 到 Local Memory，最终产生高延迟的设备内存访问。

## 四、为什么访存模式如此重要？

### 1. 合并访问

当 Warp 内的相邻线程访问相邻地址时，硬件更容易将多个请求合并成少量内存事务。

```cpp
// 友好：相邻线程访问相邻元素
float value = x[blockIdx.x * blockDim.x + threadIdx.x];

// 通常较差：大步长让同一 Warp 的访问分散
float value = x[(blockIdx.x * blockDim.x + threadIdx.x) * stride];
```

这也是 GPU 程序常偏好 SoA（Structure of Arrays）而不是 AoS（Array of Structures）的原因之一。

### 2. 共享内存与 Tiling

若多个线程要反复使用同一批全局内存数据，可以分块搬到共享内存。典型矩阵乘会将 A 和 B 的子矩阵放入共享内存，在 Block 内复用，用更少的全局内存流量完成更多计算。

但共享内存也有代价：

- 需要在搬运后做 Block 内同步；
- 访问映射不合理可能导致 Bank Conflict；
- 每个 Block 用得过多会减少同时驻留在 MP / SM 上的 Block 数。

### 3. 计算与传输重叠

对大数据输入，可以将数据分块，使用多个 Stream 组织为流水线：

```text
Stream 0:  H2D(batch 0) ─ Kernel(batch 0) ─ D2H(batch 0)
Stream 1:       H2D(batch 1) ─ Kernel(batch 1) ─ D2H(batch 1)
```

要真正重叠，除了使用异步 API 和不同 Stream，Host 端缓冲区通常还需要是 Pinned Memory，并且硬件要有相应的并发传输能力。

## 五、MUSA 与 CUDA 常用接口对照

下表用于建立学习对照，具体参数、返回值和版本支持应查阅对应 SDK 的 API 文档。

| 目的 | MUSA Runtime | CUDA Runtime |
| :--- | :--- | :--- |
| 申请设备内存 | `musaMalloc` | `cudaMalloc` |
| 释放设备内存 | `musaFree` | `cudaFree` |
| 内存拷贝 | `musaMemcpy` | `cudaMemcpy` |
| 异步内存拷贝 | `musaMemcpyAsync` | `cudaMemcpyAsync` |
| 申请统一 / 受管内存 | `musaMallocManaged` | `cudaMallocManaged` |
| 申请 Host Pinned Memory | `musaMallocHost` | `cudaMallocHost` |
| 设备同步 | `musaDeviceSynchronize` | `cudaDeviceSynchronize` |
| 创建流 | `musaStreamCreate` | `cudaStreamCreate` |
| 创建事件 | `musaEventCreate` | `cudaEventCreate` |

一个最小的 MUSA 设备内存生命周期如下：

```cpp
#include <musa_runtime.h>

float* d_data = nullptr;
size_t bytes = n * sizeof(float);

musaMalloc(&d_data, bytes);
musaMemcpy(d_data, h_data, bytes, musaMemcpyHostToDevice);

kernel<<<grid_size, block_size>>>(d_data, n);
musaDeviceSynchronize();

musaMemcpy(h_data, d_data, bytes, musaMemcpyDeviceToHost);
musaFree(d_data);
```

真实工程还应检查每个 API 和 Kernel 启动的错误，并避免在性能关键路径中做不必要的全局同步。

## 六、摩尔线程与英伟达：相似什么，不同什么？

| 维度 | 摩尔线程 MUSA | NVIDIA CUDA | 实践影响 |
| :--- | :--- | :--- | :--- |
| 异构模型 | Host + Device | Host + Device | 都要考虑 CPU/GPU 协同和传输成本 |
| 线程层次 | Grid / Block / Thread | Grid / Block / Thread | 并行问题的拆分方法基本相通 |
| 调度单元 | Warp，宽度需查设备属性 | Warp，CUDA 编程模型中为 32 线程 | 不要在跨平台代码中写死 Warp 相关常数 |
| 计算单元称呼 | MP | SM | 概念可对照，硬件配置不能等同 |
| 内存抽象 | 寄存器、共享、全局、常量等 | 寄存器、共享、全局、常量等 | 合并访问、Tiling 和数据复用思路可迁移 |
| 编译器 | `mcc` | `nvcc` | 工具链、架构选项和诊断信息不同 |
| 基础计算库 | muBLAS、muDNN、muFFT 等 | cuBLAS、cuDNN、cuFFT 等 | 优先使用官方高性能库，再考虑自写 Kernel |
| 多卡通信 | MCCL | NCCL | 分布式训练要额外分析拓扑与通信开销 |
| 性能工具 | Moore Perf Tools | Nsight Systems / Compute | 指标名称可能不同，分析逻辑相似 |

MUSA 还提供 `musify` 和 MUSA Mapping 等 CUDA 迁移能力。但“能编译”只是迁移的起点：代码中的 Warp 假设、手写汇编、缓存假设、第三方库依赖和性能参数，都需要在目标 MTGPU 上重新验证。

## 七、估算一次训练的显存占用

对使用 Adam 和混合精度的训练，不能只计算模型权重。一个粗略分解是：

$$M_{total}\approx M_{param}+M_{grad}+M_{optimizer}+M_{activation}+M_{workspace}+M_{fragmentation}$$

- **Parameters**：模型参数，可能同时存在低精度副本和 FP32 Master Weights。
- **Gradients**：反向传播产生的梯度。
- **Optimizer States**：Adam 通常要维护一阶和二阶动量。
- **Activations**：前向传播为反向保存的中间结果，往往随 Batch Size 和序列长度增长。
- **Workspace**：高性能算子选择的临时空间。
- **Fragmentation**：分配器缓存与碎片，使得“未使用容量”不一定等于“可申请的最大连续空间”。

常用的降显存方法包括混合精度、激活重计算、梯度累积、优化器状态分片和模型并行。每种方法都是在显存、计算、通信或实现复杂度之间做交换。

## 八、从现象反推瓶颈

| 现象 | 可能原因 | 首先检查 |
| :--- | :--- | :--- |
| 计算单元利用率低，内存带宽高 | Memory-bound | 访存合并、数据复用、数据类型 |
| 带宽和计算利用率都低 | Kernel 太小、同步或启动开销 | Timeline、Kernel 融合、Batch Size |
| Occupancy 低 | 寄存器或共享内存限制 | 每线程寄存器、每 Block 共享内存、Block Size |
| 增加 Block 后不再加速 | 已占满硬件或遇到其他瓶颈 | Roofline 位置、带宽、指令吞吐 |
| 多卡扩展差 | 通信或负载不均 | AllReduce 时间、拓扑、计算通信重叠 |

## 九、小结

- MP / SM 是承载 Block 和 Warp 执行的计算单元，但两家的底层实现不能简单画等号。
- 寄存器、共享内存、缓存和全局内存在容量、延迟和作用域之间取舍。
- GPU 性能优化的重要主线是：减少慢内存交通量，让访问更规整，并在片上空间中充分复用数据。
- MUSA 和 CUDA 共享许多编程抽象，但迁移后仍需针对目标硬件重新测量与调优。

## 参考资料

- [摩尔线程 MUSA 编程指南：GPU 并行计算](https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/what_is_musa/gpu_parallel_basics/)
- [摩尔线程 MUSA SDK：MUSA Toolkits](https://docs.mthreads.com/musa-sdk/version-5.2.0/toolkits/)
- [摩尔线程 MUSA SDK：Libraries & APIs](https://docs.mthreads.com/musa-sdk/version-5.2.0/libraries/)
- [NVIDIA CUDA Programming Guide：Programming Model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)
- [NVIDIA CUDA Programming Guide：Unified and System Memory](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/understanding-memory.html)

