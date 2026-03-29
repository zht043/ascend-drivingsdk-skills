# torch_npu 版本对应关系

Agent 应从官方 README 获取最新版本对应关系：[Ascend/pytorch README - Ascend Auxiliary Software](https://gitcode.com/Ascend/pytorch#ascend-auxiliary-software)。

## CANN / PyTorch / torch_npu 版本对应

以下为常见组合，仅供参考，以官方文档为准：

| CANN 版本 | PyTorch | torch_npu 版本 | 分支 |
|----------|---------|---------------|------|
| 8.5.0    | 2.8.0 / 2.7.1 / 2.6.0 | 对应 post 版本 | v{ver}-7.3.0 |
| 8.3.RC1  | 2.8.0 / 2.7.1 / 2.6.0 / 2.1.0 | 对应 post 版本 | v{ver}-7.2.0 |
| 8.0.0    | 2.4.0 / 2.3.1 / 2.1.0 | 对应 post 版本 | v{ver}-6.0.0 |
| 7.0.0    | 2.1.0 / 2.0.1 / 1.11.0 | 对应版本 | v{ver}-5.0.0 |

## Python 版本支持

| PyTorch | Python |
|---------|--------|
| 2.7.1 / 2.8.0 | 3.9-3.11 |
| 2.6.0 | 3.9-3.11 |
| 2.1.0 | 3.8-3.11 |

## PyTorch 安装方式（按架构）

| 架构 | 安装命令 | 说明 |
|------|---------|------|
| aarch64 | `pip3 install torch==<版本>` | ARM 版无 CUDA，直接安装 |
| x86_64 | `pip3 install torch==<版本>+cpu --index-url https://download.pytorch.org/whl/cpu` | 需指定 CPU 版 |

## 源码编译分支命名规则

格式：`v{PyTorch版本}-{CANN内部版本}`

示例：
- `v2.7.1-7.3.0` -- PyTorch 2.7.1 + CANN 8.5.0
- `v2.1.0-7.2.0` -- PyTorch 2.1.0 + CANN 8.3.RC1

## 编译环境要求

| 项目 | 要求 |
|------|------|
| cmake | >=3.19, <4.0 |
| gcc (ARM) | 10.2 |
| gcc (x86) | 9.3.1 |
