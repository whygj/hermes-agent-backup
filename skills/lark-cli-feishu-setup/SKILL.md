---
name: lark-cli-feishu-setup
description: 安装和配置 lark-cli 用于飞书文档发布
category: productivity
---

# lark-cli 飞书凭证配置

## 问题：npm 安装权限报错

```bash
# 错误：permission denied on /usr/lib/node_modules/
npm install -g @larksuite/cli

# 解决：安装到用户目录
npm install -g @larksuite/cli --prefix ~/.local
```

注意：包名是 `@larksuite/cli`，不是 `@larksuiteoapi/lark-cli`。

## 配置凭证（非交互式）

```bash
export PATH="$HOME/.local/bin:$PATH"

# 方式1：非交互式（推荐，AI agent 使用）
echo "App Secret" | lark-cli config init --app-id cli_a9514e258f78dcdb --app-secret-stdin

# 方式2：交互式（需要终端）
lark-cli config init
```

凭证来自：https://open.feishu.cn/app 创建应用后获取

## 用户授权（device code 流程）

`lark-cli doctor` 出现 `no user logged in` 时需要授权：

```bash
# 获取设备码和验证链接
lark-cli auth login --domain docs --json --no-wait
# 返回 device_code 和 verification_url

# 用户在浏览器打开 verification_url，输入 user_code 授权

# 然后执行（阻塞直到用户授权完成）
lark-cli auth login --device-code <device_code>
```

常用 domain：`docs`, `drive`, `wiki`, `calendar`, `im`, `sheets`, `base`

## 验证配置

```bash
lark-cli doctor
# 全部 pass 才算配置成功（app_resolved + token_exists 都 pass）
```

## 关键文件位置

- 二进制：`~/.local/bin/lark-cli`
- 配置：`~/.lark-cli/config.json`

## 常见错误

| 错误 | 解决方法 |
|------|---------|
| `npm install E404 @larksuiteoapi/lark-cli` | 包名是 `@larksuite/cli`，不是 `@larksuiteoapi/lark-cli` |
| `permission denied` on `/usr/lib/node_modules/` | 用 `npm install -g @larksuite/cli --prefix ~/.local` |
| `config file` fail / `invalid config format: no apps` | 运行 `lark-cli config init --app-id X --app-secret-stdin` |
| `no user logged in` | 运行 `lark-cli auth login --domain docs --json --no-wait` 获取设备码授权 |
