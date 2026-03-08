# 对于基于使用微软 WSL2 方案，在 Win10/Win11 平台成功安装 Ubuntu 22.04 LTS 定制 Linux 发行版并成功安装 QE 及配套工具链的总结报告

> **文档版本**: v1.0  
> **编写日期**: 2026年3月8日  
> **适用平台**: Windows 10 22H2+ / Windows 11 25H2  
> **目标软件**: Quantum ESPRESSO (QE) 7.5 + PWTK + PWgui + XCrySDen + VESTA

---

## 目录

1. [概述与背景](#1-概述与背景)
2. [硬件环境与适用设备总览](#2-硬件环境与适用设备总览)
3. [技术选型论证](#3-技术选型论证)
4. [通用安装流程（全步骤命令）](#4-通用安装流程)
5. [设备专属参数调整方案](#5-设备专属参数调整方案)
6. [安装过程中遇到的 Bug 及解决方案](#6-安装过程中遇到的-bug-及解决方案)
7. [验证与测试](#7-验证与测试)
8. [结论](#8-结论)

---

## 1. 概述与背景

### 1.1 项目目标

在 Windows 平台上部署基于密度泛函理论（DFT）的第一性原理电子结构计算环境，核心软件为 Quantum ESPRESSO（QE），配套工具包括自动化脚本接口 PWTK、图形化输入生成器 PWgui、晶体结构可视化工具 XCrySDen 以及 VESTA。

### 1.2 核心思路

由于 Quantum ESPRESSO 及其生态系统原生针对 Unix/Linux 开发与优化，在 Windows 上部署必须依赖虚拟化方案。经过对 VirtualBox（Type-2 虚拟机）、WSL1（系统调用翻译层）以及 WSL2（Type-1 轻量级虚拟机）三种路径的全面评估，最终确立 **WSL2 + Ubuntu 22.04 LTS** 作为底层平台。

### 1.3 安装经验来源

本报告整合了在以下三台设备上的实际安装经验：

| 设备代号 | 处理器 | 内存 | 操作系统 | 安装日期 |
|---------|--------|------|---------|---------|
| 旧笔记本 | Intel Core i5-7300HQ (4C/4T) | 12 GB | Windows 10 22H2 | 2026年3月1日 |
| 平板设备 | Intel Core i5-1135G7 (4C/8T) | 8 GB | Windows 10/11 | 2026年3月3日 |
| 新笔记本 | Intel Core Ultra X7 358H (Panther Lake) | 32 GB | Windows 11 25H2 | 2026年3月6日 |

---

## 2. 硬件环境与适用设备总览

### 2.1 DFT 计算对硬件的核心需求

密度泛函理论的计算核心在于迭代求解 Kohn-Sham 方程，涉及：
- **庞大的哈密顿矩阵对角化**：消耗 CPU 浮点算力
- **实空间与倒易空间之间的快速傅里叶变换（FFT）**：消耗内存带宽
- **临时波函数与电荷密度的频繁磁盘读写**：消耗存储 I/O

因此，DFT 计算对 **CPU 核心数、内存容量、存储 I/O 速度** 三者均有苛刻要求。

### 2.2 三台设备的硬件约束对比

| 硬件指标 | 旧笔记本 (i5-7300HQ) | 平板 (i5-1135G7) | 新笔记本 (Ultra X7 358H) |
|---------|---------------------|------------------|------------------------|
| 物理核心数 | 4 (无超线程) | 4 (8线程) | 16 (6P + 8E + 2LP) |
| 可用内存 | 11.9 GB | 7.84 GB | 31.5 GB |
| 存储架构 | 119GB SSD + 932GB HDD | 单盘 SSD | NVMe Gen4/5 SSD |
| GPU | GTX 1050 (4GB, FP64 极弱) | 集成 Iris Xe | 集成 Xe3 Arc |
| 瓶颈分析 | 内存紧张、双盘异构 | **内存极度紧张** | 无明显瓶颈 |

### 2.3 GPU 加速的可行性评估

**结论：全部三台设备均不适合 GPU 加速 QE 计算。**

- GTX 1050：FP64 吞吐量仅为 FP32 的 1/32，4GB 显存在加载哈密顿矩阵时立刻溢出
- 集成显卡（Iris Xe / Xe3 Arc）：不支持 CUDA，QE 的 GPU 加速路径依赖 CUDA Fortran/OpenACC
- 正确策略：GPU 仅用于图形渲染（VESTA 的 3D 晶体模型显示），计算保持纯 CPU 模式

### 2.4 关于 WSL2 在 Nvidia GPU 平台上的潜在优势说明

虽然本报告涉及的三台设备均不具备适合 QE GPU 计算的 Nvidia 高性能显卡，但从技术路线角度看，**WSL2 在配备 RTX 系列及更高计算能力 Nvidia GPU 的 Windows 平台上具有明显潜在优势**：

1. **驱动调用链更顺滑**：WSL2 可直接复用 Windows 宿主机侧已安装的 Nvidia 驱动，无需像传统双系统或虚拟机方案那样分别维护两套图形/计算驱动栈。
2. **CUDA 工具链集成更直接**：在支持的 Nvidia 平台上，可在 WSL2 内安装 Linux 侧 CUDA 用户态工具链，而底层驱动仍由 Windows 统一管理，减少驱动版本错配和重复维护成本。
3. **开发体验优于传统桌面虚拟机**：相较 VirtualBox 一类通用虚拟机，WSL2 对 GPU 计算、文件系统互通、终端开发和图形界面集成的支持更自然，更适合“Windows 作为日常工作台 + Linux 作为计算环境”的混合工作流。
4. **适合科学计算软件栈的统一维护**：对于需要同时使用 Nvidia 驱动、CUDA、MPI、Python 科学计算环境及 Linux 原生编译工具链的场景，WSL2 往往比原生 Windows 方案更容易贴近 Linux 服务器端的实际部署环境。

但必须明确：**上述内容属于架构层面的优势分析，而非本文的实测结论。** 本报告**没有在包含 RTX 系列及更高计算能力 Nvidia GPU 的高性能设备上完成 QE GPU 加速、CUDA 工具链兼容性或相关性能测试**，因此不能据此直接给出 GPU 版 QE 的性能承诺或可复现结论。

---

## 3. 技术选型

### 3.1 虚拟化方案对比

| 核心架构指标 | VirtualBox | WSL1 | WSL2 + WSLg |
|------------|-----------|------|-------------|
| 底层机制 | Type-2 应用级虚拟机 | 系统调用翻译层 | Type-1 Hyper-V 轻量化 |
| Linux 内核 | 完整独立内核 | 无真实内核 | 微软定制的真实 Linux 内核 |
| 内存管理 | **静态独占**（分配即锁定） | 动态共享 | **动态共享**（自动伸缩） |
| Linux 文件系统 I/O | 极慢（模拟存储控制器） | 极慢（NTFS 翻译） | **近原生速度**（ext4 on VHDX） |
| GUI 支持 | 需 VNC/远程桌面 | 需第三方 X-Server | **WSLg 原生集成** |
| 启动时间 | 慢（整机启动） | 快 | **极快**（~1秒） |

**结论：WSL2 在内存效率、I/O 性能、GUI 集成三个维度上全面碾压其他方案。**

若宿主机配备受支持的 Nvidia GPU，则 WSL2 还额外具备“Windows 侧统一驱动管理 + Linux 侧 CUDA/科学计算工具链使用”的组合优势。这一点是其相较传统桌面虚拟机的重要附加价值。但本文未在 RTX 系列及以上 Nvidia 平台上做实测，故此处仅作路线说明。

此外，WSL2 已在本报告对应的实际安装环境中验证，可以较为丝滑地在 Windows 侧通过 VS Code 直接打开、编辑、运行和管理 WSL 内部的代码、脚本与项目文件。这一点对于不熟悉 Emacs、Vim 及其衍生编辑器的用户尤其重要：既能保留 Linux 原生开发/编译/运行环境，又能继续使用图形化、现代化的 Windows IDE 工作流，从而显著降低学习与维护成本。

### 3.2 Ubuntu 版本选择：为何是 22.04 LTS 而非 24.04 LTS

Ubuntu 22.04 LTS（代号 Jammy Jellyfish）优于 24.04 LTS 的关键原因：

1. **XCrySDen 依赖完整性**：XCrySDen 依赖 `libtogl2`、`libglu1-mesa`、`libxmu6` 等传统库。Ubuntu 24.04 对这些库进行了激进清理，导致安装 XCrySDen 时抛出 `missing destination file operand after 'libtogl2'` 致命错误
2. **预编译 .deb 包兼容性**：社区维护的 QE 预编译包（Pranab Das 项目）以 Ubuntu 22.04 作为编译靶机
3. **长期支持保障**：Canonical 承诺提供 5 年（至 2027 年 4 月）免费安全更新

### 3.3 QE 部署范式选择

| 部署方案 | 优势 | 劣势 | 适用场景 |
|---------|------|------|---------|
| APT 直装 (`sudo apt install quantum-espresso`) | 零门槛一键安装 | 版本陈旧（仅 QE 6.7），无架构优化 | 仅用于功能验证 |
| 源码编译 (`./configure && make`) | 性能极致（-march=native） | 门槛极高，依赖复杂 | 高性能需求（新硬件） |
| **预编译 .deb 包** | 新版本 + 简单安装 | 通用编译，非定制优化 | **推荐方案**（平衡性能与易用性） |

---

## 4. 通用安装流程

> 以下为适用于全部三台设备的基础安装步骤。设备专属参数调整见第 5 节。

### 阶段一：Windows 宿主机虚拟化基础设施激活

#### 步骤 1.1：激活虚拟化组件

以 **管理员权限** 打开 PowerShell，执行：

```powershell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

**执行完毕后必须重启计算机**，以使主板固件与 Windows 内核的虚拟化层建立绑定。

#### 步骤 1.2：部署 WSL2 与 Ubuntu 22.04

重启后，再次以管理员权限打开 PowerShell：

```powershell
wsl --update
wsl --set-default-version 2
wsl --install -d Ubuntu-22.04
```

安装完成后，系统弹出 Ubuntu 终端窗口，按提示创建 UNIX 用户名与密码。

> **注意**：`wsl --update` 会同时静默安装 WSLg 组件（Wayland 驱动层），无需再安装 VcXsrv 等第三方 X-Server。

#### 步骤 1.3：创建 `.wslconfig` 资源限制文件

在 Windows 资源管理器地址栏输入 `%USERPROFILE%`，进入用户根目录（如 `C:\Users\你的用户名\`），新建文本文件重命名为 `.wslconfig`（确保去掉 `.txt` 后缀）。

文件内容根据设备硬件配置调整（详见第 5 节），以下为通用模板：

```ini
[wsl2]
memory=8GB
processors=4
swap=0
```

保存后在 PowerShell 执行：

```powershell
wsl --shutdown
```

重新打开 Ubuntu 终端，新配置即刻生效。

---

### 阶段二：Ubuntu 系统环境初始化

#### 步骤 2.1：系统更新与底层依赖库安装

```bash
sudo apt update && sudo apt upgrade -y
```

一次性安装支撑计算与图形渲染的全部底层库：

```bash
sudo apt install -y build-essential gfortran libopenmpi-dev openmpi-bin \
  libfftw3-dev liblapack-dev tcl tcllib tcl-tclreadline tcl-thread \
  iwidgets4 tk libglu1-mesa libxmu6 imagemagick wget
```

> **作用**：这些库涵盖 C/Fortran 编译器、OpenMPI 消息传递接口、FFT 数学库、Tcl/Tk 图形微件库，是后续预编译包正确解析动态链接的前提。

---

### 阶段三：Quantum ESPRESSO 核心部署

#### 步骤 3.1：下载预编译 .deb 包

```bash
cd ~
wget https://github.com/pranabdas/espresso/releases/download/qe-7.5-1/quantum-espresso_7.5-1_amd64.deb
```

> **⚠️ 常见 Bug #1**：命令拼写错误。曾有实际案例将 `wget` 误打为 `wdgt`，导致 `Command 'wdgt' not found` 错误，随后 `apt install` 因找不到文件报 `E: Unsupported file` 错误。详见第 6 节。

#### 步骤 3.2：安装 QE

```bash
sudo apt install ./quantum-espresso_7.5-1_amd64.deb
```

> **注意**：`./` 前缀不可省略，它告诉 APT 从本地路径而非远程源查找文件。

#### 步骤 3.3：配置环境变量

```bash
echo 'export PATH="/opt/espresso/7.5:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

#### 步骤 3.4：验证安装

```bash
pw.x --version
```

如果输出 QE 版本号，说明核心安装成功。

---

### 阶段四：辅助工具链部署

#### 步骤 4.1：PWTK（PWscf ToolKit）自动化脚本接口

PWTK 是基于 Tcl 的脚本接口，用于自动化参数扫描（如 ecutwfc 收敛性测试、K 点网格密度测试）。

```bash
mkdir -p ~/software && cd ~/software
wget http://pwtk.ijs.si/download/pwtk-3.2.tar.gz
tar -zxvf pwtk-3.2.tar.gz
echo 'export PATH="$HOME/software/pwtk-3.2:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

> PWTK 无需编译，解压后将目录追加到 `$PATH` 即可使用。

#### 步骤 4.2：XCrySDen 安装与 Wayland 兼容性修复

安装 XCrySDen：

```bash
sudo apt install -y xcrysden
```

**关键修复步骤**（不执行此步骤，XCrySDen 在 WSLg 环境下 **100% 崩溃**）：

```bash
mkdir -p ~/.xcrysden
cp /usr/share/xcrysden/Tcl/custom-definitions ~/.xcrysden/
sed -i 's/#set toglOpt(accum) false/set toglOpt(accum) false/g' ~/.xcrysden/custom-definitions
```

> **原因**：WSLg 默认采用 Wayland 协议作为图形合成器，而 XCrySDen 的 Togl 控件基于老旧的 X11 机制。两者底层冲突会导致启动时抛出 `Error in startup script: Couldn't configure togl widget` 致命错误。上述命令通过禁用硬件累积缓冲区来规避此冲突。

验证：

```bash
xcrysden
```

图形界面应无障碍地呈现在 Windows 桌面上。

#### 步骤 4.3：VESTA 部署（Windows 端）

**绝对不要在 WSL2 中安装 Linux 版 VESTA。** 正确做法：

1. 从 [VESTA 官网](https://jp-minerals.org/vesta/) 下载 Windows 64 位版本（`VESTA-win64.zip`）
2. 在 Windows 系统中解压并直接运行
3. 访问 WSL2 内部文件的路径：`\\wsl.localhost\Ubuntu-22.04\home\用户名\`

> **优势**：VESTA 在 Windows 端可直接调用显卡进行硬件加速 3D 渲染，性能远超在 WSL2 内部运行。

#### 步骤 4.4：PWgui 图形化输入生成器（可选）

PWgui 用于图形化构建 QE 输入文件（&CONTROL、&SYSTEM、&ELECTRONS 等 Namelist）。安装方式与 PWTK 类似，从官方站点下载并解压即可。在 WSL2 终端中调用 `./pwgui`，图形窗口通过 WSLg 自动呈现在 Windows 桌面上。

---



## 5. 设备专属参数调整案例

### 5.1 旧型号笔记本（i5-7300HQ / 12GB / Win10）

#### `.wslconfig` 配置

```ini
[wsl2]
# 限制 WSL2 内存为 8GB，留 4GB 给 Windows
memory=8GB
# 释放全部 4 个物理核心
processors=4
# 禁用 swap，防止 HDD 的低速读写拖垮系统
swap=0
```

#### 并行计算指令

```bash
mpirun -np 4 pw.x -in input.in > output.out
```

- 若 Windows 桌面严重卡顿，降为 `-np 2` 或 `-np 3`
- **绝不要** `-np` 超过 4

#### 存储策略

- **计算工作区**：必须在 Ubuntu 内部家目录 `~/` 下执行，禁止在 `/mnt/c/` 下运行
- **冷数据归档**：计算完成后将 `.save` 文件夹通过 `mv` 命令转移至 `/mnt/d/`（HDD）

---

### 5.2 平板设备（i5-1135G7 / 8GB）

#### `.wslconfig` 配置

```ini
[wsl2]
# 8GB 总内存，仅分配 5GB 给 WSL，留 3GB 给 Windows
memory=5GB
# 4 个逻辑处理器
processors=4
# 开启 swap 防止 OOM 直接闪退
swap=4GB
```

> **注意**：该设备内存为所有设备中最受限的。必须开启 swap 作为安全网。

#### 并行计算指令

```bash
mpirun -np 4 pw.x -in input.in > output.out
```

- i5-1135G7 为 4C/8T，但 DFT 计算是浮点密集型，超线程收益有限
- `-np 4` 即为最优配置

#### 特别注意

- 体系原子数建议不超过 50-100 个（5GB 内存约束）
- 若内存溢出 (OOM)，减小 `ecutwfc` 或使用更稀疏的 K 点网格
- 长时间满载计算注意散热，移动端处理器会降频

---

### 5.3 2026新款笔记本（Ultra X7 358H / 32GB / Win11 25H2）

#### `.wslconfig` 配置

```ini
[wsl2]
# 32GB 内存，分配 24GB 给 WSL，留 8GB 给 Windows
memory=24GB
# Panther Lake 架构 16 核，分配 14 个
processors=14
# 开启镜像网络模式（Win11 25H2 特色，便于使用宿主机代理）
networkingMode=mirrored
# 启用自动内存回收，非常适合大内存机器
autoMemoryReclaim=gradual
# 启用 GUI 应用支持
guiApplications=true
```

#### 并行计算指令

Panther Lake 采用P核 + E核混合架构，需根据任务规模智能调度：

```bash
# 小体系/追求最高单核频率：仅使用 P-core
mpirun -np 6 --bind-to core pw.x -in input.in > output.out

# 大体系/生产计算：混合使用 P+E 核心
mpirun -np 12 --bind-to core pw.x -in input.in > output.out
```

**重要**：在 `~/.bashrc` 中添加，防止 MPI/OpenMP 线程冲突：

```bash
echo 'export OMP_NUM_THREADS=1' >> ~/.bashrc
source ~/.bashrc
```

#### 存储策略

- NVMe SSD 无需区分冷热数据
- 在 QE 输入文件中设置 `disk_io='low'` 减少 SSD 写入，延长寿命

#### 进阶方案：Intel OneAPI 源码编译

对于 Ultra X7 358H（Panther Lake）这类新架构高性能设备，推荐使用 Intel OneAPI + MKL + Intel MPI 对 QE 7.5 进行源码编译。需要强调的是，实际安装验证表明，本机可用编译器链为 `ifx + icx + mpiifx`，而非旧资料中常见的 `ifort + mpiifort`。

**安装 Intel OneAPI 编译环境：**

```bash
# 添加 Intel 软件源
wget https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
sudo gpg --dearmor -o /usr/share/keyrings/intel-sw-products-keyring.gpg GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
echo "deb [signed-by=/usr/share/keyrings/intel-sw-products-keyring.gpg] https://apt.repos.intel.com/oneapi all main" \
  | sudo tee /etc/apt/sources.list.d/oneapi.list
sudo apt update

# 安装编译器、MKL 数学库和 MPI 库
sudo apt install -y intel-oneapi-compiler-fortran \
  intel-oneapi-compiler-dpcpp-cpp \
  intel-oneapi-mkl intel-oneapi-mpi \
  intel-oneapi-mkl-devel intel-oneapi-mpi-devel

# 激活环境
echo "source /opt/intel/oneapi/setvars.sh > /dev/null 2>&1" >> ~/.bashrc
source ~/.bashrc
```

**针对 Panther Lake 编译 QE：**

```bash
cd ~
wget https://gitlab.com/QEF/q-e/-/archive/qe-7.5/q-e-qe-7.5.tar.gz
tar -zxvf q-e-qe-7.5.tar.gz
cd q-e-qe-7.5

FC=ifx F90=ifx F77=ifx MPIF90=mpiifx CC=icx CFLAGS="-O3" FFLAGS="-O3" \
./install/configure --with-scalapack=intel

make -j 14 pw
make -j 14 pp ph ld1 upf

echo 'export PATH="$HOME/q-e-qe-7.5/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**本次实际配置成功的关键信息：**

- `configure: success`
- 检测到 Intel MKL BLAS：`-lmkl_intel_lp64 -lmkl_sequential -lmkl_core`
- 检测到 ScaLAPACK：`-lmkl_scalapack_lp64 -lmkl_blacs_intelmpi_lp64`
- 并行环境识别成功，可正常生成 MPI 版 `pw.x`

> **注意 1**：编译器变量必须写在命令前面，例如 `FC=ifx ... ./install/configure`。写成 `./configure FC=...` 会导致配置脚本忽略这些变量。
>
> **注意 2**：必须从 QE 源码根目录运行 `./install/configure`。若在 `install/` 子目录中执行，会触发 `cannot find input file: install/make_lapack.inc.in` 类错误。
>
> **注意 3**：本次成功验证使用的是保守可靠的 `-O3`，而不是未经实际验证的 `-xCORE-AVX512`。

#### Panther Lake 专属运行脚本 `run_qe.sh`

```bash
#!/bin/bash
INPUT_FILE=$1
OUTPUT_FILE="${INPUT_FILE%.*}.out"

export OMP_NUM_THREADS=1

echo "Starting QE calculation on Panther Lake Architecture..."
echo "Input:  $INPUT_FILE"
echo "Output: $OUTPUT_FILE"

# 使用 12 进程（P+E 混合调度）
mpirun -np 12 --bind-to core pw.x -in "$INPUT_FILE" > "$OUTPUT_FILE"

echo "Calculation finished. Results saved in $OUTPUT_FILE"
```

赋予执行权限：

```bash
chmod +x run_qe.sh
```

使用方法：

```bash
./run_qe.sh pw.silicon.scf.in
```

---

## 6. 安装过程中遇到的 Bug 及解决方案

### Bug #1：`wget` 命令拼写错误 → 文件下载失败 → 安装报错

**平台**：平板设备 (TABLET-FGPVIEPD)

**现象**：

```
jason@TABLET-FGPVIEPD:/mnt/c/Users/jason$ wdgt https://github.com/pranabdas/...
Command 'wdgt' not found, did you mean:
  command 'dgt' from deb regina-normal (7.0-2build1)
```

随后执行 `sudo apt install ./quantum-espresso_7.5-1_amd64.deb` 报错：

```
E: Unsupported file ./quantum-espresso_7.5-1_amd64.deb given on commandline
```

**根本原因**：将 `wget` 误输为 `wdgt`，.deb 文件根本未下载成功。APT 在当前路径找不到该文件时，将其误认为软件包名称去远程搜索，搜不到后报 "Unsupported file"。

**解决方案**：

```bash
# 1. 使用正确的命令重新下载
wget https://github.com/pranabdas/espresso/releases/download/qe-7.5-1/quantum-espresso_7.5-1_amd64.deb

# 2. 确认文件存在
ls -la quantum-espresso_7.5-1_amd64.deb

# 3. 安装
sudo apt install ./quantum-espresso_7.5-1_amd64.deb
```

---

### Bug #2：在 `/mnt/c/` 路径下操作导致性能低下

**平台**：平板设备

**现象**：用户在 `/mnt/c/Users/jason` 路径下执行下载和安装操作。

**根本原因**：WSL2 通过 9P 网络协议访问 Windows 文件系统（`/mnt/c/`），该协议引入大量 I/O 延迟。在此路径下进行文件密集操作（下载大文件、解压、编译）速度极慢。

**解决方案**：

```bash
# 切换到 Linux 原生文件系统
cd ~

# 所有操作在此目录下进行
```

> **铁律**：所有 QE 相关的下载、安装、计算操作**必须**在 Ubuntu 内部的 `~/` 路径下执行。`/mnt/c/` 或 `/mnt/d/` 仅用于最终结果的归档和备份。

---

### Bug #3：XCrySDen 启动崩溃 — Togl 控件与 Wayland 冲突

**平台**：全部三台设备（使用 WSLg 的环境）

**现象**：

```
Error in startup script: Couldn't configure togl widget
```

XCrySDen 窗口无法弹出，程序立即退出。

**根本原因**：WSLg 默认使用 Wayland 合成器，而 XCrySDen 的 Togl OpenGL 控件基于 X11 的硬件累积缓冲区（accum buffer）机制。Wayland 不支持该特性，导致 Togl 初始化失败。

**解决方案**：

```bash
mkdir -p ~/.xcrysden
cp /usr/share/xcrysden/Tcl/custom-definitions ~/.xcrysden/
sed -i 's/#set toglOpt(accum) false/set toglOpt(accum) false/g' ~/.xcrysden/custom-definitions
```

此操作取消注释 `set toglOpt(accum) false`，强制禁用累积缓冲区。

**进阶修复**（若在新硬件上仍然闪退，如 Panther Lake 的 Xe3 驱动兼容性问题）：

```bash
# 强制使用软件渲染模式
export LIBGL_ALWAYS_SOFTWARE=1
xcrysden
```

可将此行加入 `~/.bashrc` 使其永久生效（仅在硬件加速确实不兼容时使用）。

---

### Bug #4：Ubuntu 24.04 上 XCrySDen 依赖缺失

**平台**：理论验证（选择 Ubuntu 22.04 的核心原因）

**现象**：

```
install: missing destination file operand after 'libtogl2'
```

**根本原因**：Ubuntu 24.04 的现代化清理移除了 `libtogl2` 库，XCrySDen 的传统 Tcl/Tk 依赖链断裂。

**解决方案**：**不使用 Ubuntu 24.04**，坚持 Ubuntu 22.04 LTS。

---

### Bug #5：WSL2 Vmmem 进程吞噬全部 RAM

**平台**：旧笔记本（12GB 内存）

**现象**：Windows 宿主机在运行 QE 计算时变得极度迟缓，任务管理器显示 `Vmmem` 进程占用 10GB+ 内存。

**根本原因**：WSL2 默认的内存缓存策略贪婪地缓存文件系统数据，不主动归还内存给 Windows。

**解决方案**：通过 `.wslconfig` 设置硬性内存上限：

```ini
[wsl2]
memory=8GB
```

修改后执行 `wsl --shutdown` 重启。

> 新笔记本（32GB）建议额外开启 `autoMemoryReclaim=gradual`，让 WSL2 主动回收不再需要的缓存内存。

---

### Bug #6：`sudo apt install./file.deb` 缺少空格

**平台**：多台设备均可能遇到

**现象**：

```
E: Unable to locate package install./quantum-espresso_7.5-1_amd64.deb
```

**根本原因**：`install` 和 `./` 之间缺少空格，APT 将整个字符串当作包名解析。

**解决方案**：

```bash
# 正确写法（注意 install 和 ./ 之间有空格）
sudo apt install ./quantum-espresso_7.5-1_amd64.deb
```

---

### Bug #7：PWTK 无法启动交互模式 — 缺少 `tcl-tclreadline`

**平台**：新笔记本（Panther Lake）

**现象**：

```bash
pwtk
/home/用户名/software/pwtk-3.2/pwtk: 3: exec: tclsh: not found
```

进一步排查后，直接运行：

```bash
tclsh ~/software/pwtk-3.2/pwtk
```

报错：

```bash
ERROR: PWTK cannot start the interactive mode: can't find package "tclreadline"
```

**根本原因**：

PWTK 本身是 Tcl 脚本，交互模式依赖 `tclreadline` 包。若系统未完整安装 `tcl-tclreadline`，即使 `tclsh` 已存在，PWTK 仍无法进入交互模式。

**解决方案**：

```bash
sudo apt update
sudo apt install -y tcl-tclreadline
pwtk
```

**排查结论**：

- `PATH` 配置不是问题
- `tclsh` 解释器不是问题
- 故障点在于缺少 `tcl-tclreadline`

---

## 7. 验证与测试

### 7.1 基本功能验证

安装完成后，逐项验证各组件：

```bash
# 验证 QE 核心
pw.x --version

# 验证源码编译版 QE
~/q-e-qe-7.5/bin/pw.x --version

# 验证 MPI 并行版 QE 能正常启动
mpirun -np 2 ~/q-e-qe-7.5/bin/pw.x --version

# 验证 PWTK 交互模式
pwtk

# 验证 XCrySDen 图形界面
xcrysden &
```

**说明**：

- 不建议使用 `pw.x -h` 作为 QE 可用性验证命令。实际测试表明，`pw.x -h` 会进入 `Waiting for input...` 状态，而不是像常规命令行工具那样立即打印帮助并退出。
- 若此时手动按 `Ctrl+C`，会看到 oneAPI Fortran 运行时打印 `forrtl: error (69): process interrupted (SIGINT)`。这属于用户中断后的正常现象，不代表 QE 编译失败。

### 7.2 计算验证：硅晶体 SCF 测试

创建测试输入文件 `pw.si.scf.in`：

```
&CONTROL
  calculation = 'scf'
  prefix = 'silicon'
  outdir = './tmp'
  pseudo_dir = '~/pseudo'
/
&SYSTEM
  ibrav = 2
  celldm(1) = 10.2
  nat = 2
  ntyp = 1
  ecutwfc = 30.0
/
&ELECTRONS
  mixing_beta = 0.7
  conv_thr = 1.0d-8
/
ATOMIC_SPECIES
  Si 28.086 Si.pbe-n-kjpaw_psl.1.0.0.UPF
ATOMIC_POSITIONS {alat}
  Si 0.00 0.00 0.00
  Si 0.25 0.25 0.25
K_POINTS {automatic}
  4 4 4 1 1 1
```

运行计算（根据设备调整 `-np` 参数）：

```bash
# 旧笔记本/平板
mpirun -np 4 pw.x -in pw.si.scf.in > pw.si.scf.out

# 新笔记本
mpirun -np 12 --bind-to core pw.x -in pw.si.scf.in > pw.si.scf.out
```

检查输出文件末尾是否包含 `JOB DONE` 字样：

```bash
tail -5 pw.si.scf.out
```

对于 Panther Lake 机器，建议先使用 `-np 2` 或 `-np 4` 完成首次功能验证，确认输入文件、赝势路径和输出目录均正确后，再提升到 `-np 12` 进行正式生产计算。

---

## 8. 结论

### 8.1 核心成果

本报告基于三台不同配置的 Windows 设备的实际安装实践，成功建立了一套 **可复现、跨设备、参数化** 的 Quantum ESPRESSO 部署方法论：

1. **虚拟化底座**：WSL2 + WSLg 是 Windows 平台上部署 QE 的唯一合理选择
2. **操作系统**：Ubuntu 22.04 LTS 是当前工具链依赖兼容性最完整的版本
3. **核心部署**：预编译 .deb 包是初学者/中小规模计算的最优方案；高性能硬件推荐 Intel OneAPI 源码编译
4. **图形集成**：XCrySDen 在 WSL2 内运行（需 Togl 补丁），VESTA 在 Windows 端运行
5. **适用边界**：本文结论已在 Intel 集成显卡平台和 GTX 1050 平台上验证，但**未**在 RTX 系列及更高计算能力 Nvidia GPU 平台上验证 QE GPU 加速路径
6. **开发体验**：已验证可在 Windows 侧借助 VS Code 对 WSL 内部项目进行较为顺滑的编辑、调试与日常开发，这对不熟悉 Emacs/Vim 的用户构成明显优势

### 8.2 关键参数速查表

| 参数 | 8GB 内存设备 | 12GB 内存设备 | 32GB 内存设备 |
|------|------------|-------------|-------------|
| WSL memory | 5GB | 8GB | 24GB |
| WSL processors | 4 | 4 | 14 |
| WSL swap | 4GB | 0 | 0 |
| MPI `-np` | 4 | 4 | 6 (P核) / 12 (混合) |
| 网络模式 | default | default | mirrored |
| 自动内存回收 | 不设置 | 不设置 | gradual |
| QE 部署方式 | 预编译 .deb | 预编译 .deb | Intel OneAPI 源码编译 |
| 编译器组合 | GCC/GFortran | GCC/GFortran | ifx + icx + mpiifx |
| 已验证配置命令 | N/A | N/A | `FC=ifx F90=ifx F77=ifx MPIF90=mpiifx CC=icx CFLAGS="-O3" FFLAGS="-O3" ./install/configure --with-scalapack=intel` |

### 8.3 核心教训

1. **永远不要在 `/mnt/c/` 下运行 QE 计算**：9P 协议的跨文件系统 I/O 会导致速度断崖式下跌。
2. **安装命令必须仔细核对**：`wget` vs `wdgt`、`install ./` vs `install./`、变量写在命令前还是后，都会直接决定安装是否成功。
3. **Panther Lake 上应优先使用 `ifx + mpiifx`，而不是照搬旧资料中的 `ifort + mpiifort`**。
4. **QE 的配置命令必须从源码根目录运行 `./install/configure`**，错误的工作目录会导致看似离谱的模板文件缺失错误。
5. **XCrySDen 的 Togl 修复是必选项**，否则在 WSLg 下极易崩溃。
6. **PWTK 除了需要 `tclsh`，还依赖 `tcl-tclreadline`**；缺少该包时无法进入交互模式。
7. **`.wslconfig` 是防止系统崩溃的生命线**，尤其是低内存设备必须限制 WSL2 资源占用。
