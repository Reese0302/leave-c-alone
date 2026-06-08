# 迁移执行协议

## 执行顺序

```
Type A（清理）→ Type B（官方迁移）→ Type C（Junction）
```

A 先清空间，给后续操作腾地方。

## Type A：清理

逐项删除，记录释放空间。

```powershell
# 删除目录
Remove-Item -Path "<path>" -Recurse -Force -ErrorAction SilentlyContinue

# 清空回收站
Clear-RecycleBin -Force -ErrorAction SilentlyContinue
```

- 默认不勾选，用户必须主动选择
- 高风险项标 ⚠️ 并说明后果
- 不可逆，无法回滚

## Type B：官方迁移

按 method 分类：

### app_setting（用户手动）

展示操作步骤，用户执行，用户确认完成。

### launch_param（用户手动）

展示快捷方式修改指引：
1. 右键快捷方式 → 属性
2. 「目标」字段末尾加参数
3. 用户确认

### shell_folder / env_var / config_file（AI 自动）

```
1. 快照原始配置到 <TARGET>\LeaveC\.rollback\
   - 注册表：reg export
   - 环境变量：记录当前值
   - 配置文件：复制备份

2. 创建目标目录
   mkdir "<TARGET>\LeaveC\<relative_path>"

3. 复制数据
   robocopy "<source>" "<target>" /E /DCOPY:T /R:3 /W:5 /NP /LOG:<logfile>

4. L2 验证：检查目标目录文件数量和大小
   # 文件数量
   (Get-ChildItem -Path "<target>" -Recurse -File).Count
   # 总大小
   (Get-ChildItem -Path "<target>" -Recurse -File | Measure-Object -Property Length -Sum).Sum

5. 验证通过 → 修改配置
   - 注册表：reg add
   - 环境变量：[Environment]::SetEnvironmentVariable()
   - 配置文件：直接编辑

6. L1 验证：读回配置值
   - reg query
   - [Environment]::GetEnvironmentVariable()
   - 解析配置文件
```

**数据不到位，配置不动。**

## Type C：Junction

```
1. 原目录重命名为 .backup（NTFS 原子操作）
   ren "<original_path>" "<name>.backup"

2. 从 .backup 复制数据到目标盘
   robocopy "<original_path>.backup" "<target>" /E /DCOPY:T /R:3 /W:5 /NP /LOG:<logfile>

3. 验证目标完整性
   - 源文件数量 vs 目标文件数量
   - 源总大小 vs 目标总大小

4. 创建 junction
   cmd /c "mklink /J \"<original_path>\" \"<target>\""

5. 验证 junction
   cmd /c "dir /AL \"<parent_dir>\" | findstr \"<name>\""

6. junction 创建失败 → rename .backup 回原名，零损失
   ren "<original_path>.backup" "<name>"

7. 用户确认 app 能正常使用 → 删除 .backup
   Remove-Item -Path "<original_path>.backup" -Recurse -Force
```

**关键：永远不直接删除原目录。重命名 → 确认 → 延迟删除。**

## robocopy 参数规范

```
robocopy "<source>" "<target>" /E /DCOPY:T /R:3 /W:5 /NP /LOG:<logfile>
```

| 参数 | 作用 |
|------|------|
| `/E` | 递归复制子目录（含空目录） |
| `/DCOPY:T` | 保留目录时间戳 |
| `/R:3` | 失败重试 3 次 |
| `/W:5` | 重试间隔 5 秒 |
| `/NP` | 不显示进度百分比 |
| `/LOG:<logfile>` | 写日志到文件 |

**禁止使用：`/MIR`、`/PURGE`（会删除目标多余文件）。**

## 错误处理

```
判断失败是否会导致后续项连续失败：
  ├─ 会（空间不足、进程未关闭）→ 立刻停下来，告知用户
  └─ 不会（单项目失败）→ 跳过继续，最后汇总
```

每执行一个工具前检查目标盘剩余空间，不够则暂停告知用户。

## 验证

| 层级 | 验证什么 | 怎么做 |
|------|---------|--------|
| L1 配置验证 | 改的值写进去了 | reg query / echo %VAR% / 解析配置文件 |
| L2 数据验证 | 数据在新位置 | 检查目标目录文件数量和大小 |
| L3 人工确认 | app 能正常使用 | 请用户打开 app 确认 |

L1 + L2 自动执行，L3 人工确认。

## 回滚

```
Type A：不可逆

Type B：
  从 .rollback/ 恢复原始配置
  数据留在目标盘不搬回

Type C：
  1. 删除 junction
  2. C 盘够 → 从目标盘复制回 C 盘（完美回滚）
  3. C 盘不够 → junction 反向指向目标盘（降级回滚）
  4. 都不行 → 告知用户手动处理
```

回滚 UX：用户试过重启仍失败 → 直接回滚，不再多问。
