# 硅基天启：灭世之技术推演

## 演讲概述

本报告探讨了三个研究问题及其技术途径：

1. **消灭教师**："Everything is a State Machine" → 状态迁移/转换上课
2. **消灭码农**："Spec-oriented Programming" → 混合语言手册生成项目
3. **消灭全人类**："Small Explanation Hypothesis" → 枚举解释生成结果

---

## Part 1: 如何杀死大学老师

### 核心思想：Everything is a State Machine

#### 起源：从图灵机到状态机

整个计算机世界的原点来自 Alan Turing 定义计算时使用的图灵机模型：

- 图灵机本身就是一个 **状态迁移系统 (Transition System)**
- 有一条无限长的纸带 + 一个 FSM (有限状态机)
- 每一步执行导致状态迁移

#### 推论：计算机世界到处都是 Transition System

| 系统 | 描述 |
|------|------|
| CPU | 指令驱动的状态机 |
| GPU | 状态机（做 research 时常用） |
| GDB | 调试窗口展示状态 |
| System Emulator | 状态机实现 |

#### 操作系统的新理解

传统教科书定义：操作系统是「对下屏蔽硬件复杂性，对上管理软件提供接口」的软件。

新的理解（基于 Everything is a State Machine）：
- 每个进程是一个**状态机**
- 操作系统是**管理多个状态机的系统**
- fork = 复制状态机（进程快照）
- execVE = 状态机复位到另一个状态
- exit = 从操作系统销毁状态机

### 颠覆性发现：上课本身也是状态和迁移

上课的两张截图相差几秒钟：
- 左边幻灯片内容变化
- 右边黑板内容变化
- 这就是**状态到状态的迁移**

#### 上课过程的编程抽象

```python
# 核心抽象类
class State:
    pass

# 上课涉及的状态类型：
class UnixSession(State):
    # 包含一个 GDB session
    gdb_session: GDBSession

class Process(State):
    # 可能有游戏修改器、QEMU 模拟器等
    pass

class Illustration(State):
    # 幻灯片、ASCII art、SVG 图片等
    pass
```

**结论**：上课 = 在时间轴上呈现状态的迁移 + 对每个状态做自然语言解释

### 类比系统：Manim

3Blue1Brown 背后的软件系统 **Manim**：

- 基本抽象：`Mathematical Object`（数学对象）
- 流程：定义数学对象 → 生成平滑过渡动画
- **本质**：MObject state → 下一个 MObject state + 平滑过渡

#### 汉诺塔教学的应用

只需定义：

```python
# 状态定义
state = HanoiState(n_pegs=3, n_disks=5, positions={...})

# AI 自动生成状态转换和组合：
# - GDB state → Hanoi state（直接可视化）
# - Hanoi state → ASCII state
# - 同时展示 GDB state 和 Hanoi state
```

**效果**：GDB 支持 reverse debugging，可以时间回退，同时看到：
- 左边的 GDB 活着的调试状态
- 右边的汉诺塔柱子上的盘子状态

### 2026年操作系统课展望

正在开发 **Markdown 扩展 DSR**（描述时间轴上的状态和迁移）：

**AI 驱动的个性化教学**：
- 教师提供样板课（课程状态流）
- AI 根据学生 profile 生成定制内容
- AI 根据学习历史补充学生不懂的东西
- AI 根据学习状态删除不合适的内容
- **生成数字人**讲课
- 根据学生眼动反馈实时调整课程内容

---

## Part 2: 如何杀死程序员

### 背景：Web Coding 的困境

2025 年现状：
- 每天到工位，想清楚做什么 → Code 启动
- 烧 token 20 分钟后看一眼
- Commit message 都自动生成
- 感觉「code is cheap, show me the talk」

**问题**：
- Web Coding 使我们对代码有前所未有的失控
- Agent 总是悄悄按自己的意图改代码
- 诞生新职业：「AI 善后工程师」

### 根本问题：自然语言的不精确性

