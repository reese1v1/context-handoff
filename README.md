# context-handoff

用于在长对话或上下文压缩后安全迁移任务状态的 Agent Skill。

## 能力概览

- **导出 / 更新交接（Export / Update）**：不改业务代码，将已确认状态增量写入工作区根目录 `HANDOFF.md`；位于 Git 仓库内时自动追加规则到根目录 `.gitignore`（不自动提交或取消追踪）。
- **恢复上下文（Resume）**：新会话中直接调用 `/context-handoff`（可附带继续任务的提示词）即可自动读取 `HANDOFF.md`，复述约束后直接衔接任务，不扫描全仓、不重试已否决方案。
- **安全与防失真**：零编造（无法确认的标 `[待确认]`）、敏感信息替换为 `[REDACTED]`、低 Token 精简模板。

## 目录结构

```text
context-handoff/
├── SKILL.md
├── references/
│   └── handoff-template.md
├── .gitignore
└── README.md
```

## 安装

- **从 SkillHub 安装**：
  ```bash
  skillhub install context-handoff --namespace user_a434c43b
  ```
- **手动安装**：将本目录复制或克隆到全局目录（如 `~/.agents/skills/context-handoff/` 或 `~/.gemini/config/skills/context-handoff/`）或项目根目录 `.agents/skills/context-handoff/`。

## 使用示例

- 导出：`对话已经压缩过了，请帮我导出交接到 HANDOFF.md，不要改业务代码。`
- 恢复：`/context-handoff 继续修复登录接口的 401 问题`
