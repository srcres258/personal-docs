# QEMU RISC-V CPU 建模流程

## 概述

本节课讲解在 QEMU 中添加全新 RISC-V CPU 型号的完整流程。核心目标是理解如何定义 CPU 类型、填充数据结构、注册到 QOM 系统，并让其在板卡上运行。

## 一、CPU 模型在 QEMU 初始化链路中的位置

当执行 `qemu-system-riscv64 -M virt -CPU rv64` 命令时，QEMU 内部按以下层级处理：

### 1.1 初始化链路流程图

```
┌─────────────────────────────────────────────────────────────────┐
│  第一层：命令行解析                                              │
│  - -M virt：指定使用 virt 机器模型                               │
│  - -cpu rv64：指定具体的 CPU 型号                                │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  第二层：实例化机器模型                                          │
│  - RISC-V virt board 对应 RISC-V VirtState 数据结构             │
│  - 虚拟机顶层对象，包含外设定义、内存布局等                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  第三层：创建 CPU Hart 数组                                      │
│  - 对应 RISC-V hart_set_state（管理 hart 的容器）               │
│  - 根据 -SMP 参数配置核心数量                                    │
│  - 可配置 UMA/NUMA 架构                                         │
│  注意：同一板卡目前只支持同构 CPU（同型号、同扩展组合）         │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  第四层：初始化具体 CPU 核心                                     │
│  - 创建 RISC-V CPU 对象                                         │
│  - 加载 RISC-V CPU Configure 中定义的扩展配置                    │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  第五层~第七层：运行阶段                                         │
│  - TCG 进行指令翻译和执行                                        │
│  - 更新 CPU 寄存器（GPR、FPR、VPU、CSR）                        │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 CPU 模型在初始化阶段的主要职责

- 定义自身支持的指令扩展
- 定义支持的特权级
- 定义内存管理方案
- 将上述信息注册到 QOM 系统，等待板卡调用

## 二、RISC-V CPU 的 QOM 继承关系

RISC-V CPU 遵循 QOM 框架，有三条关键的继承链：

### 2.1 类型定义链（Type Identifier Chain）

```
TypeObject
    ↓ (inherit)
DeviceBase
    ↓ (inherit)
CPUBase
    ↓ (inherit)
RISC-V CPU Type (公共父类型)
    ↓ (派生出具体型号)
├── rv64gc (RV64GC 完整配置)
├── rv32gc (RV32GC 完整配置)
├── shakti-c (厂商类型)
└── ... (其他型号)
```

### 2.2 类结构体链（Class Structure Chain / 接口层）

```
ObjectClass
    ↓ (inherit)
DeviceClass
    ↓ (inherit)
CPUClass
    ↓ (inherit)
RISCVCPUClass
```

**RISCVCPUClass 关键字段**：
- `dc->dcf` (Data Flow Control)：指向 `RISCVCPUDef` 蓝图

### 2.3 实例结构体链（Instance Structure Chain / 属性层）

```
ObjectState
    ↓ (inherit)
DeviceState
    ↓ (inherit)
CPUState
    ↓ (inherit)
RISCVCPU
```

**RISCVCPU 关键字段**：
- `env`：类型为 `CPU_RISCVCPUState`，存储运行时状态（PC、通用寄存器等）
- `cfg`：类型为 `RISCVCPUConfig`，存储该实例的扩展配置

### 2.4 类结构体 vs 实例结构体的区别

| 维度 | 类结构体 (Class) | 实例结构体 (Instance) |
|------|------------------|---------------------|
| 生命周期 | 类型首次使用时调用一次，所有同类型对象共享 | 每个对象实例化时调用一次，各自独立 |
| 存储内容 | 共享信息：蓝图绑定、虚函数表 | 运行时状态：寄存器值、当前 PC |
| 存放位置 | `RISCVCPUClass` | `RISCVCPU.env`、`RISCVCPU.cfg` |
| 配置级别 | 静态配置（蓝图） | 动态运行时状态 |

## 三、添加新 CPU 类型的四步法

以添加 `G233-CPU` 为例，完整流程如下：

### 3.1 第一步：定义类型描述符

```c
// 使用 riscv_cpu_type_name() 生成标准化的类型名称
#define RISCV_CPU_TYPE_NAME(name) TYPE_RISCV_CPU "-" name

