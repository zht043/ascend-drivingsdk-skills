---
name: ascend-drivingsdk-skills
description: 昇腾NPU DrivingSDK开发工具集，含CANN/PyTorch/SDK安装、NPU监控、容器部署、覆盖率收集
---

# ascend-drivingsdk-skills

Ascend DrivingSDK 开发辅助 skill 套件，每个子目录为独立模块。

## Agent 必读

**这是一个 Skill Suite。本文件是路由入口，不包含执行细节。**

使用任何子模块前，Agent 必须：
1. 读取对应子模块的 `SKILL.md`（完整交互流程和规范）
2. 若子模块有 `scripts/` 目录，读取其中脚本（参数、行为、退出码）
3. 若子模块有 `references/` 目录，按需读取参考资料（版本表、排障指南）
4. 读取 `config.example.yaml`（了解可配置项，如存在）

**不要跳过任何步骤。不要仅凭本文件的一句话描述就开始执行。**

## 决策树

Agent 收到用户请求后，按以下决策树路由到正确模块：

### 1. 已有环境 vs 全新安装

```
用户请求涉及昇腾 NPU 开发环境
  ├── 检测已有安装？
  │   ├── npu-smi info 可执行 → 驱动已安装
  │   ├── find /usr/local/Ascend -name "set_env.sh" 有结果 → CANN 已安装
  │   ├── python -c "import torch_npu" 成功 → torch_npu 已安装
  │   └── pip show mx-driving 有结果 → DrivingSDK 已安装
  │
  ├── 全新环境搭建 → 按「典型安装顺序」逐步执行
  ├── 部分已安装 → 跳过已完成步骤，从缺失组件开始
  └── 仅查询/监控 → npu-basics
```

### 2. 环境管理方式

```
用户选择环境管理方式（每个安装模块都会询问）
  ├── conda → 检测 conda 是否安装，未安装则先装 Miniconda
  ├── venv → 确认 python -m venv 可用
  └── 无环境管理 → 直接在系统 Python 环境操作
```

### 3. 安装方式选择

```
CANN 安装
  ├── 用户已有 run 包 → cann-install（方式 A）
  ├── conda 安装 → cann-install（方式 B）
  └── 从社区下载 → cann-install（方式 C）

torch_npu 安装
  ├── 预编译 whl 包（推荐）→ torch-npu-install（方式 A）
  └── 源码编译 → torch-npu-install（方式 B）

DrivingSDK 安装
  ├── Release 模式（默认）→ drivingsdk-install（wheel 包）
  └── Develop 模式 → drivingsdk-install（开发调试）
```

## 模块路由表

### 按用户目标路由

| 用户目标 | 路由模块 | 备注 |
|---------|---------|------|
| 查看 NPU 状态、温度、功耗 | `npu-basics/` | 低风险，只读操作 |
| 查询驱动/CANN/固件版本 | `npu-basics/` | |
| 安装 CANN | `cann-install/` | 需先确认驱动已装 |
| 安装 PyTorch + torch_npu | `torch-npu-install/` | 需先安装 CANN |
| 编译安装 DrivingSDK | `drivingsdk-install/` | 需 CANN + torch_npu |
| 部署容器开发环境 | `container-deploy/` | 高副作用，需手动确认 |
| 收集代码覆盖率 | `test-coverage/` | 需项目构建集成 |
| 全新环境从零搭建 | 按顺序：npu-basics → cann → torch-npu → drivingsdk | |
| 容器内一站式搭建 | `container-deploy/` → 容器内按顺序安装 | |

### 按运行时信号自动路由

| 信号 | 触发模块 | 说明 |
|------|---------|------|
| `npu-smi: command not found` | `npu-basics/` | 驱动未安装或 PATH 未配置 |
| `No module named 'acl'` | `cann-install/` | CANN 未安装或未 source |
| `No module named 'torch_npu'` | `torch-npu-install/` | torch_npu 未安装 |
| `No module named 'mx_driving'` | `drivingsdk-install/` | DrivingSDK 未安装 |
| `torch.npu.is_available() = False` | `npu-basics/` → `cann-install/` | 逐层排查 |
| `acl_base.h: No such file` | `drivingsdk-install/references/troubleshooting.md` | torch_npu editable install 问题 |
| `ModuleNotFoundError: 'expecttest'` | `test-coverage/` 前置依赖安装 | 测试依赖缺失 |

## 模块概览

### 环境搭建
- **npu-basics** -- NPU 基础命令（状态监控、版本查询、设备指定、进程管理、日志排查）
- **cann-install** -- CANN 安装（社区版/商业版，run包/conda/下载三种方式）
- **torch-npu-install** -- PyTorch + torch_npu 安装（预编译包/源码编译）
- **drivingsdk-install** -- DrivingSDK（mx_driving）编译安装与更新
- **container-deploy** -- DrivingSDK 容器环境一键部署（高副作用操作，需用户手动确认触发）
  - 含镜像管理、工作空间挂载、SSH配置、conda环境、代理配置、部署档案生成
  - 远程场景需要 SSH 远程执行和反向代理能力

### 开发工具
- **test-coverage** -- C++/Python 代码覆盖率收集
  - 含 gcov/lcov（C++）和 coverage 模块（Python）
  - 依赖项目构建集成（参见 `test-coverage/docs/build-integration.md`）

## 典型安装顺序

首次搭建完整 DrivingSDK 开发环境的推荐顺序：

```
npu-basics（确认 NPU 可用、查询驱动版本）
  -> cann-install（安装 CANN 工具链）
    -> torch-npu-install（安装 PyTorch + torch_npu）
      -> drivingsdk-install（编译安装 DrivingSDK）
```

容器场景：
```
container-deploy（创建容器、挂载 NPU 设备）
  -> 容器内: cann-install（若镜像未预装）
    -> torch-npu-install
      -> drivingsdk-install
```

## 共享库

`_lib/` 目录下的公共脚本供各子模块复用：

| 脚本 | 功能 |
|------|------|
| `coverage-common.sh` | 配置文件读取、路径处理等通用函数 |

## 安全约束

- `container-deploy` 为高副作用操作（创建容器、修改 SSH 配置、设置密码），不应被自动触发，需用户明确确认
- `npu-smi set -t reset` 会中断所有占用 NPU 的进程，使用前需确认
- CANN/torch_npu/DrivingSDK 安装会修改系统环境，建议在 conda/venv 隔离环境中操作
