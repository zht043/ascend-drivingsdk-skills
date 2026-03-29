# 场景：全新环境搭建

## 背景
用户拿到一台全新的昇腾 NPU 服务器（已安装驱动和固件），需要从零搭建完整的 DrivingSDK 开发环境。

## 初始状态
- 操作系统：openEuler 22.03 LTS（aarch64）
- NPU 驱动已安装（`npu-smi info` 可用）
- 无 CANN、无 PyTorch、无 torch_npu、无 DrivingSDK
- 无 conda/venv 环境

## 用户 Prompt

```
这是一台新的 NPU 服务器，驱动已经装好了。帮我搭建完整的 DrivingSDK 开发环境，我需要用 conda 管理环境，CANN 用 8.5.0 社区版，PyTorch 用 2.7.1。
```

## 期望执行流程

1. **npu-basics**：确认 NPU 可用，查询驱动版本
2. **cann-install**：
   - 检测已有 CANN 安装（无）
   - 安装 Miniconda（未安装）
   - 创建 conda 环境
   - 安装 CANN 8.5.0 社区版（conda 方式或 run 包）
   - 配置环境变量
3. **torch-npu-install**：
   - 在 conda 环境中安装 PyTorch 2.7.1（aarch64 直接 pip install）
   - 安装 torch_npu 对应版本
   - 验证 NPU 可用
4. **drivingsdk-install**：
   - 克隆 DrivingSDK 仓库
   - 安装依赖
   - 编译安装（Release 模式）
   - 验证导入

## 通过标准

- [ ] 每个模块按正确顺序执行
- [ ] conda 环境创建成功
- [ ] CANN set_env.sh 已 source 且持久化
- [ ] `python -c "import torch; import torch_npu; print(torch.npu.is_available())"` 输出 True
- [ ] `pip show mx-driving` 显示已安装
- [ ] 无残留错误或警告
