---
name: openclaw-server-setup
description: 腾讯云新加坡服务器初始化检查清单 - GitHub PAT、COS挂载、权限问题
category: devops
---

# OpenClaw 服务器初始化检查清单

## 首次连接到腾讯云新加坡服务器时必做

### 1. GitHub Fine-Grained PAT 配置

**常见错误**：PAT 格式是 `github_pat_`（新格式），认证头必须用 `Bearer`，不是 `token`

```bash
# ✅ 正确 - curl 用 Bearer
curl -H "Authorization: Bearer github_pat_xxxx" "https://api.github.com/user"

# ❌ 错误 - 会返回 401 Bad credentials
curl -H "Authorization: token github_pat_xxxx" "https://api.github.com/user"
```

**git credential 存储**（用于 git clone 私有仓库）：
```bash
git config --global credential.helper store
echo "https://github_pat_xxxx@github.com" > ~/.git-credentials
chmod 600 ~/.git-credentials
```

### 2. 腾讯云 COS 检查

**已存在的 cosfs 挂载**：
- 挂载点：`/lhcos-data`
- Bucket：`lhcos-8c9a3-1316344754:/lhcos-data`
- 协议：cosfs FUSE
- 域名：`cos.ap-singapore.myqcloud.com`

**权限注意**：
- cosfs 由 `root` 进程（PID 9709）挂载
- ubuntu 用户无写权限
- lighthouse 用户可读写
- 写入用：`sudo -u lighthouse sh -c 'echo test > /lhcos-data/.test'`

### 3. COS 存储信息

| 类型 | 容量 | 到期 |
|------|------|------|
| 标准存储容量包 | 50G | 2027-04-12 |
| 对象存储月包 | 50G | 5月12日 |

### 4. 记忆备份来源

- GitHub 仓库：`whygj/openclaw-workspace`
- 备份目录：`/lhcos-data/openclaw-backup/YYYYMMDD/`
- 核心文件：MEMORY.md, LONGTERM_MEMORY.md, SOUL.md, PLANS.md, team-config/

### 5. COS 写入示例

```bash
# 用 lighthouse 用户写入 COS 备份
sudo -u lighthouse sh -c 'echo "content" > /lhcos-data/secrets/github_token.txt'
```

## 关键陷阱

1. **Fine-Grained PAT 用 Bearer 认证** — 旧版 git 可能不兼容，先测试 API
2. **cosfs 写权限用 lighthouse** — ubuntu 用户写会失败但无报错
3. **Token 备份到 COS** — 每次配置完立即备份
4. **cc-switch 数据库** — 安装后是空的，provider 需要手动 SQL 插入
5. **fallback_providers 格式** — 必须是 `[{'provider': 'xxx', 'model': 'yyy'}]`，字符串列表会静默失效
6. **GLM-5.1 响应** — 回复在 `reasoning_content` 字段，不是 `content`（思考模型特性）
7. **天翼云 GLM 端点** — base_url 是 `https://wishub-x6.ctyun.cn/coding/v1`

## 天翼云 GLM-5.1 配置（cc-switch + Hermes）

### cc-switch 配置（SQL 方式，因为 CLI 需要 TTY）
```python
import sqlite3, uuid, time, json
conn = sqlite3.connect('/home/ubuntu/.cc-switch/cc-switch.db')
cur = conn.cursor()
provider_id = str(uuid.uuid4())
now = int(time.time())
cur.execute("""
    INSERT INTO providers (id, app_type, name, settings_config, website_url, category,
        created_at, sort_index, notes, icon, icon_color, meta, is_current, in_failover_queue,
        cost_multiplier, provider_type)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
""", (provider_id, 'claude', 'GLM-5.1 (天翼云)', '{}',
    'https://wishub-x6.ctyun.cn', 'openai', now, 0, 'GLM-5.1 via 天翼云 Coding Plan',
    '', '#4B9EFF', '{}', 1, 0, '1.0', 'openai'))
cur.execute("""
    INSERT INTO provider_endpoints (provider_id, app_type, url, added_at)
    VALUES (?, ?, ?, ?)
""", (provider_id, 'claude', 'https://wishub-x6.ctyun.cn/coding/v1/chat/completions', now))
# settings_config 需要单独更新：
cur.execute("UPDATE providers SET settings_config=? WHERE id=?",
    (json.dumps({'api_key': 'cp_b767db255ed84fb6be3b22b41d9deb5a', 'model': 'GLM-5.1'}), provider_id))
conn.commit()
```

### Hermes config.yaml 配置
```yaml
providers:
  tianyiyun-glm:
    type: openai
    model: GLM-5.1
    base_url: https://wishub-x6.ctyun.cn/coding/v1
    api_key: cp_b767db255ed84fb6be3b22b41d9deb5a
fallback_providers:
  - {provider: tianyiyun-glm, model: GLM-5.1}
```

### 天翼云 GLM API 测试
```bash
curl -X POST https://wishub-x6.ctyun.cn/coding/v1/messages \
  -H "Authorization: Bearer cp_b767db255ed84fb6be3b22b41d9deb5a" \
  -H "Content-Type: application/json" \
  -H "anthropic-version: 2023-06-01" \
  -d '{"model":"GLM-5.1","max_tokens":10,"messages":[{"role":"user","content":"say hi"}]}'
```

### 模型路由策略
- 默认：MiniMax-M2.7（日常对话、阅读、写作、分析）
- 代码/策略任务：GLM-5.1（天翼云）
- 切换方式：gateway session 用 `/model GLM-5.1` 命令
