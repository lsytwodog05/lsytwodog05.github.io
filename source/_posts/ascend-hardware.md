---
title: 华为算子优化-硬件基本知识
description: 按照芯片型号、硬件架构、软件生态、算子开发这条线来理解昇腾。
categories:
  - AI-Infra
  - 华为算子优化
tags:
  - 昇腾
  - Ascend C
  - 算子优化
abbrlink: 8781
date: 2026-12-29 10:00:00
---

> **1 · 硬件基本知识** ｜ [2 · 计算中的内存数据](/2026/12/29/ascend-memory/) ｜ [3 · 混合计算详解](/2026/12/29/ascend-mixed-computing/) ｜ [4 · 项目串讲](/2026/12/29/ascend-sgemm-project/)

<!-- more -->

按照 **芯片型号 → 硬件架构 → 软件生态 → 算子开发** 这条线来理解昇腾。

# 一、什么是华为昇腾？

昇腾（Ascend）是华为自主研发的 AI 处理器系列，主要用于人工智能训练和推理。

它属于 NPU（Neural Processing Unit，神经网络处理器）。

我们先区分三种处理器。

| 对比项 | CPU | GPU | NPU |
| --- | --- | --- | --- |
| 中文名称 | 中央处理器 | 图形处理器 | 神经网络处理器 |
| 代表产品 | Intel、AMD、鲲鹏 | NVIDIA H100 | 华为昇腾910B |
| 擅长任务 | 通用计算、复杂逻辑 | 大规模并行计算 | AI、矩阵和张量计算 |
| 设计特点 | 灵活性强 | 并行能力强 | AI 专用计算效率高 |
| 主要编程方式 | C/C++ | CUDA | Ascend C、CANN |

你可以简单地把它们理解为：

- **CPU**：一个能力全面的工程师。
- **GPU**：大量可以同时工作的工程师。
- **NPU**：专门为 AI 计算设计的自动化生产线。

华为昇腾和 NVIDIA 的 AI GPU，是目前国内 AI 算力市场中经常被拿来比较的两类产品。

---

# 二、昇腾到底有哪些型号？

这里是初学者最容易混淆的地方。

你可能听说过：

- 昇腾310
- 昇腾910
- 昇腾910B
- 昇腾910C
- A2
- A3
- Atlas 800T
- Atlas 900
- 昇腾950

它们其实属于不同层次的命名体系。

## 2.1 先理解整体产品体系

![昇腾产品系列](/img/ascend-hardware-1.svg)

这是一个方便学习的简化分类。

## 2.2 不同芯片的定位

| 芯片型号 | 常见产品 | 主要用途 |
| --- | --- | --- |
| Ascend 310 | 早期推理设备 | AI 推理 |
| Ascend 310P | Atlas 300I 等 | 服务器推理、视频分析 |
| Ascend 310B | Atlas 200I DK A2、Atlas 500 A2 | 边缘计算、嵌入式推理 |
| Ascend 910 | 早期 Atlas 训练服务器 | AI 训练 |
| **Ascend 910B** | **Atlas 800T A2、800I A2** | 大模型训练与推理 |
| **Ascend 910C** | **Atlas 800T A3、800I A3** | 更大规模的训练与推理 |
| Ascend 950PR | 新一代推理产品 | 推理、推荐等场景 |
| Ascend 950DT | Atlas 950 SuperPoD 等 | 大规模训练与推理 |
| Ascend 960、970 | 后续技术路线图 | 下一代 AI 算力 |

