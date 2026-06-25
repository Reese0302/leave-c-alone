# leave-c-alone

>把 Windows C 盘还给系统。

## 安装

```bash
git clone https://github.com/Reese0302/leave-c-alone.git .claude/skills/leave-c-alone
```

安装后在 Claude Code 中说「清理 C 盘」或输入 `/leave-c-alone` 即可触发。

---

## 它做什么

检测 C 盘上的高增长数据（微信聊天记录、浏览器数据、临时文件等），给你三个选项：

| 类型 | 操作 | 风险 |
|------|------|------|
| **A. 清理** | 删除临时文件、回收站、Windows.old | 不可逆，需逐项确认 |
| **B. 官方迁移** | 用应用自带设置搬到其它盘 | 低，可回滚 |
| **C. Junction** | NTFS 符号链接重定向 | 中，目标盘离线会出错 |

你选，Claude 执行。不自动删任何东西。

## 适合谁

- C 盘空间告急，想把数据搬到 D 盘 / E 盘
- 不想手动研究每个应用的迁移方法
- 想要一个可回滚的迁移方案，而不是一顿乱删

## 不做什么

- 不做全盘垃圾扫描（只处理已知的高增长数据源）
- 不做磁盘空间分析报告
- 不做长期监控

## 支持的应用

| 应用 | 预估大小 | 迁移方式 |
|------|----------|----------|
| 微信 | 2–20 GB | 应用内设置 / Junction |
| Chrome | 0.5–3 GB | 启动参数 / Junction |
| Edge | 0.5–3 GB | 启动参数 / Junction |
| Windows 临时文件 | 1–5 GB | 清理 |
| Windows.old | 5–20 GB | 清理 |
| 回收站 | 不定 | 清理 |

更多应用可通过编辑 `resources/tools.json` 添加。

## 使用方式

在 Claude Code 中说：

```
清理 C 盘
```

或

```
C 盘满了，帮我迁移
```

Skill 会自动触发，按以下流程执行：

1. **检测** — 扫描各应用目录，列出超过 500MB 的项目
2. **Pre-flight** — 检查目标盘空间、进程阻塞
3. **选择** — 你勾选要执行的项目
4. **执行** — 按清理 → 官方迁移 → Junction 顺序执行
5. **验证** — 自动检查配置 + 数据，你确认应用正常
6. **报告** — 汇总释放空间

## 安全设计

- **永远不直接删除原目录** — 重命名 → 确认 → 延迟删除
- **一切决策交给你** — AI 只推荐，不自动执行
- **可回滚** — 配置快照保存在 `<目标盘>\LeaveC\.rollback\`，Junction 失败自动恢复原目录
- **幂等** — 重复运行不会破坏已有迁移

## 文件结构

```
leave-c-alone/
├── SKILL.md              # Skill 定义
├── resources/
│   ├── tools.json        # 应用定义（进程、路径、迁移方法）
│   ├── detection-protocol.md
│   ├── pre-flight-protocol.md
│   └── migration-protocol.md
├── LICENSE
└── CHANGELOG.md
```

## License

MIT
