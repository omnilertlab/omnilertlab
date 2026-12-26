<div align="center">

<img src="assets/logo.svg" alt="OmniLertLab" width="112" height="112">

# OmniLertLab

**Local-first security tools for people shipping AI agents.**

An independent software lab in London. We build small, focused, open-source
tools that check what your agents depend on — MCP configs, tool schemas,
rulefiles and supply chains — without uploading anything.

[![Website](https://img.shields.io/badge/omnilert.tech-0B0D12?style=flat-square)](https://omnilert.tech)
[![npm](https://img.shields.io/npm/v/@omnilertlab/mcp-doctor?style=flat-square&label=mcp-doctor&color=CB3837)](https://www.npmjs.com/package/@omnilertlab/mcp-doctor)
[![npm downloads](https://img.shields.io/npm/dw/@omnilertlab/mcp-doctor?style=flat-square&label=downloads%2Fweek&color=CB3837)](https://www.npmjs.com/package/@omnilertlab/mcp-doctor)
[![Glama](https://img.shields.io/badge/Glama-listed-8B7CFF?style=flat-square)](https://glama.ai/mcp/servers/omnilertlab/mcp-doctor)
[![Email](https://img.shields.io/badge/hi%40omnilert.tech-10B981?style=flat-square)](mailto:hi@omnilert.tech)

</div>

---

### ⚡ Try it in 10 seconds

```bash
npx @omnilertlab/mcp-doctor          # scan the MCP configs on this machine
npx @omnilertlab/mcp-doctor demo     # or watch it flag a deliberately bad config
```

Scans Claude, Cursor, VS Code and Windsurf MCP configs **locally** for leaked
keys, whole-disk filesystem access, shell servers, unpinned `npx -y` packages
and tool-poisoning signals, then scores the setup 0–100 with a fix for each
finding. No account, no token, no upload. macOS: `brew tap omnilertlab/tap && brew install mcp-doctor`.

### 🧰 Open-source projects

| Project | Why you'd use it |
|---|---|
| **[mcp-doctor](https://github.com/omnilertlab/mcp-doctor)** | Find leaked secrets, dangerous permissions and schema drift in your MCP configs before an agent does — CLI, MCP server and GitHub Action |
| **[agent-killcam](https://github.com/omnilertlab/agent-killcam)** | Watch one untrusted page hijack an agent chain (47 bytes leaked), then see the same payload blocked at 0 bytes — [live replay](https://omnilertlab.github.io/agent-killcam/) |
| **[rattle-by-example](https://github.com/omnilertlab/rattle-by-example)** | Learn Anthropic's verified language Rattle through small, labelled examples and a *Break the Proof* [playground](https://rattle.omnilert.tech) |
| **[cf-policy-guardian-lite](https://github.com/omnilertlab-products/cf-policy-guardian-lite)** | A deterministic allow/deny gate between an LLM's proposal and any real-world action, plus a D1 outbox — zero dependencies |
| **[mcp-lock](https://github.com/omnilertlab/mcp-lock)** | Pin SHA-256 hashes of MCP tool schemas in `mcp-lock.json` and fail CI when a server changes its tools without review (`npx @omnilertlab/mcp-lock`) |
| **[mcp-lock-action](https://github.com/omnilertlab/mcp-lock-action)** | One-line GitHub Action for the same drift gate: `uses: omnilertlab/mcp-lock-action@v1` |
| **[homebrew-tap](https://github.com/omnilertlab/homebrew-tap)** | `brew install mcp-doctor` |
| **[omnilert.tech](https://github.com/omnilertlab/omnilert.tech)** | The source of our website, built in the open (Next.js, Drizzle, MCP + OpenAPI surfaces for agents) |

### 🛠 Hosted tools & products

- **[MCP Trust Ledger](https://ledger.omnilert.tech)** — the public registry behind mcp-lock: pinned tool-schema hashes, conformance grades and a drift feed for public MCP servers
- **[mcp-doctor for Mac](https://mcp-doctor.omnilert.tech/#mac)** — a native menu-bar build of the same checks (frozen; the CLI is where development happens)
- **[mcp-doctor Verified](https://ledger.omnilert.tech/verified/mcp-doctor)** — a free, dated, revocable badge for MCP server authors
- **[Camber](https://camber.omnilert.tech)** — EU technical-baseline monitoring (CRA, accessibility and consent signals)
- **[Edge APIs](https://api.omnilert.tech)** — sanctions screening, domain trust and URL-to-Markdown over REST and remote MCP
- **[Apify Actors](https://apify.com/omnilertlab)** — hosted public-data and compliance checks

**Need a human review?** We run a fixed-scope [48-hour MCP Hardening Audit](https://buy.polar.sh/polar_cl_FZmpMQDlAI0CYwTdhcsEPQ91gsFkHx5bg6xue3DHrgd)
(£149) for one MCP server or agent config: prioritised findings and a PR-ready diff where the fix is clear.

### 🧱 Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Model Context Protocol](https://img.shields.io/badge/MCP-0B0D12?style=flat-square)

### 📬 Contact

[omnilert.tech](https://omnilert.tech) · [hi@omnilert.tech](mailto:hi@omnilert.tech) · London, UK

Found a false positive, or a check you wish existed? [Open an issue on mcp-doctor](https://github.com/omnilertlab/mcp-doctor/issues) — and if a tool saved you time, a ⭐ helps the next person find it.
