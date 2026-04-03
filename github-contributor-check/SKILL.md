---
name: github-contributor-check
description: 用于检查一个 GitHub 仓库在新增 skill 并推送后，贡献者列表是否只显示真实提交者账号，适合做最小复现实验。
---

# GitHub Contributor Check

这个 skill 用来做一个很窄的验证任务：往测试仓库提交最小 skill 后，回查 GitHub Contributors。

## 工作流

1. 在空仓库或最小仓库中新增一个 skill 目录。
2. 只创建必需文件 `SKILL.md`，避免引入额外工具链。
3. 用本地 git 正常提交并推送。
4. 用 GitHub API 或页面回查 contributors。

## 验收口径

- contributors 里应只出现真实 Git 提交者账号。
- 若出现额外头像，需要继续核对是否来自 GitHub App、共同作者信息或平台自动注入。
