# 检测协议

## 三层枚举

### Phase 1：枚举候选

从 `tools.json` 读取所有工具，展开环境变量得到实际路径。

```bash
# 展开环境变量
echo %APPDATA%        # → C:\Users\<username>\AppData\Roaming
echo %LOCALAPPDATA%   # → C:\Users\<username>\AppData\Local
echo %USERPROFILE%    # → C:\Users\<username>
echo %TEMP%           # → C:\Users\<username>\AppData\Local\Temp
echo %ProgramData%    # → C:\ProgramData
```

### Phase 2：确认大小

对每个候选目录计算大小。只算存在的目录。

```powershell
# PowerShell 计算目录大小（字节）
(Get-ChildItem -Path "<path>" -Recurse -File -ErrorAction SilentlyContinue |
  Measure-Object -Property Length -Sum).Sum
```

- 目录不存在 → 跳过
- 大小 < 500MB → 跳过
- 大小 ≥ 500MB → 纳入候选

### Phase 3：进程检测

```bash
tasklist /FI "IMAGENAME eq <process_name>" 2>NUL | findstr /I "<process_name>"
```

- 找到进程 → 标记为「运行中」
- level: must → 后续 Pre-flight 阻塞
- level: should → 后续 Pre-flight 警告

## 输出格式

按工具分组输出：

```
检测结果
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

微信
  📁 C:\Users\xxx\AppData\Roaming\Tencent\WeChat — 8.2 GB
  📁 C:\Users\xxx\Documents\WeChat Files — 3.1 GB
  🔄 WeChat.exe 正在运行

Chrome
  📁 C:\Users\xxx\AppData\Local\Google\Chrome\User Data — 1.8 GB
  🔄 chrome.exe 正在运行

Windows.old
  📁 C:\Windows.old — 12.4 GB

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
共检测到 4 项，预估可释放 25.5 GB
```

## 幂等性检测

在正式检测之前，先检查是否已有迁移：

```bash
# 检查目标盘 LeaveC 目录是否存在
if exist "<TARGET>\LeaveC\" (echo 已有迁移记录)

# 检查 C 盘原目录是否已经是 junction
dir /AL "<path>" 2>NUL | findstr "JUNCTION"
```

- 已是 junction → 标记「已迁移」，后续跳过
- .backup 残留 → 提示用户处理
- .rollback 存在 → 询问是否保留
