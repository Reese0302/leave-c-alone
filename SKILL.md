---
name: leave-c-alone
description: |
  将 Windows C 盘调整为「仅承载系统」状态，迁移高增长数据到其它盘。
  ALWAYS use when: 用户说「清理C盘」「C盘满了」「迁移C盘」「leave c alone」
  Do NOT use when: 用户想做全盘扫描报告、磁盘空间分析、长期监控
  Output format: 迁移计划清单 + 执行结果汇总
scope: project
---

# Leave C Alone

一次性将 Windows C 盘调整为「仅承载系统」状态，迁移高增长数据到其它盘。

## 五问速答

**Q: 这个 skill 做什么？**
A: 检测 C 盘高增长数据，给用户三个选项：清理、官方迁移、Junction 重定向。用户选，AI 执行。

**Q: 什么时候用？**
A: 用户说「C 盘满了」「清理 C 盘」「迁移 C 盘」。

**Q: 什么时候不用？**
A: 用户要磁盘分析报告、全盘扫描、长期监控。

**Q: 输出什么？**
A: 迁移计划清单（用户勾选）→ 执行结果汇总（释放了多少空间）。

**Q: 用户需要做什么？**
A: 选要迁移的项目 → 关闭相关应用 → 确认 app 能正常使用。

## 核心原则

1. **C 盘属于系统** — 只保留 Windows/Boot/Driver/System Component
2. **官方方案优先** — 有官方迁移就用官方，Junction 是最后选项
3. **一切抉择交给用户** — AI 不自动删除、不自动迁移，只推荐 + 执行
4. **说后果，不说术语** — 「删了无法回退 Windows 版本」而不是「未验证，中风险」

## 执行流程

### 阶段一：检测

读取 `resources/tools.json`，对每个工具：

1. 检查进程是否在运行（`tasklist | findstr`）
2. 检查目录是否存在（`dir`）
3. 计算目录大小（PowerShell `Get-ChildItem -Recurse | Measure-Object -Property Length -Sum`）
4. 只展示超过 500MB 的项目

输出格式：按工具分组，每个工具展示检测到的目录、大小、可用方法。

### 阶段二：Pre-flight Check

只读检查，不写任何数据：

1. **空间检查** — C 盘剩余 vs 迁移总量，目标盘剩余 vs 迁移总量
2. **目标盘检查** — 是否存在、是否可移动磁盘（USB → 警告）、剩余空间是否足够
3. **进程检查** — must 级别阻塞，should 级别警告

目标盘选择：自动推荐剩余空间最大的固定磁盘，用户可覆盖。

### 阶段三：用户选择

用 AskUserQuestion 分组展示，用户勾选要执行的项目：

**Type A（清理）：**
- 每项展示：名称 + 大小 + 后果说明
- 默认不勾选，用户必须主动选择
- 高风险项（如 Windows.old）标 ⚠️

**Type B（官方迁移）：**
- 每项展示：名称 + 大小 + 迁移方法 + 步骤
- 默认勾选，用户可取消
- 标注迁移方式：应用内设置 / 环境变量 / 启动参数

**Type C（Junction，仅限用户主动选择）：**
- 每项展示：名称 + 大小 + 风险说明
- 默认不勾选
- 明确告知：Junction 是文件系统 trick，目标盘拔了 app 会报错，删除 junction 会同时删除目标数据

### 阶段四：执行

按顺序执行：**A（清理）→ B（官方迁移）→ C（Junction）**

#### Type A：清理

逐项删除，记录释放空间。

#### Type B：官方迁移

按 method 分类执行：

- `app_setting`：展示操作步骤，用户手动执行，用户确认完成
- `launch_param`：展示快捷方式修改指引，用户手动执行
- `shell_folder` / `env_var` / `config_file`：AI 自动执行
  1. 快照原始配置到 `<TARGET>\LeaveC\.rollback\`
  2. 创建目标目录
  3. 复制数据（robocopy，禁止 /MIR）
  4. L2 验证：目标目录文件数量和大小
  5. 修改配置
  6. L1 验证：读回配置值

#### Type C：Junction

1. 原目录 rename 为 `%path%.backup`（NTFS 原子操作）
2. robocopy 复制到目标盘
3. 验证目标完整性（文件数量 + 总大小）
4. 创建 junction（`mklink /J`）
5. 失败 → rename .backup 回原名，零损失
6. 用户确认 app 能正常使用 → 删除 .backup

**robocopy 参数：** `robocopy "<source>" "<target>" /E /DCOPY:T /R:3 /W:5 /NP /LOG:<logfile>`
**禁止使用：** `/MIR`、`/PURGE`

**关键：永远不直接删除原目录。重命名 → 确认 → 延迟删除。**

### 阶段五：验证

全部执行完毕后统一验证：

- **L1 配置验证** — 读回配置值，确认已修改（自动）
- **L2 数据验证** — 检查目标目录文件数量和大小（自动）
- **L3 人工确认** — 请用户打开 app 确认能正常使用（用户操作）

需要重启的 app 单独提醒（如「⚠️ Docker 需要先重启 Desktop 才能验证」）。

用户确认「都正常」→ 完成报告。
用户报告 app 打不开 → 建议重启 → 仍不行 → 直接回滚（不再问）。

### 阶段六：完成报告

```
全部完成 ✅
C: {before}→{after} GB  目标盘剩余 {remaining} GB
已执行 {n} 项，跳过 {m} 项
回滚：再运行一次即可
```

## 回滚策略

```
Type A：不可逆，已通过用户逐项确认预防

Type B：
  从 .rollback/ 恢复原始配置
  数据留在目标盘不搬回

Type C：
  1. 删除 junction
  2. C 盘够 → 从目标盘复制回 C 盘（完美回滚）
  3. C 盘不够 → junction 反向指向目标盘（降级回滚）
  4. 都不行 → 告知用户手动处理（Pre-flight 已预防此场景）
```

回滚 UX：用户试过重启仍失败，直接回滚，不再多问。

## 幂等性

重复运行不会破坏已有迁移：

1. 检测 `<TARGET>\LeaveC\` 是否存在
2. 检测 C 盘原目录是否已经是 junction（`dir /AL`）
3. 已迁移的跳过，只处理遗漏项

## DO NOT

- 不做垃圾清理器（只处理高增长数据，不扫描临时文件之外的「垃圾」）
- 不做磁盘分析器（不生成 Top10 占用排行）
- 不做全盘扫描报告
- 不做长期监控
- 不自动删除任何内容（Type A 必须用户逐项确认）
- 不自动迁移（Type B/C 必须用户勾选）
- 不对用户文档做 Junction（文档走 Windows Shell Folder 重定向）
- 不使用 `/MIR` 或 `/PURGE`（会删除目标多余文件）

## 资源文件

- `resources/tools.json` — 工具定义（进程、路径、迁移方法、兼容性）
- `resources/detection-protocol.md` — 检测协议详情
- `resources/pre-flight-protocol.md` — Pre-flight Check 详情
- `resources/migration-protocol.md` — 迁移执行协议详情
