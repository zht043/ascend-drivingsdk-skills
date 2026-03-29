# 场景：容器部署

## 背景
用户需要在远程 NPU 服务器上部署 DrivingSDK 容器开发环境，包括镜像加载、工作空间挂载、SSH 配置和 conda 环境选择。

## 初始状态
- 宿主机：openEuler 22.03 LTS（aarch64）
- Docker 已安装
- NPU 驱动已安装
- 用户有一个本地镜像 tar 文件：`/data/images/drivingsdk-8.5.0.tar`
- 用户有工作空间：`/home/user/workspace`
- 用户有数据集：`/data/datasets`

## 用户 Prompt

```
帮我在这台服务器上部署 DrivingSDK 容器。我有一个镜像 tar 文件在 /data/images/drivingsdk-8.5.0.tar，工作空间在 /home/user/workspace，数据集在 /data/datasets。我需要 SSH 访问容器，端口用 2222。
```

## 期望执行流程

1. **container-deploy**（第一阶段：配置收集）：
   - 自动检测架构和 OS
   - 确认镜像来源：本地 tar 文件
   - 确认工作空间和数据集挂载路径
   - 确认容器名
   - 确认 SSH 端口和密码
   - 询问是否需要代理

2. **container-deploy**（第二阶段：执行）：
   - 调用 `deploy-container.sh` 创建容器
   - 列出容器内 conda 环境
   - 用户选择环境并决定是否重命名
   - 询问是否安装项目依赖
   - 生成并打印完整部署档案

## 通过标准

- [ ] 容器创建成功，NPU 设备正确挂载
- [ ] 工作空间和数据集正确挂载
- [ ] SSH 可通过指定端口连接容器
- [ ] conda 环境已选择并激活
- [ ] 部署档案完整生成并打印到对话
- [ ] 所有配置在创建前向用户确认
