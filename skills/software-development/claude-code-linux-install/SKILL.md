---
name: claude-code-linux-install
description: Install Claude Code CLI on Linux (avoids fake npm package trap)
---

# Claude Code Linux Installation

## When to Use
Install Claude Code CLI on Linux (Ubuntu/Debian/etc.) when the official install script is unavailable or blocked.

## Steps

### 1. Remove any fake/impersonator package
```bash
sudo rm -f /usr/bin/claude-code  # remove fake binary if present
sudo npm uninstall -g claude-code 2>/dev/null
```

### 2. Install the correct package
```bash
sudo npm install -g @anthropic-ai/claude-code
```

### 3. Verify
```bash
claude --version
# Should output: 2.x.x (Claude Code)
```

## Key Pitfall
- `npm install -g claude-code` installs a **fake/impersonator package** — not the real Anthropic Claude Code.
- The real package is `@anthropic-ai/claude-code`.
- The fake binary at `/usr/bin/claude-code` prints "Wrong package!" and directs you to the correct npm package name.

## Verification Commands
```bash
which claude          # should return /usr/bin/claude
claude --version      # should return 2.x.x (Claude Code)
```

## Also Install: cc-switch
```bash
# Linux x64
curl -fsSL https://github.com/saladday/cc-switch-cli/releases/latest/download/cc-switch-cli-linux-x64-musl.tar.gz -o /tmp/cc-switch.tar.gz
tar -xzf /tmp/cc-switch.tar.gz -C /tmp
chmod +x /tmp/cc-switch
sudo mv /tmp/cc-switch /usr/local/bin/
rm /tmp/cc-switch.tar.gz
cc-switch --version
```
