---
title: 华为算子优化-计算中的内存数据
description: 以 512 对 64×64 的 FP32 矩阵为例，跟踪数据从 HBM 到 Cube 和 Vector 的计算过程。
categories:
  - AI-Infra
  - 华为算子优化
tags:
  - 昇腾
  - Ascend C
  - 算子优化
abbrlink: 21406
date: 2026-12-29 11:00:00
---

> [1 · 硬件基本知识](/2026/12/29/ascend-hardware/) ｜ **2 · 计算中的内存数据** ｜ [3 · 混合计算详解](/2026/12/29/ascend-mixed-computing/) ｜ [4 · 项目串讲](/2026/12/29/ascend-sgemm-project/)

<!-- more -->

假设我们现在有 512 对矩阵，每个矩阵都是 64×64，数据类型为 FP32。

需要计算：

$$C=0.75\times A\times B-0.25\times C$$

这是我们项目中的真实测试用例 `combine_64_64_64_512_0`。

| 参数 | 数值 | 含义 |
| --- | --- | --- |
| M | 64 | A 的行数 |
| N | 64 | B 的列数 |
| K | 64 | 矩阵乘法的累加长度 |
| batchCount | 512 | 总共计算512对矩阵 |
| α | 0.75 | 矩阵乘积的系数 |
| β | -0.25 | 原矩阵 C 的系数 |

它在我们 A2 真机上的实测表现为：

| 版本 | 执行耗时 |
| --- | --- |
| 上游实现 | 375.00 μs |
| 我们的实现 | 16.35 μs |
| **加速比** | **22.93 倍** |

---

# 二、完整执行流程

![矩阵数据搬运与计算流程](/img/ascend-memory-1.svg)

整个过程可以简单总结为：

**CPU 安排工作 → NPU 搬运数据 → Cube 做矩阵乘法 → Vector 处理系数 → 写回结果。**

---

# 三、第一步：Host 和 Device 如何分工？

## 算子的入口函数：

```
aclblasStatus_t aclblasSgemmStridedBatched(
    aclblasHandle_t handle,
    aclblasOperation_t transA,
    aclblasOperation_t transB,
    int m, int n, int k,
    const float* alpha,
    const float* A, int lda, int64_t strideA,
    const float* B, int ldb, int64_t strideB,
    const float* beta,
    float* C, int ldc, int64_t strideC,
    int batchCount)
```

这个函数运行在 CPU 上。

它首先检查输入参数，然后获取当前 NPU 有多少计算核心。

```
handle->cgemm_aiv_cores = GetAivCoreCount();

handle->cgemm_aic_cores = GetAicCoreCount();
```

我们实际使用的 910B3 有：

- 20 个 Cube 核心。
- 40 个 Vector 核心。

接下来，CPU 根据输入特点选择计算路径。

将项目中的分流逻辑简化后，大致如下：

```
if (是8阶小矩阵) {
    使用Vector专用算法();
}
else if (不需要矩阵乘法 || 满足有序计算条件) {
    使用Vector算法();
}
else if (满足小矩阵混合计算条件) {
    使用混合算法();
}
else if (alpha == 1 && beta == 0) {
    直接使用Cube计算();
}
else {
    使用Cube和Vector分阶段计算();
}
```

我们的例子中：

```
alpha = 0.75;
beta  = -0.25;
```

因此会进入最后一条路径。

实际代码：

```
return RunWorkspacePath(
    cubes, vectors, handle,
    t, A, B, C, batchCount);
```

这条路径将计算分为两个阶段。

第一阶段，由 Cube 计算：

$$Temp=A\times B$$

第二阶段，由 Vector 计算：

$$C=0.75\times Temp-0.25\times C$$

对应的真实代码是：

```
GemmSb22Cube(
    cubes, handle->stream,
    AsGm(a), AsGm(b), AsGm(temp), cubeTiling);

GemmSb22Vector(
    vectors, handle->stream,
    AsGm(a), AsGm(b), AsGm(c),
    AsGm(temp), t, true);
```

这里还有一个重要概念 `stream`，它可以理解为任务队列。

两个计算任务放入同一条流，后面的 Vector 计算会等待前面的 Cube 计算完成。

CPU 提交任务后可以继续做其他事情，调用方在需要读取最终结果时再同步等待。

---

# 四、第二步：Tiling 如何把任务分给多个核心？

现在 CPU 已经决定让 Cube 计算矩阵乘法。

问题来了。

我们有 512 对矩阵，却只有 20 个 Cube 核心。

怎么分？

## 4.1 什么是 Tiling？