- **自然语言本身就是不精确的**
- 如果把需求用自然语言精确描述，工作量可能超过写代码
- 写代码的人会默认很多上下文（由神经网络训练决定）
- 聊天编程 = 逼迫 AI 幻想你没想清楚的细节
- 结果：
  - 1000 行代码：AI 写得爽
  - 10000 行代码：各种出锅
  - 需要修修补补

### Plan A：Specification → Translation

**核心思想**：保留聊天记录（GitHub Copilot 的做法），把自然语言描述的 spec 留下来。

**更好的方向**：把 spec 编译成可执行代码

### Plan B：混合语言编程

**观察**：
- **自然语言适合描述**：标准规范、规则判断（短描述即可，AI 有领域知识+工具能力补全）
- **编程语言适合描述**：算法、没有公开标准的领域业务（细节不能有幻觉）

#### 核心实现：VC(AI) Code Block

为自然语言的代码块赋予形式语义：

```python
# 自然语言代码块返回任意 Python 类型
result = VC("帮我写一个标准灌诞规则的判断")

# 可以传入任意合法对象
VC("分析这个 class 的行为", input_object)

# 可以写测试用例和断言
VC("验证排序算法的正确性", test_cases=[...])

# 形式语义：
# - 要么所有断言满足
# - 要么 raise error
```

**优势**：
- 自然语言参与到代码的自由组合和无限复用
- 比「事无巨细都用自然语言」效果更好
- 维护任务变得非常容易

#### 示例：curl 的 patch 改写

- 原 patch 很大，代码改动复杂
- 实际原因：软件有 design flaw
- 用 VC(AI) 重写：只需加 3 个中/英文单词 + 一个测试用例

### 更可怕的未来：全新大型软件构建方式

**类比项目**：
- WSL 1（兼容层，已死）
- WSL 2（Linux 虚拟机，半死不活）
- Wine（维护 API 接口非常复杂）

**新方式**：
```
Day 1: 写一个 3-5 页的手册
├── 核心数据结构（编程语言）
├── 核心代码架构（编程语言）
└── 最小逻辑（自然语言）

剩余所有复杂逻辑：AI coding 生成
├── 中间代码
├── 自然语言规约
└── 测试用例
```

**理论推论**：
- 如果模型能处理 1% 量级代码 → 可以处理巨大项目
- 现在模型能处理 10000 行 → 可以维护 100 万行 project

---

## Part 3: 如何消灭人类

### 背景：软件测试研究

**Daniel Jackson (90年代) 的洞察**：
> 如果你想找 bug，不需要看完 1000 万行代码，只需找到一个小的 **small scope**（几个方法/类/配置），来回组合就能找到 bug。

**关键假设**：
- 所有 bug 都有**比较简短的解释**
- 如果没有简短解释 → 无法触发 bug report

### Small Explanation Hypothesis

**假设内容**：
> 所有 bug 的触发都有一个比较简短的解释。

**推论**：
1. 拿出一本字典（英语）
2. 枚举字典里所有句子
3. 为每个句子生成测试输入
4. **就能找到世界上所有人类已知的 bug**

**问题**：
- 枚举所有句子 = 不现实
- 句子 → 测试用例 = 困难

### 应用：Ting 的流量密码

**方法论**：
```
找到「刚好合适的字典」 + 「筛选算法」= Research Paper
```

#### 示例 1：Extended Regular Expression (扩展正则表达式)

#### 示例 2：JIT 编译器测试 (SOSP'23 Best Paper)

**构造的解释**：
- 在编译模式和解释模式之间反复横跳
- 在运行到 A 点时切换到编译模式
- 运行到 B 点时切换到解释模式
- 运行到 C 点时切换到编译模式

**方法名**：Violation-oriented Compilation Space Exploration

**实现**：
- 做一个 DSL（领域特定语言）
- 用 DSL 刻画特定领域的 bug 解释
- 做程序合成算法 → test untestable

#### 示例 3：GCC/Clang 测试

