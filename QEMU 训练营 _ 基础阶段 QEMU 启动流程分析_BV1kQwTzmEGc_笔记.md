# QEMU 启动流程分析

## 概述

本节课以 `virt` 机器模型为例，分析 QEMU 从启动命令到客户机运行的完整主路径。核心目标是建立一套可复用的分析方法论，帮助开发者快速切入 QEMU 源码。

### 本课要解决的四个核心问题

1. **virt 模式是如何被创建出来的**
2. **OpenSBI 固件在什么阶段被加载到内存**
3. **VCPU 执行时第一条指令为什么从特定地址开始**
4. **主循环和 IO 线程各自负责什么工作**

---

## 一、启动命令与调试环境

### 推荐的调试启动命令

```bash
qemu-system-riscv64 \
    -M virt \
    -s \
    -S \
    --nographic
```

### 关键参数解析

| 参数 | 作用 |
|------|------|
| `-M virt` | 选择 riscv64 的 virt 机器模型 |
| `-s` | 启动 GDB stub，监听默认端口 1234（`-gdb tcp::1234` 的简写） |
| `-S` | 启动后暂停客户机 CPU，等待 GDB 客户端手动 `continue` |
| `--nographic` | 禁用图形窗口，串口输出直接打印到当前终端 |

### 为什么推荐这个命令

- **可观测**：通过 `--nographic` 可以直接看到串口日志输出
- **可控**：通过 `-S` 在第一条指令处暂停，方便单步分析

### 默认固件行为

对于 riscv64/riscv32，如果不指定 `-bios` 参数，QEMU 等价于 `-bios default`，会自动加载内置的 OpenSBI 固件（这是高版本 QEMU 的特性）。

---

## 二、virt 模式的初始化路径

### 调试方法

使用 GDB 调试 QEMU 本身（而非客户机），在两个关键函数下断点：

```
(gdb) break virt_machine_init
(gdb) break virt_machine_instance_init
(gdb) run
```

查看调用栈：

```
(gdb) bt
```

### 调用链

```
main()
  └── qemu_init()
        └── qemu_create_machine()
              └── virt_machine_instance_init()  ← 实际创建 virt 硬件平台
```

### class init vs instance init 的分层概念

**class init**（类初始化）：
- 定义机器的**能力和默认行为**
- 指定默认的 CPU 类型
- 描述设备具有什么能力
- 注册初始化回调函数

**instance init**（实例初始化）：
- 进行**实例级别的初始化**
- 创建具体的 pf 设备对象
- 设置默认字段值

> 类比理解：class 类似于类的设计蓝图，instance 是根据蓝图创建的具体对象。

### virt_machine_instance_init 的核心流程

该函数完成硬件平台的搭建，主要步骤：

1. **CPU 对象创建**
   - 计算 socket 和 NUMA 拓扑
   - 创建 CPU 对象
   - riscv 采用 `pcpu` 数组形式，按核心组做实例化
   - 映射到 QEMU 的 socket 结构，支持 NUMA 或 UMA 架构

2. **中断控制器初始化**
   - PLIC（Platform-Level Interrupt Controller）
   - AIA（Advanced Interrupt Architecture，高级中断）

3. **地址空间初始化**
   - DRAM 初始化
   - ROM 初始化

4. **设备树生成**
   - 根据机器配置生成 DTB（Device Tree Blob）二进制文件
   - 方便客户机内核识别当前硬件设备

5. **注册 machine done 回调**
   - 等待平台全部准备好后执行最后的装载操作

> 整个主线：先搭好硬件框架 → 再进入固件和程序加载阶段

---

## 三、OpenSBI 固件加载流程

### 加载时机

QEMU **不急于一开始就加载固件**，而是等待整个机器的内存空间和设备布局都准备好之后，才在 `machine done` 回调阶段加载固件和客户机程序。

### 调用路径

```
machine done 回调
  └── load_elf() / load_elf_qemufd()
        └── load_elf_from_fd()  （riscv 实现）
              └── riscv_find_and_load_firmware()  （关键函数）
                    └── riscv_load_firmware()
```

### 固件来源判断

在 `riscv_load_firmware()` 函数内部，根据 `-bios` 参数决定固件来源：

```c
if (bios_name == NULL || strcmp(bios_name, "default") == 0) {
    // 加载默认的 OpenSBI 固件
    filename = riscv_find_default_firmware(filename);
} else {
    // 加载自定义固件路径
    filename = bios_name;
}
```

### 分析套路

回答三个问题：
1. **何时加载**：machine done 回调阶段
2. **加载什么**：OpenSBI 固件（默认情况下）
3. **加载到哪里**：固件入口地址（通常是 0x80000000）

