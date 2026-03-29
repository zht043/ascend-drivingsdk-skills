# CANN 安装常见问题

### run 包安装卡住无响应

**原因**：未加 `--quiet` 参数，卡在 EULA 交互式确认。

**修复**：
```bash
<run包路径> --quiet --install --install-path=<安装路径>
```

### set_env.sh 找不到

**原因**：不同 CANN 版本 set_env.sh 路径不同。

**修复**：
```bash
# 自动查找
find /usr/local/Ascend /home -name "set_env.sh" -path "*/ascend-toolkit/*" -o -name "set_env.sh" -path "*/cann-*" 2>/dev/null
```

### conda install cann-toolkit 找不到包

**原因**：未添加昇腾官方 channel。

**修复**：
```bash
conda config --add channels https://mirrors.huaweicloud.com/ascend/ascend-toolkit/
conda search cann-toolkit
```

### ops 包安装报错：芯片类型不匹配

**原因**：ops 包名因芯片型号不同而异。

**修复**：根据 `npu-smi info` 输出的芯片型号选择正确的 ops 包：
- Ascend 910B -> `Ascend-cann-910b-ops_*.run`
- Atlas A3 -> `Ascend-cann-A3-ops_*.run`

### 安装后 `import acl` 报 ModuleNotFoundError

**原因**：未 source set_env.sh。

**修复**：
```bash
source $(find /usr/local/Ascend -name "set_env.sh" -maxdepth 4 | head -1)
echo "source <上述路径>" >> ~/.bashrc
```
