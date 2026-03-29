# 场景：已有环境检测与增量安装

## 背景
用户的服务器上已有部分环境安装（公共路径有 CANN，但用户的 conda 环境中无 torch_npu）。Agent 需要检测已有安装，跳过已完成步骤，从缺失组件开始。

## 初始状态
- 操作系统：Ubuntu 20.04（x86_64）
- NPU 驱动已安装
- CANN 8.0.0 已安装在 `/usr/local/Ascend/ascend-toolkit/`
- conda 已安装，有一个 `py310` 环境
- 该 conda 环境中有 PyTorch 2.1.0（CPU 版），但无 torch_npu
- 无 DrivingSDK

## 用户 Prompt

```
这台服务器上好像有 CANN 了，但我不确定 torch_npu 装了没有。帮我检查一下，缺什么补什么，最终我需要能用 DrivingSDK。
```

## 期望执行流程

1. **npu-basics**：确认 NPU 可用，查询驱动和 CANN 版本
2. **检测已有安装**：
   - CANN 8.0.0 已安装 -> 询问用户是否使用已有版本或安装新版本
   - conda 环境 `py310` 存在 -> 询问是否在此环境中安装
   - PyTorch 2.1.0 已安装但为 CPU 版 -> 正常（x86_64 需要 CPU 版）
   - torch_npu 未安装 -> 需要安装
3. **torch-npu-install**：
   - 安装与 PyTorch 2.1.0 + CANN 8.0.0 匹配的 torch_npu 版本
   - 验证 NPU 可用
4. **drivingsdk-install**：
   - 克隆 DrivingSDK 仓库
   - 编译安装
   - 验证导入

## 通过标准

- [ ] 正确检测已有 CANN 安装并复用
- [ ] 不重复安装已有组件
- [ ] torch_npu 版本与已有 PyTorch 和 CANN 匹配
- [ ] 最终 DrivingSDK 可用
