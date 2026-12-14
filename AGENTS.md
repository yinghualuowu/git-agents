# Git 协作规则

下文的 .agents 路径相对于本文件所在目录。处理子项目时先确认目标仓库、项目自己的 AGENTS.md、Hook 和分支保护。以项目明确约束为准，冲突无法解决时先说明。
只在目标仓库操作，多仓库分别检查、验证和提交。保留用户未提交及已暂存的工作。禁止泄露凭据、个人数据和非公开日志。

按任务读取 .agents/skills/ 下相应目录的 SKILL.md：
- 判断或创建 AI 工作分支用 ai-agent-branch。
- 准备提交说明或提交用 git-commit。
- 起草、创建或审查 GitHub PR 用 git-merge-request。
- 跨阶段开发、版本发布和回滚用 git-workflow。

默认只准备方案。提交、推送、发布评论、创建 PR、合并、打标签和发布各自需要用户明确授权。提交技能绝不推送。历史操作先读 .agents/references/git-governance.md。结束时报告实际改动、验证结果和未执行事项。