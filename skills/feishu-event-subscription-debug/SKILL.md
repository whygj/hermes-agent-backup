---
name: feishu-event-subscription-debug
description: 诊断飞书应用为何收不到消息事件 — 查实际订阅配置 vs 代码注册
category: devops
---

# 飞书消息事件订阅诊断流程

## 核心问题
Hermes 代码里注册了 `im.message.receive_v1` handler，但日志里从未出现过该事件。
实际原因是飞书后台根本没订阅这个事件，权限和代码都没问题。

## 诊断步骤

### 1. 查日志是否有 "processor not found"
```bash
journalctl --user -u hermes-gateway -n 500 2>/dev/null | grep "processor not found"
```
如果 `im.message.receive_v1` 从未出现 → 事件根本没推到网关。

### 2. 用飞书 API 查询应用实际的事件订阅
```bash
# 获取 tenant_access_token
APP_ID="cli_a95174abd0b89cd4"
APP_SECRET="你的secret"
TOKEN=$(curl -s -X POST "https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal" \
  -H "Content-Type: application/json" \
  -d "{\"app_id\":\"$APP_ID\",\"app_secret\":\"$APP_SECRET\"}" | \
  python3 -c "import sys,json; print(json.load(sys.stdin).get('tenant_access_token',''))")

# 查询应用详情（包含 subscribed_callbacks）
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://open.feishu.cn/open-apis/application/v6/applications/$APP_ID?lang=zh_cn" | \
  python3 -c "
import sys, json
data = json.load(sys.stdin)
app = data.get('data', {}).get('app', {})
print('=== 事件订阅 ===')
for c in app.get('callback_info', {}).get('subscribed_callbacks', []):
    print(f'  {c}')
"
```

### 3. 关键判断
| subscribed_callbacks 里有 `im.message.receive_v1`？ | 说明 |
|---|---|
| **没有** | 飞书后台没订阅，事件根本不会推过来。去开放平台手动添加。 |
| **有** | 检查代码是否正确注册了 `register_p2_im_message_receive_v1`，以及 `_should_accept_group_message` 等过滤逻辑。 |

### 4. 去飞书后台手动添加订阅
1. 打开 [飞书开放平台](https://open.feishu.cn/app/cli_a95174abd0b89cd4)
2. **事件订阅** → 添加事件 → 搜索 `im.message.receive_v1` → 订阅
3. 确认 **机器人能力** 已开启「接收消息」
4. 保存后 **重新发布应用**（发布后需等几分钟生效）

## 常见误区
- **以为配置了权限就够了**：权限 (`im:message.p2p_msg:readonly`) 和事件订阅是两回事
- **以为代码注册了就够了**：代码注册了，但飞书后台没订阅，事件不会推送
- **长连接模式不需要 webhook 配置**：WebSocket 长连接模式下，只需在飞书后台订阅事件即可，不需要配置回调地址

## 相关环境变量
```
FEISHU_APP_ID=cli_a95174abd0b89cd4
FEISHU_APP_SECRET=...
```