参考：[华为官方产品型号对应关系](https://www.hiascend.com/en-sg/document/detail/en/AscendFAQ/ProduTech/productform/hardwaredesc_0001.html)、[华为昇腾技术路线图](https://www.huawei.com/cn/news/2025/9/hc-xu-keynote-speech)。

---

# 三、A2、A3、910B、910C 到底是什么关系？

## 3.1 芯片和整机的关系

以我们现在使用的服务器为例。

```
Atlas 800T A2
│
├── CPU：负责运行操作系统和主机程序
│
├── NPU：Ascend 910B3
│   ├── Cube 计算核心
│   ├── Vector 计算核心
│   ├── 片上缓存
│   └── HBM 高带宽内存
│
├── 系统内存
├── 网络设备
└── 高速互联设备
```

可以这样类比：

| 华为 | NVIDIA 生态中的类似概念 |
| --- | --- |
| Ascend 910B | H100 等 AI 加速处理器 |
| Atlas 800T A2 | 搭载加速器的 AI 服务器 |
| Atlas 900 SuperPoD | 大规模 AI 计算系统 |
| CANN | CUDA 软件生态 |
| Ascend C | CUDA C++。 |

## 3.2 如何看懂 Atlas 800T A2？

拆开来看：

| 名称 | 含义 |
| --- | --- |
| Atlas | 华为 AI 计算产品品牌 |
| 800 | 产品系列 |
| T | Training，训练 |
| I | Inference，推理 |
| A2 | 产品代际标识 |

因此：

- **Atlas 800T A2**：A2 系列训练服务器。
- **Atlas 800I A2**：A2 系列推理服务器。
- **Atlas 800T A3**：A3 系列训练产品。
- **Atlas 800I A3**：A3 系列推理服务器。

需要注意，A2 是产品代际标识，不能在所有情况下直接等同于 910B。例如 Atlas 200I DK A2 使用的是 310B 系列。

---

# 四、A2 和 A3 的区别

## 4.1 A2 和 A3 的对比

| 对比项 | A2 数据中心产品 | A3 数据中心产品 |
| --- | --- | --- |
| 常见芯片 | 910B | 910C |
| CANN 常见型号标识 | Ascend910B | Ascend910_93 |
| 算子架构版本 | 2201 | 2201 |
| 核心计算架构 | Cube + Vector | Cube + Vector |
| 芯片组织 | 常见单计算 Die | 双计算 Die 设计 |
| 大规模互联能力 | 支持高速互联 | 进一步增强 |
| 算子开发语言 | Ascend C | Ascend C |
|  |  |  |

参考：[昇腾官方产品架构对应表](https://www.hiascend.com/en-sg/document/detail/en/AscendFAQ/ProduTech/productform/hardwaredesc_0001.html)、[昇腾 NPU 硬件架构指南](https://ascend-inference-wiki.readthedocs.io/zh-cn/latest/explanations/ascend-npu-hardware/)。

## 4.2 什么是 Die？

Die 可以理解为一块实际制造出来的芯片裸片。

一个处理器封装里面，可以包含一个或多个 Die。

简化理解如下：

```
A2 / 910B

┌──────────────────────┐
│       AI Die         │
│                      │
│   Cube    Vector     │
│                      │
└──────────────────────┘

A3 / 910C

┌─────────────────────────────────┐
│                                 │
│  ┌──────────┐    ┌──────────┐   │
│  │ AI Die 0 │◄──►│ AI Die 1 │   │
│  │          │    │          │   │
│  │ Cube     │    │ Cube     │   │
│  │ Vector   │    │ Vector   │   │
│  └──────────┘    └──────────┘   │
│                                 │
└─────────────────────────────────┘
```

A3 可以通过多个计算 Die 提供更多计算资源，同时也引入了跨 Die 通信、数据分配和负载均衡等问题。

这意味着硬件算力增加一倍，实际程序的速度未必也能增加一倍。

## 4.3 为什么 A2 代码有机会直接运行在 A3 上？

因为 A2 和 A3 的算子架构版本具有共同点。

你应该已经注意到，我们项目的代码目录叫：

```
blas/
└── gemm_strided_batched/
    └── arch22/
        ├── gemm_strided_batched_host.cpp
        ├── gemm_strided_batched_kernel.cpp
        ├── gemm_strided_batched_cube.h
        ├── gemm_strided_batched_long_k.h
        └── gemm_strided_batched_epilogue.h
```

这里的 `arch22` 就和这一代计算架构有关。

A2 和 A3 都可以使用相同架构下的许多算子实现。

不过，迁移时仍然要考虑：

- 实际可用核心数量。
- 内存容量及带宽。
- 编译目标。
- 数据交换和通信成本。
- 最合适的分块策略。

---

# 五、昇腾芯片内部是怎么工作的？

## 5.1 整体硬件架构

以我们实际使用的昇腾 910B3 为例。

![昇腾硬件架构](/img/ascend-hardware-2.svg)

我们的项目实际检测到的硬件环境为：

| 参数 | 实测结果 |
| --- | --- |
| 服务器 | Atlas 800T A2 |
| NPU | Ascend 910B3 |
| HBM | 64 GB |
| Cube 核心 | 20 个 |
| Vector 核心 | 40 个 |
| CANN | 9.1.0 |
| 可见 NPU 数量 | 1 |

## 5.2 Cube：矩阵计算单元

Cube 是昇腾中专门用于矩阵计算的重要硬件单元。

它最擅长：

- 矩阵乘法（MatMul）。
- 卷积（Convolution）。
- 全连接层（Linear）。
- Attention 中的矩阵乘法。

例如：

$$C=A\times B$$

Cube 可以利用专门的矩阵乘加电路高效完成这类计算。

在我们的项目中，大矩阵主要交给 Cube 处理。

对应代码：

`gemm_strided_batched_cube.h`

## 5.3 Vector：向量计算单元

Vector 擅长对大量元素同时执行相同操作。

例如：

```
A = [1, 2, 3, 4]
B = [5, 6, 7, 8]

A + B = [6, 8, 10, 12]
```

它适合：

- 加减乘除。
- 激活函数。
- Softmax。
- LayerNorm。
- 数据类型转换。
- 特殊形状的小矩阵计算。

在我们的项目中，下面这些优化就大量使用了 Vector：

- α、β 系数处理。
- 8×8 小矩阵计算。
- 长条矩阵优化。
- 长 K 的有序累加。
- 矩阵乘法后的结果合并。

## 5.4 Scalar：标量计算单元

Scalar 可以理解为单个计算核心内部的小型控制器。

它主要负责：

- 循环控制。
- 条件判断。
- 地址计算。
- 指令调度。
- 少量标量计算。

例如：

```
if (m < 64) {
    // 选择小矩阵计算路径
}
```

类似的控制逻辑可以由 Scalar 单元处理。

## 5.5 MTE：数据搬运单元

MTE（Memory Transfer Engine）专门负责搬运数据。

计算单元需要先把数据从外部内存搬到片上存储中，才能高效计算。

```
HBM
 ↓
数据搬运 MTE
 ↓
片上存储
 ↓
Cube / Vector 计算
 ↓
数据搬运 MTE
 ↓
HBM
```

如果数据没有及时搬过来，再强的计算核心也只能等待。

这就是为什么算子优化中，内存优化通常非常重要。

参考：[华为 Ascend C 内存优化指南](https://www.hiascend.com/developer/techArticles/20240823-1)。

---

# 六、为什么昇腾算子开发如此强调内存？

因为芯片的计算速度非常快，而数据传输相对昂贵。

昇腾内部包含多级存储结构。

```
                计算单元
             Cube / Vector
                   ▲
                   │
          L0A / L0B / L0C / UB
                   ▲
                   │
               L1 Buffer
                   ▲
                   │
               L2 Cache
                   ▲
                   │
                HBM / GM
```

这是简化示意图，不同计算单元具有不同的数据通路。

| 存储名称 | 主要作用 |
| --- | --- |
| GM / HBM | 存放大型输入输出数据 |
| L2 Cache | 减少对外部内存的重复访问 |
| L1 Buffer | 暂存可重复利用的矩阵数据 |
| L0A | Cube 的左矩阵输入 |
| L0B | Cube 的右矩阵输入 |
| L0C | Cube 的计算结果及累加数据 |
| UB | Vector 使用的片上工作空间 |

## 举个与你项目直接相关的例子

计算两个 4096×4096 的 FP32 矩阵。

一个矩阵需要：

$$4096\times4096\times4=64\text{ MiB}$$

三个矩阵合计需要约 192 MiB。

这么多数据无法同时放入单个计算核心的片上存储。

怎么办？

把矩阵切成很多小块，分批计算。

这个过程就叫 **Tiling（分块）**。

```
┌────┬────┬────┬────┐
│ 1  │ 2  │ 3  │ 4  │
├────┼────┼────┼────┤
│ 5  │ 6  │ 7  │ 8  │
├────┼────┼────┼────┤
│ 9  │ 10 │ 11 │ 12 │
├────┼────┼────┼────┤
│ 13 │ 14 │ 15 │ 16 │
└────┴────┴────┴────┘
```

每个核心负责其中一些小块。

我们项目中采用的 128×128 输出分块，就是这个原理。

---

# 七、什么是双缓冲和流水线？

这也是昇腾算子面试中的常见知识点。

假设每次计算需要：

- 搬入数据：3 ms。
- 计算：5 ms。
- 写回数据：2 ms。

### 普通串行执行

```
第一批  [搬入][ 计算 ][写回]
第二批                     [搬入][ 计算 ][写回]
第三批                                        ...
```

三批总耗时 30 ms。

### 流水线执行

```
搬入单元  [搬入1][搬入2]    [搬入3]
计算单元        [计算1]     [计算2]     [计算3]
写回单元                  [写1]       [写2]      [写3]
```

在理想的独立流水线条件下，三批可以缩短到 20 ms。

其中，双缓冲（Double Buffer）的作用是提供两份交替使用的存储空间：

- 缓冲区 A 正在计算。
- 缓冲区 B 同时准备下一批数据。
- 下一轮交换角色。

这就是我们项目中优化 Cube 计算和长 K 数据搬运时使用的重要技术。

---

# 八、昇腾的软件生态是什么？

如果你之前接触过 NVIDIA CUDA，那么昇腾的软件栈会比较容易理解。

![昇腾软件生态](/img/ascend-hardware-3.svg)

## 常见软件组件

| NVIDIA 生态 | 昇腾生态 | 主要用途 |
| --- | --- | --- |
| CUDA Toolkit | CANN | AI 异构计算软件平台 |
| CUDA C++ | Ascend C | 编写自定义算子 |
| cuBLAS | aclBLAS、ops-blas | 线性代数计算 |
| cuDNN | 昇腾神经网络算子库 | 神经网络计算 |
| NCCL | HCCL | 多卡通信 |
| CUDA Runtime | ACL Runtime | 设备和任务管理 |
| nvidia-smi | npu-smi | 查看设备状态 |
| Nsight Systems / Compute | msprof | 性能分析 |
| Compute Sanitizer | mssanitizer | 内存错误检测 |
| PyTorch CUDA 后端 | torch_npu | PyTorch 硬件适配 |

### 那我们现在做的项目处于哪一层？

```
PyTorch / 大模型
        ↓
矩阵乘法需求
        ↓
ops-blas 算子库
        ↓
aclblasSgemmStridedBatched    ← 我们的项目
        ↓
Ascend C Kernel
        ↓
Cube / Vector / MTE
        ↓
Ascend 910B3
```

现在做的其实属于比较底层的 **AI Infra（人工智能基础设施）和高性能计算开发**。

---

# 九、昇腾950以及未来的发展方向

华为在公开技术路线图中公布了后续几代昇腾处理器。

| 产品 | 主要方向 |
| --- | --- |
| 910B | A2 训练、推理平台 |
| 910C | A3 大规模训练和推理 |
| 950PR | 新一代推理、推荐计算 |
| 950DT | 新一代大规模训练和推理 |
| 960 | 后续规划 |
| 970 | 后续规划 |

950 系列值得关注的变化包括：

- 更强的向量计算能力。
- 更多低精度数据格式支持。
- 更灵活的 SIMD/SIMT 编程模型。
- 更高的内存和互联带宽。
- 更大规模的超节点系统。

华为已经公开展示了 Atlas 950 SuperPoD，最大规模达到 1,024 卡。此前 Atlas 900 A3 SuperPoD 最大支持 384 张 NPU。

参考：[华为 Atlas 900 A3 SuperPoD](https://e.huawei.com/cn/products/computing/ascend/atlas-900-a3-superpod)、[华为 Atlas 950 超节点官方介绍](https://www.huawei.com/cn/news/2026/7/atlas-950-superpod)。

### 什么是超节点？

假设你有 384 张 NPU。

普通集群中，这些设备之间的数据交换可能成为瓶颈。

超节点通过高速互联，让大量 NPU 能够更加紧密地协同工作。

对于大语言模型来说，单张卡可能连模型参数都装不下，因此需要多张卡共同完成训练和推理。

这也是未来 AI 芯片发展的一个重要方向：除了单芯片算力，芯片之间的通信效率也变得越来越重要。

---
