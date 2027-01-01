---
name: git-merge-request
description: 起草、创建或审查 GitHub PR 或 GitLab MR，检查描述排版及发布结果。
---

# git-merge-request

以包含本技能的 .agents 目录的父目录为规则包根目录。遵守根目录下的 AGENTS.md。下文的参考文件均相对于 .agents/references/。
1. 读 merge-request.md 和 ci-cd-admission.md。确认仓库与分支，检查 git log <base>..<head> 和 git diff <base>...<head>。
2. 审查时按规范报告发现和测试缺口。创建前查重，按 merge-request.md 展示标题和多行正文，检查独立加粗标题、空行与列表。确认远端 head 已包含目标 SHA。
3. 仅在明确授权后，按平台指定源分支和目标分支，在 GitLab 创建 MR 或在 GitHub 创建 PR。使用多行文本传递正文。缺权限或远端分支时保留草稿，说明阻塞。不要自动推送、合并或发布评审。
4. 创建后按 merge-request.md 回读远端描述，核对换行和列表，返回链接、排版核验结果与检查状态。不能回读时明确标注未核验。
