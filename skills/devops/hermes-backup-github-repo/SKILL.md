---
name: hermes-backup-github-repo
description: 创建 Hermes Agent 专属 GitHub 备份仓库的标准流程，包括脱敏处理和 secret scanning 拦截处理
triggers:
  - 创建备份仓库
  - GitHub push 被 secret scanning 拦截
---

# Hermes Backup GitHub Repo — 创建专属备份仓库

## 触发条件
创建新的 GitHub 备份仓库，并需要推送包含敏感信息（如记忆文件）的代码时使用。

## 标准流程

### 1. 创建 GitHub 仓库（API）
```bash
curl -s -X POST \
  -H "Authorization: token $GITHUB_PAT" \
  -H "Content-Type: application/json" \
  -d '{"name":"hermes-agent-backup","description":"描述","private":false}' \
  "https://api.github.com/user/repos"
```

### 2. 初始化本地 Git（先脱敏！）
```bash
git init
git config user.email "mling@hermes.agent"
git config user.name "墨凌/小凌"
git remote add origin https://github.com/whygj/<repo-name>.git
```

### 3. 脱敏记忆文件（关键！）
在首次 commit 前，必须把记忆文件里的敏感内容替换为占位符：
```bash
# 替换 GitHub PAT
sed -i 's/github_pat_xxx/<GITHUB_PAT>/g' memories/*.md

# 替换其他 token
sed -i 's/sk-xxx/<API_KEY>/g' memories/*.md
```

### 4. 提交并推送
```bash
git add .
git commit -m "🎉 初始备份：memories + skills ($(date +%Y-%m-%d))"
git branch -M main
git push -u origin main
```

### 5. 如果 Push 被 Secret Scanning 拦截
如果报错 `GH013: Repository rule violations — Push cannot contain secrets`，说明旧提交历史里有真实 token。**不能用普通 push**，必须：

```bash
# 方案：用软 reset + amend 重写提交（最干净）
git reset --soft <干净提交的SHA>
git commit --amend -m "新提交消息"
git push --force origin main
```

**不要试图 `git rebase -i` 删除某个 commit** — GitHub 仍然会扫描所有历史。

## 关键教训

1. **先脱敏，再 commit** — GitHub secret scanning 在 push 时扫描，不是 commit 时
2. **一旦真实 token 进入历史，只能重写历史** — amend 或 reset都可以，但必须 force push
3. **记忆文件路径**：`~/.hermes/memories/MEMORY.md` 和 `USER.md`
4. **token 占位符**：用 `<GITHUB_PAT>`、`<API_KEY>` 等，不要用 `***` 或 `REDACTED`（可能仍被识别）

## 验证
推送后检查 GitHub 仓库页面，确认：
- 0 Secret 警告
- commit 作者是 "墨凌/小凌"
