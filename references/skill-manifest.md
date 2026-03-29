# Skill Manifest

扩展元数据，从 SKILL.md frontmatter 分离以保持 SKILL.md 的可移植性。

```yaml
type: capability
version: "2.0"
tags: [ascend, npu, drivingsdk, cann, pytorch, torch-npu, ai-infra]
domain: ai-infra
risk_level: medium
platform: linux
```

## 模块风险等级

| 模块 | 风险等级 | 说明 |
|------|---------|------|
| npu-basics | low | 只读查询操作 |
| cann-install | medium | 安装系统级软件 |
| torch-npu-install | medium | 安装 Python 包，可能修改环境 |
| drivingsdk-install | medium | 编译安装，耗时较长 |
| container-deploy | high | 创建容器、修改 SSH 配置、设置密码 |
| test-coverage | low | 收集覆盖率数据，不修改源码 |
