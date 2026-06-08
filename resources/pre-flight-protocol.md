# Pre-flight Check 协议

执行前的只读检查，不写任何数据。

## 检查项

### 1. 目标盘选择

```powershell
# 列出所有固定磁盘分区，排除可移动磁盘
Get-Volume | Where-Object {
  $_.DriveLetter -and
  $_.DriveType -eq 'Fixed' -and
  $_.DriveLetter -ne 'C'
} | Sort-Object SizeRemaining -Descending
```

- 推荐剩余空间最大的固定磁盘
- 用户可覆盖选择

### 2. 目标盘验证

| 检查项 | 命令 | 结果 |
|--------|------|------|
| 目标盘存在 | `dir <TARGET>:\` | 不存在 → 阻塞 |
| 是否可移动磁盘 | `Get-Volume` 的 `DriveType` | 可移动 → 警告「拔掉后所有迁移的 app 都会报错」 |
| 剩余空间 | `Get-Volume` 的 `SizeRemaining` | 不够 → 阻塞 |

### 3. 空间检查

```
安全条件：
  - 目标盘剩余空间 > 迁移总量
  - C 盘剩余空间 > 迁移总量 * 0.5（回滚余量）
  - Type C 临时空间：C 盘需额外容纳 .backup（验证后释放）
```

空间不够时：
- 先看 Type A 能清多少
- Type A 清完后仍不够 → 告知用户，建议手动清理或跳过大项

### 4. 进程检查

从 `tools.json` 读取 `process` 字段，逐个检测：

```bash
tasklist /FI "IMAGENAME eq <process_name>" 2>NUL | findstr /I "<process_name>"
```

- `level: must` → 阻塞，展示关闭指引（`close_hint` 字段）
- `level: should` → 警告但不阻塞，告知可能影响迁移

### 5. 风险评级

展示给用户的风险标记：

- ✅ 已验证 — 测过，没问题
- ⚠️ 试一试 — 没测过，出了问题能回滚
- ❌ 不能动 — 已知会崩

## 清单格式

```
迁移计划预览
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

可清理（Type A）：
  ✅ npm 缓存          1.2 GB   删了下次装包要重新下载
  ⚠️ Windows.old       12 GB    删了无法回退系统版本

官方迁移（Type B）：
  ✅ Docker Desktop     8 GB     设置页改路径
  ✅ Ollama 模型目录    15 GB    环境变量改路径

Junction 迁移（Type C）：
  ✅ 微信文件存储       5 GB     测过，没问题
  ⚠️ Chrome 用户数据   2 GB     没测过，迁移后可能打不开 Chrome

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
预计释放空间：43.2 GB
```
