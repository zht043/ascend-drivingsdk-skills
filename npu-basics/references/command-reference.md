# NPU 基础命令参考

## npu-smi 常用子命令速查

| 命令 | 功能 |
|------|------|
| `npu-smi info` | 查看所有 NPU 概览 |
| `npu-smi info -t health -i <ID>` | 设备健康状态 |
| `npu-smi info -t board -i <ID>` | 板卡详细信息 |
| `npu-smi info watch` | 查看 NPU 进程占用 |
| `npu-smi set -t reset -i <ID> -c <芯片ID>` | 重置设备（危险） |

## 常见设备文件

| 路径 | 说明 |
|------|------|
| `/dev/davinci0` ~ `/dev/davinci15` | NPU 计算设备 |
| `/dev/davinci_manager` | 设备管理器 |
| `/dev/devmm_svm` | 内存管理 |
| `/dev/hisi_hdc` | HDC 通信 |

## 版本信息文件路径

| 组件 | 路径 |
|------|------|
| 驱动 | `/usr/local/Ascend/driver/version.info` |
| 固件 | `/usr/local/Ascend/firmware/version.info` |
| CANN（默认） | `/usr/local/Ascend/ascend-toolkit/latest/ascend_toolkit_install.info` |
| CANN（新版） | `/usr/local/Ascend/cann-<版本>/ascend_toolkit_install.info` |

## 环境变量

| 变量 | 说明 |
|------|------|
| `ASCEND_RT_VISIBLE_DEVICES` | 可见 NPU 设备列表（逗号分隔） |

## 日志路径

| 路径 | 说明 |
|------|------|
| `/var/log/npu/slog/` | NPU 设备日志 |
| `/usr/local/Ascend/driver/tools/msnpureport -a` | 一键日志收集 |