// 调用后生成完整类型名：riscv-cpu-G233-CPU
RISCV_CPU_TYPE_NAME("G233-CPU")
```

**命名规范**：
- QOM 中每个 CPU 对象有唯一字符串名称
- 自动添加 `riscv-cpu-` 前缀，避免与其他 target 冲突
- **注意**：类型名一旦定义不可轻易修改，否则可能破坏用户脚本和配置文件的兼容性

### 3.2 第二步：定义 CPU 静态蓝图（RISCVCPUDef）

这是最关键的步骤，定义 CPU 型号的所有静态属性：

```c
static const RISCVCPUDef g233_cpu_def = {
    .max_xlen = 64,                    // 最大位宽：RV64
    .supported_std_std_ext = ... ,     // 默认启用的扩展组合
    .priv_spec = PRIV_VERSION_1_12_0,  // 特权规范版本
    .user_spec = USER_VERSION_2_02,    // 用户级规范版本
    . misa = ... ,                     // MISA 寄存器初始值
    .mxl = RV64,                       // MISA.MXL
};
```

**扩展依赖关系注意事项**：
- RISC-V 扩展之间可能存在依赖关系
- 例如启用向量扩展 `V` 时，需要同时配置 `Zve32f`、`Zve64f` 等
- QEMU 会在 realize 阶段做依赖检查和自动推导
- 作为模型定义者，应在蓝图阶段理清依赖关系，避免运行时错误

### 3.3 第三步：创建 QOM 类型并绑定蓝图

```c
static void g233_cpu_class_init(ObjectClass *oc, void *data)
{
    RISCVCPUClass *mcc = RISCV_CPU_CLASS(oc);
    
    mcc->dcf = &g233_cpu_def;  // 绑定静态蓝图
}

static void g233_cpu_instance_init(ObjectProperty *opaque)
{
    // 实例级初始化（可选）
    // 对于简单 CPU 型号可留空
}
```

**class_init vs instance_init**：

| 函数 | 调用时机 | 用途 |
|------|---------|------|
| `class_init` | 类型首次被使用时，**仅执行一次** | 绑定蓝图、填充虚函数表等共享信息 |
| `instance_init` | 每创建一个对象时执行 | 设置每个实例独有的初始化状态 |

### 3.4 第四步：注册到 QOM 系统

```c
static const TypeInfo g233_cpu_type_info = {
    .name = RISCV_CPU_TYPE_NAME("G233-CPU"),  // 唯一类型名
    .parent = TYPE_RISCV_CPU,                   // 父类型
    .instance_size = sizeof(RISCVCPU),         // 实例大小（无扩展字段时复用）
    .instance_init = g233_cpu_instance_init,   // 实例初始化函数（可选）
    .class_size = sizeof(RISCVCPUClass),       // 类大小
    .class_init = g233_cpu_class_init,         // 类初始化函数
};

static void g233_cpu_register_types(void)
{
    type_register_static(&g233_cpu_type_info);
}

type_init(g233_cpu_register_types)  // 模块初始化时自动注册
```

**关键点**：
- 所有类型信息放入 `type_info` 数组
- 通过 `type_register_static()` 完成注册
- QEMU 启动时自动扫描并注册所有条目，无需手动调用

## 四、验证新 CPU 类型

### 4.1 编译后验证

```bash
# 检查 CPU 型号列表是否包含新类型
qemu-system-riscv64 -cpu help

# 使用新 CPU 启动虚拟机
qemu-system-riscv64 -M virt -cpu G233-CPU

