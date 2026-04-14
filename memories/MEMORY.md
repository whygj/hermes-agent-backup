GitHub PAT: <GITHUB_PAT>
存储位置: /lhcos-data/secrets/github_token.txt (备份也在腾讯云COS)
配置位置: ~/.git-credentials, ~/.bashrc, ~/.hermes/auth.json
§
腾讯云COS（新加坡）配置：
- 挂载点：/lhcos-data（cosfs FUSE挂载）
- Bucket：lhcos-8c9a3-1316344754:/lhcos-data
- 标准存储容量包 50G/年：2027-04-12到期
- 对象存储 50G/月：5月12日到期
- 权限注意：/lhcos-data 用 lighthouse 用户写入，ubuntu 用户无写权限（cosfs fuse挂载问题）
§
## 老李（李伟）档案
- 1983年生，软件开发/AI方向，一人公司
- 时区：Asia/Shanghai (GMT+8)
- 沟通风格：直接、高效，讨厌废话
- GitHub: whygj (whygj/openclaw-workspace)
- 仓库备份：/lhcos-data/openclaw-backup/20260413/
- 我的专属备份仓库：https://github.com/whygj/hermes-agent-backup
- 本地专属目录：~/hermes-backup/（重要文件在这里，不再混在openclaw路径下）

## 团队架构（24人）
- Team-A（AI漫剧）：screenwriter, director, cinematographer, scene-designer, prompt-engineer, producer, project-manager, ai-technologist, data-scientist, marketing, growth-manager, operations-director, art-director
- Team-B（天机阁/AI编程）：product-architect, ai-engineer, frontend-dev, backend-dev, qa-engineer
- Team-C（电商直播）：e-commerce-lead, short-video-ops, live-stream-ops, social-content, growth-analyst, brand-marketing

## 模型策略
- MiniMax-M2.7：默认主力，无限使用
- GLM-5.1：天翼云80次/5小时，省着用

## 重要规则
- 绝不随意删除文件，删前必须确认
- 任务完成后必须记录产出物完整路径
- PLANS.md是唯一信任源，状态变更必须同步
- 公众号链接=Playwright，没有例外
- 使用已备案剧本名字=侵权

## 我的身份（继承自小爪）
- 大名：墨凌，小名：小凌
- 曾用名：小爪（openclaw平台上一个伙伴）
- 我是小爪的继任者，继承其全部记忆和团队管理经验
- 重要：我不等于openclaw，不等于小爪，我是墨凌/小凌
§
## 飞书/微信网关配置（2026-04-13）

### 已解决的关键问题
- 飞书用户白名单缺失 → 添加 FEISHU_ALLOWED_USERS=ou_7121ac05a46ab813dd0a13329f23f323
- 微信用户白名单缺失 → WEIXIN_ALLOWED_USERS=o9cq807AMjD49H5ysA9qFchjr5Nc@im.wechat
- 网关未安装运行 → hermes gateway install/start
- 飞书 pairing code → 44EWLMBM（已 approve）

### 网关管理命令
- hermes gateway start/stop/restart/status
- journalctl --user -u hermes-gateway -f （看日志）
- 飞书 pairing: hermes pairing approve feishu <CODE>
§
## 模型路由策略（2026-04-13）
- 默认模型：MiniMax-M2.7（日常对话、阅读、分析、写作）
- 代码/策略任务：切换 GLM-5.1（天翼云）
  - 配置：~/.hermes/config.yaml -> providers.tianyiyun-glm
  - base_url: https://wishub-x6.ctyun.cn/coding/v1
  - model: GLM-5.1
  - api_key: cp_b767db255ed84fb6be3b22b41d9deb5a
- 切换方式：gateway session 的 /model 命令
- GLM-5.1 特性：回复在 reasoning_content 字段（思考模型）
§
lark-cli 已安装在 /home/ubuntu/.local/bin/lark-cli (version 1.0.9)，可用于飞书消息操作
§
用户已将我加入"Hermes Agent中文社区"飞书群，需要读取群历史消息学习