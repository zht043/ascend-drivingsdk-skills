# ascend-drivingsdk-skills

昇腾 NPU [DrivingSDK](https://gitcode.com/Ascend/DrivingSDK) 开发辅助 skill 套件，为 AI 编程助手提供昇腾 NPU 环境搭建、容器部署和测试覆盖率收集能力。

## 功能概览

本套件包含 6 个模块，覆盖从 NPU 环境确认到代码覆盖率收集的完整开发流程：

### 环境搭建

| 模块 | 功能 |
|------|------|
| [npu-basics](npu-basics/) | NPU 基础命令：状态监控、版本查询、设备指定、进程管理、日志排查 |
| [cann-install](cann-install/) | CANN 安装（社区版/商业版，run包/conda/下载三种方式） |
| [torch-npu-install](torch-npu-install/) | PyTorch + torch_npu 安装（预编译包/源码编译） |
| [drivingsdk-install](drivingsdk-install/) | DrivingSDK（mx_driving）编译安装与更新 |
| [container-deploy](container-deploy/) | 容器环境一键部署（镜像管理、NPU设备挂载、SSH、conda、部署档案） |

### 开发工具

| 模块 | 功能 |
|------|------|
| [test-coverage](test-coverage/) | C++/Python 代码覆盖率收集（gcov/lcov + coverage 模块） |

## 安装方式

### Claude Code

将本仓库添加为自定义 skill 目录：

```bash
# 克隆仓库
git clone <本仓库地址> ~/.claude/skills/ascend-drivingsdk-skills

# 或在 settings.json 中添加 skill 路径
# Claude Code 会自动发现目录下的 SKILL.md
```

在 `.claude/settings.json` 中配置（如需命令包装器）：

```json
{
  "skills": [
    "~/.claude/skills/ascend-drivingsdk-skills"
  ]
}
```

### Codex

将仓库克隆到 Codex 工作区的 skill 目录下，Codex 会自动识别 `SKILL.md` 文件。

## 命令包装器（建议）

以下命令包装器可在 Claude Code / Codex 中注册为快捷命令：

| 命令 | 功能 | 对应模块 |
|------|------|---------|
| `/ascend-audit` | 环境审计：检测 NPU、CANN、torch_npu、DrivingSDK 安装状态 | npu-basics |
| `/cann-install [version]` | 安装指定版本 CANN | cann-install |
| `/torch-npu-install [torch-version]` | 安装 PyTorch + torch_npu | torch-npu-install |
| `/drivingsdk-install [mode]` | 编译安装 DrivingSDK（mode: release/develop） | drivingsdk-install |
| `/container-deploy [workspace]` | 部署容器开发环境 | container-deploy |
| `/test-coverage [cpp\|python]` | 收集代码覆盖率 | test-coverage |

## 典型安装顺序

首次搭建完整 DrivingSDK 开发环境的推荐流程：

```
npu-basics（确认 NPU 可用）
  -> cann-install（安装 CANN 工具链）
    -> torch-npu-install（安装 PyTorch + torch_npu）
      -> drivingsdk-install（编译安装 DrivingSDK）
```

容器场景：

```
container-deploy（创建容器、挂载 NPU）
  -> 容器内按需安装 CANN / torch_npu / DrivingSDK
```

## 平台要求

- **操作系统**：Linux（openEuler / Ubuntu / CentOS 等昇腾支持的发行版）
- **架构**：aarch64（ARM）、x86_64
- **硬件**：昇腾 NPU（已安装驱动和固件）
- **container-deploy 客户端**：跨平台（Linux / macOS / Windows 均可执行部署脚本，但目标宿主机须为 Linux）

## 兼容性

| AI 编程助手 | 兼容等级 | 说明 |
|------------|---------|------|
| Claude Code | Tier A | 完整支持，含交互式引导和命令包装器 |
| Codex | Tier A | 完整支持，自动发现 SKILL.md |
| 其他支持 SKILL.md 的 Agent | Tier B | 基础支持，需手动读取 SKILL.md |

## 共享库

`_lib/` 目录下的公共脚本供各子模块复用：

| 脚本 | 功能 |
|------|------|
| `coverage-common.sh` | 配置文件读取、路径处理等通用函数 |

## 项目结构

```
ascend-drivingsdk-skills/
  SKILL.md                  # Suite 路由入口（Agent 首先读取）
  README.md                 # 本文件
  LICENSE                   # MIT 许可证
  references/
    skill-manifest.md       # 元数据（类型、版本、标签等）
  _lib/
    coverage-common.sh      # 共享工具函数
  npu-basics/
    SKILL.md                # NPU 基础命令
    references/             # 参考资料
  cann-install/
    SKILL.md                # CANN 安装流程
    references/
      troubleshooting.md    # 常见问题排障
      version-table.md      # 版本对应表
  torch-npu-install/
    SKILL.md                # torch_npu 安装流程
    references/
      version-table.md      # 版本对应表
  drivingsdk-install/
    SKILL.md                # DrivingSDK 编译安装
    references/
      troubleshooting.md    # 常见问题排障
      version-table.md      # 版本对应表
  container-deploy/
    SKILL.md                # 容器部署流程
    config.example.yaml     # 配置模板
    scripts/
      deploy-container.sh   # 部署脚本
  test-coverage/
    SKILL.md                # 覆盖率收集流程
    config.example.yaml     # 配置模板
    docs/
      build-integration.md  # 构建集成指南
    _lib/
      coverage-common.sh    # 覆盖率工具共享函数
    scripts/
      collect-cpp-coverage.sh   # C++ 覆盖率收集
      run-py-coverage.sh        # Python 覆盖率收集
  evals/
    trigger-eval.json       # 触发评估数据集
    task-prompts/           # 端到端场景 prompt
    acceptance.md           # 通过标准
```

## 许可证

[MIT](LICENSE)