Tiling 就是把一个大的计算任务拆成很多小任务，使它们能够放入芯片内部存储，并且可以交给多个核心并行计算。

矩阵乘法中有两种常见的拆分方式。

### 方式一：沿矩阵内部拆分

假设有一个非常大的矩阵。

```
原始矩阵

┌─────────────────────────┐
│                         │
│                         │
│        1024 × 1024      │
│                         │
│                         │
└─────────────────────────┘

拆分后

┌─────┬─────┬─────┬─────┐
│块 1 │块 2 │块 3 │块 4 │
├─────┼─────┼─────┼─────┤
│块 5 │块 6 │块 7 │块 8 │
├─────┼─────┼─────┼─────┤
│块 9 │块10 │块11 │块12 │
├─────┼─────┼─────┼─────┤
│块13 │块14 │块15 │块16 │
└─────┴─────┴─────┴─────┘
```

我们的通用大矩阵算法使用 128×128 的输出块。

1024×1024 的输出矩阵就可以拆成：

$$8\times8=64\text{个输出块}$$

### 方式二：沿批次拆分

我们当前的 64×64 矩阵本身已经比较小了。

可以直接把不同批次分配给不同核心。

```
512 对矩阵

Cube 0    负责其中一部分矩阵
Cube 1    负责其中一部分矩阵
Cube 2    负责其中一部分矩阵
...
Cube 19   负责剩余矩阵
```

这就是当前例子使用的方式。

## 4.2 项目中的真实分块代码

```
static constexpr uint32_t ELEMENTS = S * S;

static constexpr uint32_t CAPACITY =
    32 * 1024 / sizeof(float) / ELEMENTS;
```

这里的 `S` 是矩阵边长，在我们的例子中等于64。

一个矩阵占用多少空间？

```
64 × 64 = 4096 个元素

一个 float = 4 字节

4096 × 4 = 16384 字节 = 16 KiB
```

代码给每个输入缓冲槽预留了 32 KiB。

因此：

```
32 KiB ÷ 16 KiB = 2 个矩阵
```

也就是说，一个 Cube 核心每次可以处理两对这样的矩阵。

接下来是实际的任务分配代码。

```
const uint32_t block = GetBlockIdx();
const uint32_t blocks = GetBlockNum();

uint64_t first = block * GROUP;
uint32_t step = blocks * GROUP;
```

几个变量的含义：

| 变量 | 在当前例子中的含义 |
| --- | --- |
| `GetBlockIdx()` | 当前核心对应的任务编号 |
| `GetBlockNum()` | 本次启动的任务块数量，20 |
| `GROUP` | 每组处理2对矩阵 |
| `first` | 当前核心从哪一批开始 |
| `step` | 下一轮前进40批 |

因此实际的分配方式如下，批次从0开始编号：

| 核心 | 第一轮 | 第二轮 | 第三轮 |
| --- | --- | --- | --- |
| Cube 0 | 0、1 | 40、41 | 80、81 |
| Cube 1 | 2、3 | 42、43 | 82、83 |
| Cube 2 | 4、5 | 44、45 | 84、85 |
| … | … | … | … |
| Cube 19 | 38、39 | 78、79 | 118、119 |

每一轮最多处理40对矩阵，直到512对矩阵全部处理完毕。

---

# 五、第三步：数据为什么要经过这么多级内存？

现在我们只关注 Cube 0。

它被分配到了第0和第1对矩阵。

它能直接开始计算吗？

还需要先把数据搬到合适的位置。

## 5.1 昇腾的存储体系

可以把不同层级的存储理解成工厂中的不同区域。

| 存储 | 类比 | 用途 |
| --- | --- | --- |
| HBM / GM | 大仓库 | 存放全部矩阵 |
| L2 Cache | 公共中转仓 | 缓存常用数据 |
| L1 | 车间仓库 | 暂存即将使用的矩阵 |
| L0A | 工作台左侧 | Cube 左操作数 |
| L0B | 工作台右侧 | Cube 右操作数 |
| L0C | 成品工作台 | Cube 乘法和累加结果 |
| UB | Vector 工作台 | 向量计算的输入和输出 |

通常离计算单元越近的存储，容量越小，但访问速度越快。

## 5.2 我们这个例子的实际数据流

```
             HBM / GM
         存放完整的 A 和 B
                 │
                 │ DataCopy
                 ▼
          ┌─────────────┐
          │     L1      │
          └─────────────┘
                 │
                 │ LoadData
                 ▼
       ┌─────────┬─────────┐
       │   L0A   │   L0B   │
       └────┬────┴────┬────┘
            │         │
            ▼         ▼
          ┌─────────────┐
          │    Cube     │
          │  矩阵乘法    │
          └──────┬──────┘
                 ▼
                L0C
                 │
                 │ Fixpipe
                 ▼
             HBM / Temp
```

