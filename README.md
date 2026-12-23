# open-skills

可复用的个人技能集合。每个 skill 的说明和配套脚本放在 `skills/<skill-name>/` 下。

| Skill | 用途 |
| --- | --- |
| [windows-c-drive-clean](skills/windows-c-drive-clean/SKILL.md) | Windows C 盘空间分析、缓存清理预览和分级清理流程 |
| [speckit-enhanced-specify](skills/speckit-enhanced-specify/SKILL.md) | 生成带验证策略和跨会话恢复要求的功能规格 |
| [speckit-enhanced-plan](skills/speckit-enhanced-plan/SKILL.md) | 生成设计产物、验证策略和执行状态文件 |
| [speckit-enhanced-tasks](skills/speckit-enhanced-tasks/SKILL.md) | 生成带验证命令、反馈闭环和恢复检查点的任务清单 |
| [speckit-enhanced-implement](skills/speckit-enhanced-implement/SKILL.md) | 按小任务执行，实现、验证、修复、提交并持久化状态 |
| [speckit-enhanced-analyze](skills/speckit-enhanced-analyze/SKILL.md) | 检查规格、计划、任务之间的覆盖、验证和恢复缺口 |
| [speckit-enhanced-converge](skills/speckit-enhanced-converge/SKILL.md) | 检查代码与规格的差距并追加可追踪的收敛任务 |

## Enhanced Speckit workflow

```text
speckit-enhanced-specify
  -> speckit-enhanced-plan
  -> speckit-enhanced-tasks
  -> speckit-enhanced-analyze
  -> speckit-enhanced-implement
  -> speckit-enhanced-converge
  -> speckit-enhanced-implement  # execute convergence tasks
```

这套增强版增加了：

- `verification.md`：命令、预期结果、验收证据和人工审批点
- `execution-state.md`：当前任务、最后稳定提交、验证证据、阻塞项和下一步
- 每个任务的实现 -> 运行检查 -> 读取失败 -> 修复 -> 重跑闭环
- 验证通过并写入证据后才能把任务标记为 `[X]`
- 小粒度 Git 提交作为跨会话恢复和回滚检查点

## Installation

把对应的整个 skill 文件夹复制到所用工具的 skills 目录，保留 `SKILL.md` 与 `scripts/` 的相对位置。

例如复制增强版 Speckit：

```powershell
git clone https://github.com/<owner>/open-skills.git
Copy-Item -Recurse .\open-skills\skills\speckit-enhanced-* "$HOME\.agents\skills\"
```

在 Codex 中，也可以把仓库放到项目的 `.agents/skills/` 下，或放到用户级 `$HOME/.agents/skills/` 下，然后重启 Codex。

技能名称使用 `speckit-enhanced-*`，因此不会覆盖官方 `speckit-*` 技能。

## Publishing notes

- 公开仓库只包含可复用技能，不要提交本机运行状态、密钥、日志或项目私有文件。
- 这些增强技能来自 Spec Kit 的原始技能结构；发布前请保留并核对上游许可证和版权说明。
- 安装第三方技能前应先审阅 `SKILL.md`、脚本和权限要求。

## Windows C Drive Clean

在 `skills/windows-c-drive-clean/` 目录打开 PowerShell：

```powershell
# 只读分析
.\scripts\measure-c-drive.ps1

# 预览清理目标，不删除文件
.\scripts\clean-safe-caches.ps1

# 审核目标并关闭相关应用后，执行已确认的清理
.\scripts\clean-safe-caches.ps1 -Execute
```

脚本使用运行时用户目录，不依赖作者的用户名或本机安装路径。测量脚本不采集窗口标题。
运行报告仍可能包含本机路径和私人文件名，请脱敏后再分享。仓库不包含个人运行报告、桌面旧脚本或私人下载文件清单。
