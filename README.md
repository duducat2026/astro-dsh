# 星盘大师 Astro Master — DeepSeek Harness (dsh) Plugin

MCP-backed dsh plugin exposing 14 astrology capabilities (natal charts, horoscopes, compatibility…) via streamable-http.

- Install: `dsh plugin add duducat2026/astro-dsh`
- BYOK: set `ASTRO_API_KEY` (get one at https://astro.jiuchongju.com)
- Topics: dsh-plugin, deepseek-harness, mcp

## Contents
```
astro-dsh/
├── package.json       # dsh.bundle.patch contract
├── cordis.patch.yml   # MCP client (streamable-http)
├── index.js           # plugin entry
├── SKILL.md / config.json / astro_client.py / requirements.txt / README.md
```
## License
MIT