其中 L2 缓存由硬件参与管理，这张图主要展示代码显式操作的数据通路。

```
CopyIn(bg[offset], ag[offset], count, side);

LoadOperands(count, t.transA, t.transB);

Multiply(count, side);

Store(cg[offset], count, side);
```

| 函数 | 做了什么 |
| --- | --- |
| `CopyIn()` | 从 GM 搬到 L1 |
| `LoadOperands()` | 从 L1 搬到 L0A、L0B |
| `Multiply()` | Cube 执行矩阵乘法 |
| `Store()` | 将 L0C 的结果写回 GM |

我们逐个看一下。

### 第一步：CopyIn

```
auto x = leftL1_.AllocTensor<float>();
auto y = rightL1_.AllocTensor<float>();

DataCopy(x, left, copy);
DataCopy(y, right, copy);

leftL1_.EnQue(x);
rightL1_.EnQue(y);
```

可以理解成：

1. 在 L1 中申请两块空间。
2. 把矩阵从外部内存搬进来，同时调整数据布局。
3. 把数据放入队列，交给下一阶段。

### 第二步：LoadOperands

```
auto a = leftL0_.AllocTensor<float>();
auto b = rightL0_.AllocTensor<float>();

LoadData(a[i * ELEMENTS],
         x[i * ELEMENTS], load);
```

这一步把矩阵搬进 Cube 能够直接使用的 L0 存储。

你可能注意到了，前面代码竟然先传 B，再传 A。

这是因为 BLAS 使用列主序存储，而这里的计算映射利用了矩阵转置的性质：

$$(AB)^T=B^TA^T$$

通过交换操作数并配合数据布局转换，可以避免单独执行一次完整的矩阵转置。

---

# 六、第四步：Cube 和 Vector 分别做什么？

现在数据已经准备好了。

终于可以开始计算矩阵乘法了。

## 6.1 Cube 负责计算矩阵乘积

回到我们的公式：

$$C=0.75\times A\times B-0.25\times C$$

先计算：

$$Temp=A\times B$$

实际代码如下：

```
MmadParams params{};

params.m = params.n = params.k = side;

params.cmatrixInitVal = true;

for (uint32_t i = 0; i < count; ++i) {
    Mmad(
        c[i * ELEMENTS],
        a[i * ELEMENTS],
        b[i * ELEMENTS],
        params);
}
```

这里最重要的就是：

```
Mmad(...)
```

它调用了昇腾硬件的矩阵乘加能力。

如果使用普通 CPU 代码描述矩阵乘法，需要类似下面的三层循环：

```
for (int i = 0; i < M; i++) {
    for (int j = 0; j < N; j++) {
        for (int k = 0; k < K; k++) {
            C[i][j] += A[i][k] * B[k][j];
        }
    }
}
```

在昇腾上，可以通过 `Mmad` 让专用矩阵计算硬件完成这部分工作。

结果暂时保存在 L0C 中。

接下来调用：

```
Fixpipe(...)
```

将结果写回临时工作区。

---

## 6.2 Vector 负责处理系数

现在我们已经得到了：

$$Temp=A\times B$$

剩下的计算是：

$$C=0.75\times Temp-0.25\times C$$

每个元素都可以独立计算，因此非常适合 Vector。

假设某个位置：

```
Temp = 100
旧 C = 20
```

那么：

```
新 C = 0.75 × 100 - 0.25 × 20
     = 75 - 5
     = 70
```

Vector 可以同时处理大量这样的元素。

```
Muls(out, input, t.alpha, count);
```

它表示：

```
out = input * alpha;
```

即：

$$out=0.75\times Temp$$

接下来：

```
Axpy(out, old, t.beta, count);
```

它表示：

```
out = out + old * beta;
```

即：

$$out=0.75\times Temp-0.25\times C$$

最终结果通过：

```
DataCopyPad(c_[tile.cOffset], out, store);
```

从 UB 写回 GM 中的矩阵 C。

| 对比项 | Cube | Vector |
| --- | --- | --- |
| 擅长计算 | 矩阵乘法 | 逐元素运算 |
| 当前项目任务 | A × B | α × Temp + β × C |
| 主要片上存储 | L0A、L0B、L0C | UB |
| 典型指令 | Mmad | Muls、Axpy、Add |
| 当前设备核心数 | 20 | 40 |

值得注意的是，如果我们输入：