---

## 四、VCPU 第一条指令的来源

### 观察方法

使用 riscv64 的 GDB 连接 QEMU，查看 PC 寄存器值：

```
(gdb) info registers pc
pc             0x1000

(gdb) si   # 单步执行
# 多次单步后，PC 跳转到 0x80000000 附近
pc             0x80000000
```

### 地址解析

| 地址 | 含义 |
|------|------|
| `0x1000` | CPU reset 向量（复位入口） |
| `0x80000000` | OpenSBI 正式入口地址 |

### 源码对应

PC 的初始值定义在 CPU reset 流程中：

- 字段名：`reset_vec` 或类似
- 位置：CPU 相关红（如 `riscv_cpu.c` 或 `cpu_bits.h`）
- 机制：在 `reset RESET_SPECIAL` 模式中，通过 `hat_area`（HART Area）做 CPU 数组初始化时设置该属性的初值

### 启动流程类比

```
CPU reset
    ↓
执行 0x1000 处的一小段跳转代码（固化在芯片内部的一级 loader / 零阶段初始化）
    ↓
跳转到 0x80000000（OpenSBI 正式入口）
    ↓
进入固件初始化阶段
```

### 为什么用 `-S` 参数

通过 `-S` 启动 GDB stub，可以在**客户机的第一条指令处**开始观察，而不是看到一个已经运行起来的结果，这对于学习启动流程非常有价值。

---

## 五、QEMU 主循环与 IO 线程

### QEMUMain Loop（主循环）

将主循环理解为一个**事件泵**，持续执行以下工作：

```c
while (!quit) {
    // 1. 等待主机事件
    // 2. 处理定时器相关工作
    // 3. 推进外设事件处理
    // 4. 推进监视器（monitor）事件处理
    // 5. 满足退出条件时退出循环
}
```

### IO Thread（IO 线程）

**职责**：将 IO 相关的事件从主线程拆分出来，放到独立的 AIO context 中运行。

#### 这样做的好处

| 好处 | 说明 |
|------|------|
| 减轻主线程压力 | 避免所有事情在单一路径上串行执行 |
| 提升并发能力 | 对于 block、net IO 等 IO 密集型场景，可以创建独立的 IO 线程处理每个请求 |

### 主线程与 IO 线程的分工

```
┌─────────────────────────────────────────────────────┐
│                    主线程                            │
│  • 全局调度管理                                      │
│  • 定时器推进                                        │
│  • VCPU 执行                                         │
└─────────────────────────────────────────────────────┘
                          ↕
┌─────────────────────────────────────────────────────┐
│                   IO 线程池                          │
│  • 处理 IO 事件                                      │
│  • 允许开发者注册自定义 IO 线程                       │
│  • 独立处理 block/net 等 IO 请求                     │
└─────────────────────────────────────────────────────┘
```

> 总结：主线程负责全局调度管理，IO 线程负责处理 IO 事件，两者协同提升 QEMU 的整体性能。

---

## 六、分析方法论总结

### 四步走策略

1. **启动命令**
   - 使用 `-M virt -s -S --nographic` 建立可观测、可控的调试环境
   - 可通过外部 riscv64 GDB 连接客户机

2. **追踪初始化**
   - 用 GDB 调试 QEMU 本身
   - 在 `virt_machine_init` 和 `virt_machine_instance_init` 下断点
   - 追踪调用链：`main() → qemu_init() → qemu_create_machine()`
   - 重点分析 `machine_init` 和 `machine_done` 函数

3. **理解固件加载**
   - 明确加载时机（machine done 阶段）
   - 理解默认加载 OpenSBI 的行为

4. **观察客户机执行**
   - 用 GDB 连接客户机
   - 观察 PC 从 `0x1000` 跳转到 OpenSBI 入口地址
   - 建立源码到现象的对应关系

### 核心要点

- 不要死记函数名，重点是**建立分析框架**
- 这套方法论适用于分析其他架构、其他机器模式
- 动手实践：用 GDB 亲自调试一遍

---

## 随堂测验

（视频提供在线测验，可点击链接巩固学习内容）

---

## 相关资源

- QEMU 训练营 2026 报名：https://opencamp.cn/gevico/camp/2026/register?code=d6EdXAxro0eFJ
- 线上交流群：1032308510
- 训练营时间表：
  - 基础阶段：4 月 27 日 ~ 5 月 10 日
  - 专业阶段：5 月 11 日 ~ 6 月 14 日
  - 项目阶段：6 月 29 日 ~ 8 月 08 日