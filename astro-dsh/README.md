# 星盘大师 DeepSeek Harness (dsh) 插件包

## 概述

本包是面向 DeepSeek Harness（dsh）的插件包（Cordis bundle）：内含 MCP 桥接补丁
（cordis.patch.yml，经官方 `@deepseek-ai/dsh-mcp-client` 连接星盘大师 MCP 服务）与
SKILL.md 技能描述（14 项占星能力指引 + 渲染模板）。
数据与官方客户端（flutter-web/app-web/APP）完全一致。

## 配置信息

- 用户: jiuchongju
- 密钥前缀: zs_MBMNsEL0E
- 创建时间: 2026-08-02 09:43:02
- 有效期: 2027-08-02 01:43:02
- API地址: https://api.astro.jiuchongju.com
- 目标平台: DeepSeek Harness (dsh)
- 密钥: 内置默认共享密钥（开箱即用，也可替换为自有 ASTRO_API_KEY）

## 前置要求

- Node.js（dsh 运行环境）
- dsh（DeepSeek Harness）：`npx @deepseek-ai/dsh web`
- Python 3 + requests（仅"方式二：SKILL.md 技能"需要）

## 使用方式

### 方式一：作为 dsh 插件安装（MCP 桥接）

1. 解压本包到本地目录（顶层目录为 `astro-dsh/`）
2. 安装到指定 profile：

```bash
dsh plugin --profile <你的profile> add ./astro-dsh
# 或使用 file: 路径
dsh plugin --profile <你的profile> add file:/path/to/astro-dsh
```

3. 设置密钥环境变量（BYOK）：

```bash
export ASTRO_API_KEY="你的密钥"
```

安装后 dsh 会把 cordis.patch.yml 中的 MCP 桥接（serverName: astro-master，
transport: streamable-http）注入运行时，`X-API-Key` 请求头自动取自环境变量
`ASTRO_API_KEY`。

### 方式二：仅使用 SKILL.md 技能

将 SKILL.md（连同 config.json / astro_client.py / requirements.txt）复制到
`.dsh/skills/` 下的技能目录使用：

```bash
pip install requests
export ASTRO_API_KEY="你的密钥"
python astro_client.py  # 测试连通性
```

## 环境变量

- `ASTRO_API_KEY`（必填）：星盘大师开放 API 密钥。包内不内嵌明文密钥
  （一律为占位 \${ASTRO_API_KEY}），请使用创建密钥时保存的明文自行配置。

## 文件说明

| 文件 | 说明 |
|------|------|
| package.json | dsh 插件包声明（`dsh.bundle.patch` 指向 cordis.patch.yml） |
| cordis.patch.yml | Cordis 补丁：MCP 桥接配置（streamable-http 指向星盘大师 MCP） |
| index.js | dsh 插件入口（最小 apply，不注册额外工具） |
| SKILL.md | 技能描述（14 项功能指引 + 渲染模板） |
| config.json | API 调用配置（密钥占位 \${ASTRO_API_KEY}） |
| astro_client.py | 核心客户端库 |
| requirements.txt | Python 依赖（仅 requests） |
| README.md | 本说明文件 |

## 注意事项

- 密钥有效期至 2027-08-02 01:43:02，过期后请到 https://astro.jiuchongju.com 重新申请
- 如遇"算力接口不可用"提示，请联系管理员
- dsh 处于 0.2.x developer preview 快速迭代期，engines.dsh 已限定 `>=0.2.0 <0.3.0`