```
alpha = 1;
beta = 0;
```

公式直接变成：

$$C=A\times B$$

对于当前例子的 64 阶矩阵，Cube 就可以直接把结果写入 C，省掉临时工作区和后续 Vector 计算。

这也是我们项目中的一个优化点。

---

# 七、第五步：Double Buffer 为什么能提高性能？

现在我们已经知道，Cube 每处理一组矩阵都需要：

```
搬入 → 加载 → 计算 → 写回
```

如果这些步骤完全串行，就会出现一个问题。

**搬运数据时，计算单元可能在等待；计算时，搬运单元也可能闲着。**

## 7.1 没有双缓冲的情况

假设处理一组数据需要：

- 搬运：3 ms。
- 计算：5 ms。

处理三组数据：

```
时间 →

搬运单元  [搬运1]     [搬运2]     [搬运3]
计算单元        [计算1]     [计算2]     [计算3]
```

总时间：

$$3\times(3+5)=24ms$$

## 7.2 使用双缓冲

现在我们准备两块缓冲区：

- Buffer 0
- Buffer 1

当 Cube 正在使用 Buffer 0 计算时，搬运单元就可以把下一组数据提前搬到 Buffer 1。

```
时间 →

搬运单元  [搬运1][搬运2]  [搬运3]
计算单元        [计算1]   [计算2]   [计算3]
```

理想情况下：

$$3+5+5+5=18ms$$

通过让搬运和计算重叠，耗时从24 ms减少到18 ms。

这里的时间是教学示例，实际重叠程度取决于硬件、队列调度和计算负载。

## 7.3 对应项目中的真实代码

```
static constexpr uint32_t BUFFERS = 2;
```

这就是双缓冲数量。

接下来：

```
pipe.InitBuffer(leftL1_, BUFFERS, BYTES);
pipe.InitBuffer(rightL1_, BUFFERS, BYTES);

pipe.InitBuffer(leftL0_, BUFFERS, BYTES);
pipe.InitBuffer(rightL0_, BUFFERS, BYTES);

pipe.InitBuffer(result_, BUFFERS, BYTES);
```

代码为多个计算阶段分别准备了两份缓冲空间。

在我们的64阶矩阵例子中：

```
一个矩阵              16 KiB

一个缓冲槽容纳两个矩阵  32 KiB

两个缓冲槽             64 KiB
```

这也解释了为什么代码中会出现下面这一行：

```
static_assert(
    BYTES * BUFFERS <= 64 * 1024,
    "L0A/L0B double-buffer capacity exceeded");
```

它在编译阶段检查双缓冲是否超过这个实现为每个 L0 输入区设定的容量上限。

### 数据怎么确保不会被覆盖？

项目中还有四个重要的队列操作：

```
AllocTensor();
EnQue();
DeQue();
FreeTensor();
```

可以这样理解：

| 操作 | 含义 |
| --- | --- |
| `AllocTensor` | 申请一个空闲缓冲槽 |
| `EnQue` | 数据交给下一阶段 |
| `DeQue` | 下一阶段取得可用数据 |
| `FreeTensor` | 使用结束，归还缓冲槽 |

它们配合 Ascend C 的流水线同步机制，保证计算和搬运正确交接。

---

我们重新回到最初的问题。

计算512对64×64矩阵：

$$C=0.75\times A\times B-0.25\times C$$

完整执行过程如下。

| 步骤 | 执行者 | 操作 | 对应代码 |
| --- | --- | --- | --- |
| 1 | CPU | 接收矩阵和参数 | `aclblasSgemmStridedBatched` |
| 2 | CPU | 检查参数、获取核心数 | `GetAicCoreCount` |
| 3 | CPU | 选择 Cube + Vector 路径 | `RunWorkspacePath` |
| 4 | CPU | 提交计算任务 | `GemmSb22Cube` |
| 5 | NPU | 将512批矩阵分给20个核心 | `GetBlockIdx` |
| 6 | MTE | 从 GM 搬到 L1 | `DataCopy` |
| 7 | MTE | 从 L1 搬到 L0 | `LoadData` |
| 8 | Cube | 执行矩阵乘法 | `Mmad` |
| 9 | 硬件流水线 | 在计算期间准备后续数据 | `TQue`、双缓冲 |
| 10 | Fixpipe | 将乘积写入临时工作区 | `Fixpipe` |
| 11 | Vector | 读取乘积和旧 C 到 UB | `DataCopy`、`DataCopyPad` |
| 12 | Vector | 完成系数计算 | `Muls`、`Axpy` |
| 13 | MTE | 写回最终结果 | `DataCopyPad` |
