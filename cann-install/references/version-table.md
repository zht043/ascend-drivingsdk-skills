# CANN 版本信息

Agent 应从昇腾官方渠道获取最新版本信息。以下为常见版本供参考。

## 下载地址

- 社区版：`https://www.hiascend.com/developer/download/community/result?module=cann`
- 商业版：`https://www.hiascend.com/developer/download/commercial/result?module=cann`

## 主要版本

| CANN 版本 | 发布状态 | 支持架构 |
|----------|---------|---------|
| 8.5.0 | 正式发布 | aarch64, x86_64 |
| 8.3.RC1 | 正式发布 | aarch64, x86_64 |
| 8.0.0 | 正式发布 | aarch64, x86_64 |
| 7.0.0 | 正式发布 | aarch64, x86_64 |

## 安装包组成

每个 CANN 版本通常包含两个 run 包：

| 包名模式 | 说明 |
|---------|------|
| `Ascend-cann-toolkit_<版本>_linux-<架构>.run` | 核心工具链 |
| `Ascend-cann-<芯片>-ops_<版本>_linux-<架构>.run` | 算子库（因芯片而异） |

## conda channel

```
https://mirrors.huaweicloud.com/ascend/ascend-toolkit/
```

conda 包名：`cann-toolkit`、`cann-ops`
