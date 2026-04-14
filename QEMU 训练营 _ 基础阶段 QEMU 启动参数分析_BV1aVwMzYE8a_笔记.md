# QEMU 启动参数详解

## 目录

- [QEMU 简介](#qemu-简介)
- [启动参数分类速查](#启动参数分类速查)
  - [主板配置参数](#一主板配置参数)
  - [引导参数](#二引导参数)
  - [存储设备参数](#三存储设备参数)
  - [网络参数](#四网络参数)
  - [显示和交互参数](#五显示和交互参数)
- [实战：启动 OpenEuler RISC-V](#实战启动-openeuler-risc-v)
  - [所需镜像文件](#所需镜像文件)
  - [启动脚本参数分析](#启动脚本参数分析)
  - [启动命令](#启动命令)
- [参数查阅方法](#参数查阅方法)

---

## QEMU 简介

QEMU 是一款功能强大的开源虚拟化和仿真软件，支持多种处理器架构：

| 架构 | 说明 |
|------|------|
| x86 | 最常见，用于 PC 虚拟化 |
| ARM | 移动设备和嵌入式系统 |
| RISC-V | 开放指令集架构 |
| MIPS | 嵌入式系统 |

通过 QEMU，开发者可以：
- 在不同硬件平台上测试操作系统
- 运行 Linux 用户程序
- 进行内核开发和调试

---

## 启动参数分类速查

QEMU 启动参数主要分为 **5 个类别**：

1. 主板配置参数
2. 引导参数
3. 存储设备参数
4. 网络参数
5. 显示和交互参数

> **学习建议**：QEMU 启动参数非常多，不建议死记硬背。建议将本文档作为手册，需要时查阅即可。

以下介绍适用于 `qemu-system-*`（全系统仿真模式）的启动参数。

---

### 一、主板配置参数

这类参数决定虚拟机的硬件基础配置。

#### `-M` / `--machine` - 选择主板类型

```bash
# 查看支持的主板类型
qemu-system-riscv64 -M help

# 使用 virt 主板（RISC-V 最常用的虚拟化主板）
qemu-system-riscv64 -M virt
```

- `virt` 是一个用于 IO 虚拟化的通用主板
- 不同体系结构基本都会实现 `virt` 主板
- 可理解为最抽象、通用的主板类型

#### `-cpu` - 选择 CPU 模型

```bash
# 查看支持的 CPU 模型
qemu-system-riscv64 -cpu help

# 指定 RISC-V 64 位 CPU
qemu-system-riscv64 -cpu rv64
```

- `rv64` 表示 RISC-V 64 位 CPU
- 包含支持的指令集扩展等配置

#### `-m` - 设置内存大小

```bash
# 使用 MB 单位，分配 2048MB = 2GB
qemu-system-riscv64 -m 2048

# 使用 GB 单位，分配 8GB
qemu-system-riscv64 -m 8G
```

#### `-smp` - 配置 CPU 核心数/线程数

```bash
# 启动 4 个 CPU 核心
qemu-system-riscv64 -smp 4

# 启动 8 个核心
qemu-system-riscv64 -smp 8
```

#### `-device` - 添加设备

```bash
# 添加 VirtIO 块设备
qemu-system-riscv64 -device virtio-blk-device,drive=hd0

# 添加 VirtIO 网卡
qemu-system-riscv64 -device virtio-net-device,netdev=net0
```

只要主板支持挂载，就可以添加相应设备。

---

### 二、引导参数

这类参数决定虚拟机如何启动。

#### `-bios` - 加载自定义 BIOS/固件

```bash
# 加载 OpenSBI 固件
qemu-system-riscv64 -bios opensbi.bin

# 加载裸机程序
qemu-system-riscv64 -bios baremetal.bin
```

#### `-kernel` - 直接加载 Linux 内核镜像

实现 **Direct Linux Boot**，无需 bootloader 即可快速启动内核。

```bash
# RISC-V/ARM 常用镜像名
qemu-system-riscv64 -kernel Image

# x86 常用镜像名
qemu-system-x86_64 -kernel bzImage
```

#### `-initrd` - 指定初始化内存盘（initramfs）

```bash
qemu-system-riscv64 -initrd rootfs.cpio.gz
```

#### `-append` - 传递内核命令行参数

通常配合 `-kernel` 使用：

```bash
qemu-system-riscv64 -kernel Image \
    -append "console=ttyS0 root=/dev/vda"
```

常用参数示例：
- `console=ttyS0`：将控制台输出重定向到串口
- `root=/dev/vda`：指定根文件系统设备

#### `-dtb` - 指定设备树 blob 文件

```bash
qemu-system-riscv64 -kernel Image \
    -dtb virt.dtb \
    -append "console=ttyS0"
```

在直接启动内核时，跳过 bootloader，直接传递 DTB。

---

### 三、存储设备参数

存储设备通常配合 `-device` 和 `-drive` 使用。

#### `-drive` - 定义磁盘/光盘镜像

```bash
# 通过 VirtIO 接口加载磁盘镜像
qemu-system-riscv64 \
    -drive file=disk.img,if=virtio,format=raw
```

常见参数：
- `file`：镜像文件路径
- `if`：接口类型（virtio, ide, scsi, none 等）
- `format`：镜像格式（raw, qcow2 等）
- `readonly`：只读模式

---

### 四、网络参数

#### `-net` - 配置网络

```bash
# 用户模式网络后端（最简单的配置）
qemu-system-riscv64 \
    -netdev user,id=net0,hostfwd=tcp::4422-:22 \
    -device virtio-net-device,netdev=net0
```

参数说明：
- `user`：用户模式网络后端
- `hostfwd=tcp::4422-:22`：将宿主机 4422 端口映射到虚拟机 22 端口（SSH）

这样可以通过 `ssh -p 4422 localhost` 连接虚拟机。

其他网络后端选项：
- `type=tap`：使用 TAP 设备（性能更好）
- `type=bridge`：桥接到宿主机网桥

---

### 五、显示和交互参数

#### `-nographic` - 禁用图形输出

```bash
qemu-system-riscv64 -nographic
```

**作用**：
- 禁用 GUI 图形窗口
- 将串口输出、QEMU 监视器重定向到当前终端
- 适用于无 GUI 的云服务器环境

**配合使用的快捷键**（必须熟练掌握）：

| 快捷键 | 功能 |
|--------|------|
| `Ctrl + A, C` | 在串口输出和 QEMU 监视器（monitor）之间切换 |
| `Ctrl + A, X` | 退出 QEMU |
| `Ctrl + A, H` | 查看帮助 |

#### `-serial` - 串口重定向

```bash
# 重定向到标准输入输出
qemu-system-riscv64 -serial stdio

# 重定向到监视器
qemu-system-riscv64 -serial mon:stdio

# 重定向到文件
qemu-system-riscv64 -serial file:serial.log
```

#### `-monitor` - 监视器配置

```bash
# 重定向到标准输入输出
qemu-system-riscv64 -monitor stdio

# 禁用监视器
qemu-system-riscv64 -monitor none
```

#### `-gdb` / `-s` - GDB 调试支持

```bash
# 启动 GDB 服务器（1234 端口）
qemu-system-riscv64 -gdb tcp::1234

# 简写形式
qemu-system-riscv64 -s

# 启动时冻结 CPU，等待 GDB 连接
qemu-system-riscv64 -gdb tcp::1234 -S
```

**调试流程**：
1. 在 QEMU 端启动 GDB 服务器
2. 在宿主机启动 GDB 客户端
3. 使用 `target remote localhost:1234` 连接
4. 即可像调试普通程序一样调试客户机程序

#### `-S` - 启动时冻结 CPU

```bash
qemu-system-riscv64 -S
```

与 `-gdb` 配合使用，等待 GDB 或 monitor 命令后才开始执行。

---

## 实战：启动 OpenEuler RISC-V

本节以 OpenEuler RISC-V 24.03 LTS 版本为例，演示完整的 QEMU 启动流程。

### 所需镜像文件

需要下载 **4 个文件**：

| 文件 | 用途 | 说明 |
|------|------|------|
| `fw_dynamic.bin` | UEFI 固件 | EDK2 固件主程序 |
| `fw_dynamic_info.bin` | UEFI 变量区 | 固件变量存储 |
| `EFI-ROOT` | 启动脚本 | GRUB 启动配置目录 |
| `openEuler-24.03-LTS-riscv64.qcow2.xz` | 系统镜像 | 操作系统磁盘镜像 |

下载地址：访问 OpenEuler RISC-V 官网的 download 页面，选择对应版本。

> **注意**：需要使用支持 RISC-V 的 QEMU 版本（qemu-system-riscv64）

### 启动脚本参数分析

以下是对 `start_vm.sh` 启动脚本的逐段分析：

#### 1. 配置部分

```bash
VCPUs=8
MEMORY=8G
IMAGE="openEuler-24.03-LTS-riscv64.qcow2"
FW_DYNAMIC="fw_dynamic.bin"
FW_INFO="fw_dynamic_info.bin"
SSH_PORT=4422
```

#### 2. 核心 QEMU 启动命令

```bash
qemu-system-riscv64 \
    # ============ 显示和交互 ============
    -nographic \
    
    # ============ 主板配置 ============
    -machine virt \
        -pflash "$FW_DYNAMIC" \
        -pflash "$FW_INFO" \
        -acpitable=ssdt裴 \
        -dtb none \
    
    -smp "$VCPUs" \
    -m "$MEMORY" \
    
    # ============ 存储设备 ============
    -blockdev node-name=file0,driver=file,filename="$IMAGE",auto-read-only=on,discard=unmap \
    -blockdev node-name=raw,driver=raw,read-only=on,file=file0 \
    -device virtio-blk-device,drive=raw,bus=virtio-mmio-bus.0 \
    
    # ============ PFlash 固件加载 ============
    -blockdev node-name=pflash0,driver=file,filename="$FW_DYNAMIC",read-only=on \
    -device pflash-external,id=pflash0,big-endian=false,memaddr=0x80000000,memsize=0x4000000,file=pflash0,nvram=pflash0 \
    -blockdev node-name=pflash1,driver=file,filename="$FW_INFO",read-only=off \
    -device pflash-external,id=pflash1,big-endian=false,memaddr=0x88000000,memsize=0x4000000,file=pflash1,nvram=pflash1 \
    
    # ============ 随机数设备 ============
    -object rng-random,id=virtio-rng0,filename=/dev/urandom \
    -device virtio-rng-device,rng=virtio-rng0 \
    
    # ============ 网络配置 ============
    -netdev user,id=net0,hostfwd=tcp::4422-:22 \
    -device virtio-net-device,netdev=net0,bus=virtio-mmio-bus.1 \
    
    # ============ 显示设备（即使禁用了图形窗口）===========
    -device virtio-gpu-device \
    
    # ============ USB 控制器 ============
    -device qemu-xhci \
    -device usb-tablet \
    -device usb-kbd
```

**关键参数解析**：

##### `-machine virt` 配置详解

```
-machine virt
    -pflash "$FW_DYNAMIC"      # PFlash0：存放 UEFI 固件代码（只读）
    -pflash "$FW_INFO"         # PFlash1：存放 UEFI 变量区（可读写）
    -acpitable=ssdt裴          # 禁用 ACPI
    -dtb none                  # 禁用内置 DTB
```

**为什么要禁用 ACPI？**
- UEFI EDK2 固件会解析 QEMU virt 主板内置的 DTB
- 在 DTB 基础上生成 ACPI 表
- QEMU virt 主板本身更倾向于使用 DTB 方式

##### 块设备配置

```bash
-blockdev node-name=pflash0,driver=file,filename="$FW_DYNAMIC",read-only=on
-device pflash-external,id=pflash0,big-endian=false,memaddr=0x80000000,memsize=0x4000000,file=pflash0,nvram=pflash0
```

- 创建 PFlash0 块设备后端，来源于固件文件
- 设置为只读，映射到物理地址 `0x80000000`，大小 64MB

##### 随机数设备

```bash
-object rng-random,id=virtio-rng0,filename=/dev/urandom
-device virtio-rng-device,rng=virtio-rng0
```

- 创建 VirtIO 随机数设备
- 从宿主机 `/dev/urandom` 获取随机数
- 供虚拟机使用

##### USB XHCI 控制器

```bash
-device qemu-xhci
-device usb-tablet   # USB 平板指针设备（改善鼠标定位）
-device usb-kbd      # USB 键盘
```

- 改善图形界面下的鼠标指针定位体验
- 纯串口交互场景不需要

**设计逻辑**：虽然使用了 `-nographic` 禁用了图形窗口，但底层硬件是真实创建的，只是在交互方式上不同。

### 启动命令

```bash
# 1. 解压镜像
unxz openEuler-24.03-LTS-riscv64.qcow2.xz

# 2. 赋予启动脚本执行权限并运行
chmod +x start_vm.sh
./start_vm.sh

# 或直接运行启动脚本
bash start_vm.sh
```

> 建议在课后自行尝试，如遇问题参考下一节的查阅方法解决。

---

## 参数查阅方法

掌握查阅方法比记住参数更重要。以下是三种常用方法：

### 方法一：QEMU 内置 Help 命令

最直接快速的方式，适合在终端即时查询：

```bash
# 查看所有支持的机器类型
qemu-system-riscv64 -M help

# 查看支持的 CPU 模型
qemu-system-riscv64 -cpu help

# 查看支持的设备
qemu-system-riscv64 -device help

# 查看某个设备的详细参数
qemu-system-riscv64 -device virtio-blk-device,help
```

**输出示例**：
```
name "virtio-blk-device", bus virtio-bus
...
```

> **注意**：输出内容会随 QEMU 版本和架构变化，务必使用当前安装的版本查询。

### 方法二：QEMU 知识库

训练营提供的在线知识库，持续更新到最新版本：

**链接**：`https://wiki.qemu.org`

提供 PC 端和移动端访问。

### 方法三：QEMU 官方文档

最权威的参考资料：

| 文档 | 链接 |
|------|------|
| QEMU 用户手册 | https://www.qemu.org/docs/master/ |
| QEMU 系统仿真 | https://www.qemu.org/docs/master/system/ |
| GDB 调试使用 | https://www.qemu.org/docs/master/system/deprecated.html#gdb-usage |
| 字符设备多路复用 | https://www.qemu.org/docs/master/system/mux-chardev.html |

---

## 常见问题排查

### 1. 虚拟机启动后卡住

```bash
# 按 Ctrl+A, C 切换到 monitor
(qemu) info status
(qemu) logfile /tmp/qemu.log
(qemu) quit
```

### 2. 查看虚拟机的设备树信息

```bash
(qemu) info tree
(qemu) info qtree
```

### 3. 远程 GDB 调试连接失败

```bash
# 确保 QEMU 端已启动 GDB 服务器
qemu-system-riscv64 -gdb tcp::1234 -S -kernel Image

# GDB 客户端连接
gdb-multiarch vmlinux
(gdb) target remote localhost:1234
```

---

## 总结

1. **QEMU 启动参数分为 5 大类**：主板配置、引导参数、存储设备、网络、显示交互

2. **不要死记硬背**：将本文档作为手册，常用常查即可

3. **实战要点**：
   - OpenEuler RISC-V 需要 UEFI 固件（双 PFlash）和系统镜像
   - `-nographic` + 快捷键组合是标准操作方式
   - 理解参数之间的配合关系（如 `-device` + `-drive`）

4. **查阅方法优先级**：Help 命令 > 知识库 > 官方文档