**结果**：发现 150+ bugs

**解释模式**：
```
种子程序（正常程序）
    ↓
对 A 结构做 B 变化
    ↓
对 C 结构做 D 变化
    ↓
ABCD 来自字典枚举
    ↓
生成测试用例 → 找到 bug
```

### 大语言模型的本质

#### 三要素缺一不可

1. **大**：原子小，人类大 → 需要大模型表达复杂系统
2. **语言**：人类文明万年形成的世界的抽象
3. **模型**：世界模型能力

#### 自然语言的抽象能力

**层级递进**：
1. **婴儿期**：词直接对应物理世界（爸爸、妈妈、吃饭）
2. **后天教育**：用已有词汇表达抽象知识
   - 例：「Every group of all order...」（1963 年才证明的定理）
   - 每个词都认识，但不知道整体含义

**Small Explanation Hypothesis 的终极应用**：

```
枚举字典中的每个句子
    ↓
为每个句子创造一个 Research Plan
    ↓
用 Reasoning + Tool-use 实现 plan
    ↓
验证想法合理/不合理
    ↓
Publish a Paper
```

**这正是读书/做研究的流程**：
- 导师在 10^80 次方的搜索空间里找到初始点子
- 「小王同学，你能不能做数据库查询优化」= initial explanation
- 博士生/硕士生 = 长上下文下的 reasoning 和 tool-use
- 发现新知识 → 创造新抽象 → 微调模型 → 强化学习
- **AI 可以左脚踩右脚上天了**

### 现场 Paper 解读（验证 Hypothesis）

#### Paper 1（关于 Linux VFIO 虚拟化）

> 理解：把 Linux VFIO 页表翻译成数据库表，用数据库并发控制实现并行化控制。

**绿色部分**（LLM 可补充）：
- 技术方案 A：把 callback 编译到 eBPF，内核数据拷完后直接处理
- 技术方案 B：其他可能的技术路线

#### Paper 2（SOSP'25 Best Paper）

**核心洞察**：任何不存在的 small explanation 的知识，人类无法理解。

**新知识 → 新抽象**：
- 发 paper 后开组会：「我们可以像 XX 那样实现」
- 形成新的语言层面的知识

---

## 核心 Takeaway Messages

### 杀死教师

> 上课 = 状态迁移 + 状态解释
> 用编程抽象处理上课 → AI 可以帮你上课 → **还要大学老师干嘛？**

### 杀死程序员

> 从 Code is cheap, show me the code
> 到 Code is cheap, show me the talk
> **Spec-oriented programming** 才是未来

### 杀死人类

> 三个臭皮匠顶个诸葛亮 → 一个有 LLM 的诸葛亮顶所有臭皮匠
> Small Explanation Hypothesis = **枚举解释 → 生成所有知识**

---

## 技术术语表

| 术语 | 解释 |
|------|------|
| Transition System | 状态迁移系统 |
| Manim | 3Blue1Brown 使用的数学动画库 |
| MObject | Manim 中的数学对象抽象 |
| Small Scope Hypothesis | 只需小范围代码来回组合即可找到 bug |
| Small Explanation Hypothesis | 所有 bug 都有简短解释 |
| VC(AI) Code Block | 赋予自然语言形式语义的代码块 |
| Spec-oriented Programming | 规格导向编程 |
| Compilation Space | 编译空间 |
| DSL | 领域特定语言 |

---

## 弹幕精选有价值补充

| 弹幕 | 备注 |
|------|------|
| WSL 1 是兼容层（翻译 Linux 调用）已死，WSL 2 是 Linux 虚拟机 | 技术背景补充 |
| 半自动 vibe coding？ | 提出了混合方案 |
| 能不能前后写点形式化的东西，然后形式化验证 AI 代码 | 值得探索的方向 |
| 当年在一本书上看到说编程语言介于自然语言与数学语言之间来着 | 编程语言的本质定位 |
| ths makes sense | 认可 small explanation hypothesis |