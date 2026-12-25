<div align="center">

<img src="assets/logo.svg" alt="OmniLertLab" width="128" height="128">

# OmniLertLab

**Security & compliance tooling for AI agents — and the APIs they call.**

Scan MCP configs for leaked secrets · Pin tool schemas against drift<br>
Check supply chains against actively exploited vulnerabilities

[![Website](https://img.shields.io/badge/omnilert.tech-0B0D12?style=flat-square)](https://omnilert.tech)
[![mcp-doctor](https://img.shields.io/badge/mcp--doctor-10B981?style=flat-square)](https://mcp-doctor.omnilert.tech)
[![Learn Rattle](https://img.shields.io/badge/Learn_Rattle-F59E0B?style=flat-square)](https://rattle.omnilert.tech)
[![Glama](https://img.shields.io/badge/Glama-8B7CFF?style=flat-square)](https://glama.ai/mcp/servers/omnilertlab/mcp-doctor)
[![npm](https://img.shields.io/npm/v/@omnilertlab/mcp-doctor?style=flat-square&label=npm&color=CB3837)](https://www.npmjs.com/package/@omnilertlab/mcp-doctor)
[![npm downloads](https://img.shields.io/npm/dw/@omnilertlab/mcp-doctor?style=flat-square&label=downloads%2Fweek&color=CB3837)](https://www.npmjs.com/package/@omnilertlab/mcp-doctor)
[![mcp-doctor Verified](https://ledger-api.omnilert.tech/v1/badge/verified/mcp-doctor.svg)](https://ledger.omnilert.tech/verified/mcp-doctor)

</div>

---

### Try it in 10 seconds

```bash
npx @omnilertlab/mcp-doctor
# or, on macOS:
brew tap omnilertlab/tap && brew install mcp-doctor
```

No account, no card, no upload — it scans the MCP configs already on your
machine (Claude, Cursor, VS Code, Windsurf) locally and scores them 0–100.
Prefer no terminal? [mcp-doctor for Mac](https://mcp-doctor.omnilert.tech)
is a free download with the same verdict in your menu bar.

**Shipping an MCP server?** Get the free
[mcp-doctor Verified](https://ledger.omnilert.tech/verified/mcp-doctor) badge —
a dated, revocable audit of your install snippet and tool surface against a
public pass bar. Our own record: **100, zero findings**.

### 48h MCP Hardening Audit — £149

Shipping an MCP server or agent config? OmniLertLab offers a fixed-scope
human review of **one MCP server/config** for a one-time **£149**
($189 at checkout depending on presentment currency): manual auth/transport/
tool-permission/secret-handling review, prioritised findings, and a PR-ready
diff where the fix is unambiguous — within 48 hours of receiving access
details. mcp-doctor itself is downloaded ~800×/week on npm and stays free.

**[Book the 48h MCP Hardening Audit — £149](https://buy.polar.sh/polar_cl_FZmpMQDlAI0CYwTdhcsEPQ91gsFkHx5bg6xue3DHrgd)**

### Featured

| Project | What it does | |
|---|---|---|
| **[mcp-doctor](https://github.com/omnilertlab/mcp-doctor)** | Security scanner for MCP configs in Claude, Cursor, VS Code & Windsurf — secrets, dangerous permissions, tool poisoning, schema drift, 0–100 score, autofix | [Site](https://mcp-doctor.omnilert.tech) · [Glama](https://glama.ai/mcp/servers/omnilertlab/mcp-doctor) · [Verified](https://ledger.omnilert.tech/verified/mcp-doctor) |
| **[agent-killcam](https://github.com/omnilertlab/agent-killcam)** | Replays how untrusted inputs hijack MCP configs and agent rulefiles — 47 bytes leaked, then the same payload blocked at 0 bytes. Synthetic honeypot replay, client-side, nothing uploaded | [Live killcam](https://omnilertlab.github.io/agent-killcam/) |
| **[mcp-doctor-mac](https://github.com/omnilertlab/mcp-doctor-mac)** | Native macOS menu-bar guard for MCP configs — leaked secrets, dangerous tools, schema drift. Free + Pro $19 once, 14-day trial | [Site](https://mcp-doctor.omnilert.tech) |
| **[rattle-by-example](https://github.com/omnilertlab/rattle-by-example)** | Learn Anthropic's **Rattle** by example — contracts, specs & proofs, with the interactive *Break the Proof* playground | [Playground](https://rattle.omnilert.tech/#play) |
| **[mcp-lock](https://github.com/omnilertlab/mcp-lock)** | Pin MCP tool schemas with SHA-256 hashes; fail CI on unreviewed drift | [Trust Ledger](https://ledger.omnilert.tech) |
| **[mcp-lock-action](https://github.com/omnilertlab/mcp-lock-action)** | GitHub Action that fails CI when pinned MCP tool schemas drift | [Trust Ledger](https://ledger.omnilert.tech) |
| **[camber-cra-guard](https://github.com/omnilertlab/camber-cra-guard)** | CycloneDX SBOM + CISA KEV / ENISA EUVD check for EU CRA Article 14 triage | [Camber](https://camber.omnilert.tech) |
| **[edge-api-mcp-kits](https://github.com/omnilertlab/edge-api-mcp-kits)** | MCP configs, n8n/Make templates & SDK quickstarts for OmniLertLab Edge APIs | [Edge APIs](https://api.omnilert.tech) |
| **[apify-data-workflows](https://github.com/omnilertlab/apify-data-workflows)** | Ready-to-run n8n workflows & MCP configs for public-data Actors | [omnilert.tech](https://omnilert.tech) |
| **[homebrew-tap](https://github.com/omnilertlab/homebrew-tap)** | Homebrew tap for OmniLertLab tools (`brew install mcp-doctor`) | [mcp-doctor](https://mcp-doctor.omnilert.tech) |

### What we build

- **Agent security** — leaked secrets, dangerous tools and poisoned descriptions, caught *before* your agent runs them
- **Schema integrity** — lockfiles and CI gates, so tool surfaces can't change silently under your prompts
- **Compliance baselines** — SBOMs and exploited-vulnerability watch for EU CRA / EAA / AI Act readiness
- **Developer education** — honest, example-first guides to new languages and protocols

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Model Context Protocol](https://img.shields.io/badge/Model_Context_Protocol-0B0D12?style=flat-square)
![AI Agents](https://img.shields.io/badge/AI_Agents-10B981?style=flat-square)

**[omnilert.tech](https://omnilert.tech)** · **[mcp-doctor](https://mcp-doctor.omnilert.tech)** · **[Learn Rattle](https://rattle.omnilert.tech)**

*If a project saved your config, [a star on mcp-doctor](https://github.com/omnilertlab/mcp-doctor) genuinely helps.* ⭐

</div>
