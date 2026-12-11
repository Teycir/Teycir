




---

<div align="center">

## ⚡ Tech Stack

<img src="https://skillicons.dev/icons?i=rust,python,ts,java,solidity,bash&theme=dark&perline=6"/>
<br/>
<img src="https://skillicons.dev/icons?i=react,nextjs,cloudflare,docker,linux,github&theme=dark&perline=6"/>

</div>

---

## 📌 Contents

- [Security CVEs](#security-cves)
- [Responsible disclosures](#responsible-disclosures)
- [CTF Write-ups](#ctf-write-ups)
- [MCP and agentic AI](#mcp-and-agentic-ai)
- [Privacy web applications](#privacy-web-applications)
- [Privacy Chrome Extensions](#privacy-chrome-extensions)
- [Burp Suite Extensions](#burp-suite-extensions)
- [Non-AI Security Scanners & OSINT](#non-ai-security-scanners--osint)

---
<a name="security-cves"></a>
## 🛡️ Security CVEs

| CVE | Vendor | Severity | Description |
|:----|:-------|:---------|:------------|
| [**CVE-2026-147579**](https://www.cve.org/CVERecord?id=CVE-2026-147579) | ByteDance | **Critical 9.3** | **agent-infra/sandbox** — nginx API-key gateway auth bypass via `$request_uri` query-string suffix (`?x=.json`); unauthenticated file download via `/v1/file/download` and container-root RCE via `/v1/shell/ws` + passwordless `sudo` (CVSS 3.1: 9.8). |
| [**CVE-2026-145359**](https://www.cve.org/CVERecord?id=CVE-2026-145359) | mcpjungle | **Critical 9.2** | **MCPJungle** — unauthenticated `POST /init` hands out the admin token or disables auth, then lets attackers register STDIO MCP servers for remote code execution. |
| [**CVE-2026-145360**](https://www.cve.org/CVERecord?id=CVE-2026-145360) | epiral | **Critical 9.1** | **bb-browser** — Hub Mode registers its browser clip without auth; `eval`, `cookies`, and `file://` open run in logged-in tabs, stealing HttpOnly cookies and reading local files. |
| [**CVE-2026-131857**](https://www.cve.org/CVERecord?id=CVE-2026-131857) | supercorp-ai | **High 8.7** | **Supergateway** — unauthenticated DoS via prototype-inherited `sessionId` (stdio → SSE mode). |
| [**CVE-2026-132121**](https://www.cve.org/CVERecord?id=CVE-2026-132121) | supercorp-ai | **High 8.6** | **Supergateway** — Cross-Site WebSocket Hijacking via missing `Origin` validation (stdio → WS mode). |
| [**CVE-2026-145358**](https://www.cve.org/CVERecord?id=CVE-2026-145358) | zcaceres | **High 7.1** | **markdownify-mcp** — unbounded URL fetch with no timeout; prompt-injected agents exhaust memory or hang the server. |
| [**CVE-2026-137091**](https://www.cve.org/CVERecord?id=CVE-2026-137091) | EverMind AI | **High 7.1** | **EverOS** — cross-origin local file disclosure via permissive CORS + unrestricted `file://` ingestion; any website a victim visits can read arbitrary local files. |
| [**CVE-2026-145355**](https://www.cve.org/CVERecord?id=CVE-2026-145355) | Turso | **Medium 6.9** | **Turso AgentFS** — NFSv3 `LOOKUP` path traversal escapes the overlay base directory; unauthenticated clients read host files and the AgentFS database. |
| [**CVE-2026-145357**](https://www.cve.org/CVERecord?id=CVE-2026-145357) | Metorial | **Medium 6.3** | **Metorial Platform** — OAuth token refresh and redirects skip tenant allowlists, leaking refresh tokens, auth codes, and client secrets. |
| [**CVE-2026-132122**](https://www.cve.org/CVERecord?id=CVE-2026-132122) | splx-ai | **Medium 5.7** | **agentic-radar** — untrusted `.env` loading lets malicious repositories hijack `OPENAI_BASE_URL` and steal the user's OpenAI API key. |
| [**CVE-2026-145356**](https://www.cve.org/CVERecord?id=CVE-2026-145356) | open-multi-agent | **Medium 5.7** | **open-multi-agent** — `.agent-workspace` committed as a symlink to `/` escapes the sandbox; prompt injection reads `.env`, SSH keys, and cloud credentials. |
| [**CVE-2026-136657**](https://www.cve.org/CVERecord?id=CVE-2026-136657) | IBM | **Medium 4.9** | **IBM ContextForge MCP Gateway** — authenticated SSRF via unpinned DNS resolution of user-supplied MCP server URLs; rebinding reaches internal MCP servers to list and invoke their tools (`/llmchat`). |

> CVEs assigned by VulnCheck and IBM. Scores are CVSS 4.0 base scores; the IBM entry is CVSS 3.1 because IBM published no v4 score. Full PoCs, evidence, and advisories in [Responsible disclosures](#responsible-disclosures).

---
<a name="responsible-disclosures"></a>
## 🧪 Responsible disclosures

| Project | Description |
|:--------|:------------|
| [**agent-infra-sandbox-auth-bypass**](https://github.com/Teycir/agent-infra-sandbox-auth-bypass) | agent-infra/sandbox nginx API-key gateway auth bypass via `$request_uri` query-string suffix (`?x=.json`); unauthenticated file download via `/v1/file/download` and container-root RCE via `/v1/shell/ws` + passwordless `sudo` (CVE-2026-147579, CWE-288). PoCs, evidence, vendor timeline. |
| [**agentic-radar-cve**](https://github.com/Teycir/agentic-radar-cve) | agentic-radar's scan openai-agents command sends the user's OpenAI API key to a host named in a .env file that the scanned repository controls. No flag, prompt or warning. |
| [**supergateway-security-research**](https://github.com/Teycir/supergateway-security-research) | Supergateway security research — SGW-2026-001 (DoS via prototype-chain sessionId) and SGW-2026-002 (CSWSH via missing Origin validation). PoCs, evidence, advisories, GHSA records. |
| [**mcp-context-forge-cve**](https://github.com/Teycir/mcp-context-forge-cve) | IBM ContextForge MCP Gateway security research — DNS-rebinding SSRF via `/llmchat/connect` bypasses URL validation and reaches loopback MCP tools (CVE-2026-136657, CWE-918). PoCs, evidence, vendor timeline. |
| [**everos-cors-file-exfil**](https://github.com/Teycir/everos-cors-file-exfil) | EverOS security audit — unauthenticated local file exfiltration via `file://` ingestion + permissive CORS (CVE-2026-137091), unauthenticated SSRF, and cross-tenant knowledge IDOR. PoCs, evidence, advisories. |
| [**mcpjungle-init-rce**](https://github.com/Teycir/mcpjungle-init-rce) | MCPJungle security research — unauthenticated `POST /init` yields the admin token (or disables auth) and registers STDIO MCP servers for RCE (CVE-2026-145359). PoCs, evidence, vendor timeline. |
| [**bb-browser-hub-rce-cve-ready**](https://github.com/Teycir/bb-browser-hub-rce-cve-ready) | bb-browser security research — Hub Mode browser clip is unauthenticated; `eval`, `cookies`, and `file://` open run in logged-in tabs (CVE-2026-145360). PoCs, evidence. |
| [**markdownify-mcp-repo-ssrf**](https://github.com/Teycir/markdownify-mcp-repo-ssrf) | markdownify-mcp security research — unbounded `safeFetch()` body buffering with no timeout enables memory exhaustion and hangs via prompt-injected tool calls (CVE-2026-145358). |
| [**agentfs-cve**](https://github.com/Teycir/agentfs-cve) | Turso AgentFS security research — NFSv3 `LOOKUP` path traversal escapes the overlay base directory and exposes host files (CVE-2026-145355, CWE-22). PoCs, evidence. |
| [**memorial-cve**](https://github.com/Teycir/memorial-cve) | Metorial Platform security research — MCP runtime OAuth client skips tenant egress allowlists on token refresh and redirects, leaking secrets (CVE-2026-145357). |
| [**open-multi-agent-sandbox-escape**](https://github.com/Teycir/open-multi-agent-sandbox-escape) | open-multi-agent security research — symlinked `.agent-workspace` root escapes `resolvePathWithinCwd`, exposing host files to prompt-injected reads (CVE-2026-145356). |

> These repositories document security research, validation artifacts, and disclosure materials. Each entry has an assigned CVE identifier. Technical evidence, proof-of-concept material, disclosure status, and remediation details are documented in the corresponding research repository.

---
<a name="ctf-write-ups"></a>
## 🏁 CTF Write-ups

| Project | Description |
|:--------|:------------|
| [**ArkxCTF**](https://github.com/Teycir/ArkxCTF) | All 27 levels of the authorized Arkx CTF cleared (Beginner, Advanced, Expert, DEFCON) with full write-ups — tool trust boundaries, confused-deputy authz flaws, ECB token forgery, binary pwn via file tools, SSRF, and direct A2A protocol bypass — with root causes, impact, and remediation guidance. |

---

## 🤖 MCP and agentic AI
<a name="mcp-agentic-ai"></a>
| Project | Description | Tech |
|:--------|:------------|:-----|
| [**ArxivExplorer**](https://github.com/Teycir/ArxivExplorer) | AI-enhanced semantic search engine for arXiv research papers. | `TypeScript` `Next.js` `CF Workers` |
| [**McPwn**](https://github.com/Teycir/Mcpwn) | Automated MCP server security scanner · RCE · path traversal · prompt injection · protocol fuzzing · semantic detection · SARIF output | `Python` |
| [**SkillsGuard**](https://github.com/Teycir/SkillsGuard) | Automated SKILLS static security scanner· API. CLI. MCP . SKILL . SARIF output | `TypeScript` |
| [**Butler**](https://github.com/Teycir/Butler) | LangGraph powered persistent coordination and memory layer for AI coding agents. | `Typescript` |
| [**Checkapis**](https://github.com/Teycir/checkapis) | Checks LLM API validity and status in batches then reports | `TypeScript` `Next.js` `CF Workers` |
| [**Gist**](https://github.com/Teycir/Gist) | AI-enhanced summary engine for SERP. | `TypeScript`|
| [**AgentSec**](https://github.com/Teycir/AgentSec) | Lightweight, local-first security testing command-line tool (CLI) built in Rust that scans LLM wrappers, RAG databases, and autonomous AI agents for OWASP Top 10 vulnerabilities. | `Rust`|
| [**AgenticSecurityArsenal**](https://github.com/Teycir/AgenticSecurityArsenal) | A modular security assessment knowledge base and safe testing scaffold for LLM applications, AI agents, MCP servers, tool integrations, RAG systems, and A2A workflows. | `Python`|
| [**Assumptions**](https://github.com/Teycir/Assumptions) | A SKILL that turns a code diff into an evidence-backed ledger of hidden assumptions, failure modes, and falsification tests. | `Typescript`|
| [**AIJailbreaksRanking**](https://github.com/Teycir/AIJailbreaksRanking) | Evidence-graded ranking of LLM jailbreak techniques, with evaluator discipline and documented failures. | `Typescript`|

> This and a suite of MCP servers turning best-in-class security tools into AI-callable primitives — scan, instrument, and audit from any MCP-compatible client.


---
<a name="privacy-web-applications"></a>
## 🌐 Privacy web applications

| Project | Description | Tech |
|:--------|:------------|:-----|
| [**Timeseal** ](https://github.com/Teycir/Timeseal) | Time-locked encryption vault · Dead Man's Switch · AES-256 split-key | `TypeScript` `Next.js` `CF Workers` |
| [**Sanctum** ](https://github.com/Teycir/Sanctum) | Zero-trust vault · XChaCha20-Poly1305 · Argon2id · Plausible deniability | `TypeScript` `Next.js` `CF Workers` |
| [**Ghostreceipt**](https://github.com/Teycir/Ghostreceipt) | ZK payment proofs · PII redaction · Multi-chain consensus oracle | `TypeScript` `Next.js` `CF Workers` |
| [**GhostChat**](https://github.com/Teycir/GhostChat) | True P2P encrypted chat · WebRTC · serverless · self-destructing | `TypeScript` `Next.js` `CF Workers` |
| [**TrustCircle**](https://github.com/Teycir/TrustCircle) | File timestamping vault on IPFS | `TypeScript` `Next.js` `CF Workers` |

---
<a name="privacy-chrome-extensions"></a>
## 🔌 Privacy Chrome Extensions

| Project | Description | Tech |
|:--------|:------------|:-----|
| [**Sanitizit**](https://github.com/Teycir/Sanitizit) | Auto-redact PII before sharing with AI assistants | `TypeScript` |
| [**ScrambleText**](https://github.com/Teycir/ScrambleText) | Homoglyph transforms to evade AI/moderation systems | `TypeScript` |
| [**LibreWolfTorRouting**](https://github.com/Teycir/LibreWolfTorRouting) | One-click Tor routing for LibreWolf | `TypeScript` |

---
<a name="burp-suite-extensions"></a>
## 🛠️ Burp Suite Extensions

| Project | Description | Tech |
|:--------|:------------|:-----|
| [**BurpAPISecuritySuite**](https://github.com/Teycir/BurpAPISecuritySuite) | 15 attack types · 108+ payloads · BOLA/IDOR detection · AI integration · OWASP API Top 10 | `Python` |
| [**BurpWpsScan**](https://github.com/Teycir/BurpWpsScan) | WordPress deep scanning extension | `Python` |
| [**BurpCopyIssues**](https://github.com/Teycir/BurpCopyIssues) | Easy issue copy extension | `Python` |
| [**BurpComplianceScanner**](https://github.com/Teycir/BurpComplianceScanner) | Compliance and regulatory scan automation | `Python` |


---
<a name="non-ai-security-scanners--osint"></a>
## 🔍 Non AI Security Scanners & OSINT

| Project | Description | Tech |
|:--------|:------------|:-----|
| [**APIHunter**](https://github.com/Teycir/ApiHunter) | Scrapes fast hundreds of APIs and finds vulnerabilities, bypasses WAF and uses YAML patterns that are extensible | `Rust` |
| [**DiffCatcher**](https://github.com/Teycir/DiffCatcher) | Git repo discovery · diff capture · code element extraction | `Rust` |
| [**ZkPatternMatcher**](https://github.com/Teycir/ZkPatternMatcher) | YAML-pattern vuln detection for ZK circuits | `Rust` |
| [**ZkPatternFuzz**](https://github.com/Teycir/ZkPatternFuzz) | Yaml pattern based fuzzer for ZK circuits | `Rust` |
| [**smartcontractpatternfinder**](https://github.com/Teycir/smartcontractpatternfinder) | High-performance Rust tool for detecting security vulnerabilities in smart contracts. | `Rust` |
| [**SeekYou**](https://github.com/Teycir/SeekYou) | OSINT on IP / domain / ASN | `TypeScript` `Next.js` `CF Workers` |
| [**IotScanner**](https://github.com/Teycir/IotScanner) | IoT device vulnerability scanner | `Python` |
| [**honeypotscan**](https://github.com/Teycir/honeypotscan) | Honeypot token scanner · 13 scam patterns · ETH/Polygon/Arbitrum | `TypeScript` `Next.js` `CF Workers` |