# 通过监视器查看对象树
(qemu) info qom-tree
```

### 4.2 调试建议

如果启动失败，按以下顺序排查：

1. **扩展配置问题**：启用的扩展依赖其他扩展但未启用
2. **特权规范版本兼容性**：某些 CSR 可能需要特定版本支持
3. **启用调试输出**：
   ```bash
   qemu-system-riscv64 -d guest_errors [其他参数]
   ```

## 五、指令级扩展的配置

### 5.1 RISCVCPUConfig 结构体

位于 `riscv-cpu-cfg.h`，每个扩展对应一个布尔字段：

```c
typedef struct {
    bool ext_i;      // 基本整数指令
    bool ext_m;      // 乘法/除法指令
    bool ext_a;      // 原子操作指令
    bool ext_f;      // 单精度浮点
    bool ext_d;      // 双精度浮点
    bool ext_v;      // 向量扩展
    bool ext_zba;    // 位操作扩展 A
    bool ext_zbb;    // 位操作扩展 B
    bool ext_zbs;    // 位操作扩展 S
    bool ext_zicond; // 条件操作扩展
    // ... 更多扩展字段
} RISCVCPUConfig;
```

### 5.2 扩展配置方式

**方式一：蓝图中的静态配置**

在 `RISCVCPUDef` 的 `cfg` 字段中设置默认值。

**方式二：命令行动态开关**

```bash
# 启用额外扩展
qemu-system-riscv64 -M virt -cpu G233-CPU,zba=y,zbb=y

# 禁用某个扩展
qemu-system-riscv64 -M virt -cpu G233-CPU,zbmin=y,disabled
```

命令行参数会**覆盖**蓝图中的默认值。

### 5.3 添加自定义扩展的注意事项

1. **命名规范**：遵循 RISC-V 标准命名（如 `ext_xxx`），自定义扩展建议用 `S_` 前缀
2. **添加字段**：在 `RISCVCPUConfig` 中添加布尔字段
3. **实现功能**：
   - 若扩展添加了新指令：需要在 TCG 前端翻译代码中实现
   - 若扩展添加了新 CSR：需要在 CPU 状态结构体中实现对应寄存器
4. **依赖检查**：QEMU 在 realize 阶段会校验扩展依赖和版本兼容性

## 六、Virt 板卡与 CPU 的关联

### 6.1 Virt Board 的 CPU 配置流程

```
Virt Board 初始化
    ↓
创建 hart_set_state（hart 容器）
    ↓
根据 -SMP 参数和 NUMA 拓扑创建 hart 数组
    ↓
每个 hart 调用 object_new()
    ↓
创建 RISCVCPU 实例
```

### 6.2 object_new() 的内部流程

```c
// QOM 核心函数 object_new() 内部流程：

1. 在类型系统中查找 TypeInfo
2. 根据 instance_size 分配内存
3. 调用 class_init()（仅首次）
   → 绑定蓝图到类
4. 调用 instance_init()
   → 初始化 RISCVCPU 的 env 和 cfg
```

### 6.3 配置拷贝与覆盖

```
蓝图 (RISCVCPUDef)
    ↓ (realize 阶段拷贝)
实例配置 (RISCVCPU.cfg)
    ↓ (命令行参数覆盖)
最终生效配置
```

### 6.4 对象树结构

```
RISC-V VirtState (机器对象)
    └── RISC-V hart-set-state (hart 容器)
        ├── RISCVCPU (hart 0)
        ├── RISCVCPU (hart 1)
        ├── RISCVCPU (hart 2)
        └── RISCVCPU (hart 3)
```

使用 `info qom-tree` 可查看完整对象树。

## 七、完整流程总结

### 7.1 CPU 建模全流程

| 阶段 | 步骤 | 关键操作 |
|------|------|---------|
| 定义 | 1. 定义类型名 | `RISCV_CPU_TYPE_NAME("G233-CPU")` |
| 定义 | 2. 定义蓝图 | `RISCVCPUDef g233_cpu_def` |
| 定义 | 3. 创建类型 | `g233_cpu_class_init()` 绑定蓝图 |
| 定义 | 4. 注册类型 | `type_init()` 注册到 QOM |
| 使用 | 5. 板卡调用 | `object_new()` 创建实例 |
| 使用 | 6. 配置生效 | realize 阶段拷贝并覆盖配置 |
| 运行 | 7. 指令执行 | TCG 翻译执行 |

### 7.2 QOM 设计哲学

**一次定义，多次使用**：
- CPU 模型开发者只需关注类型定义
- 具体实例化由板卡根据命令行参数完成
- 不同板卡可复用同一 CPU 类型

### 7.3 与其他 Target 的通用性

该流程适用于所有 QEMU 支持的架构（x86、ARM、RISC-V 等）：
- 遵循相同的 QOM 范式
- 核心步骤一致：定义蓝图 → 绑定类型 → 注册系统 → 实例化