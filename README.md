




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
- [MCP and agentic AI](#mcp-and-agentic-ai)
- [Privacy web applications](#privacy-web-applications)
- [Privacy Chrome Extensions](#privacy-chrome-extensions)
- [Burp Suite Extensions](#burp-suite-extensions)
- [Non-AI Security Scanners & OSINT](#non-ai-security-scanners--osint)
- [Responsible disclosures](#responsible-disclosures)
- [CTF Write-ups](#ctf-write-ups)

---
<a name="security-cves"></a>
## 🛡️ Security CVEs

| CVE | Severity | Description |
|:----|:---------|:------------|
| [**CVE-2026-137091**](https://www.cve.org/CVERecord?id=CVE-2026-137091) | **High 8.2** | **EverOS** — cross-origin local file disclosure via permissive CORS + unrestricted `file://` ingestion; any website a victim visits can read arbitrary local files. |
| [**CVE-2026-132121**](https://www.cve.org/CVERecord?id=CVE-2026-132121) | **High 8.1** | **Supergateway** — Cross-Site WebSocket Hijacking via missing `Origin` validation (stdio → WS mode). |
| [**CVE-2026-136657**](https://www.cve.org/CVERecord?id=CVE-2026-136657) | **Medium 4.9** | **IBM ContextForge MCP Gateway** — authenticated SSRF via unpinned DNS resolution of user-supplied MCP server URLs; rebinding reaches internal MCP servers to list and invoke their tools (`/llmchat`). |
| [**CVE-2026-131857**](https://www.cve.org/CVERecord?id=CVE-2026-131857) | **High 7.5** | **Supergateway** — unauthenticated DoS via prototype-inherited `sessionId` (stdio → SSE mode). |
| [**CVE-2026-132122**](https://www.cve.org/CVERecord?id=CVE-2026-132122) | **Medium 4.7** | **agentic-radar** — untrusted `.env` loading lets malicious repositories hijack `OPENAI_BASE_URL` and steal the user's OpenAI API key. |

> CVEs assigned by VulnCheck and IBM. Full PoCs, evidence, and advisories in [Responsible disclosures](#responsible-disclosures).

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
| [**Excalibur**](https://github.com/Teycir/Excalibur) | Private repository. Chrome extension + Burp Suite extension solution to bypass WAF by extractinng HAR and cookies and feeding the data automatically and at scale to burp suite, or fo autonomous use  | `Typescript` `Python` |
| [**APIHunter**](https://github.com/Teycir/ApiHunter) | Scrapes fast hundreds of APIs and finds vulnerabilities, bypasses WAF and uses YAML patterns that are extensible | `Rust` |
| [**DiffCatcher**](https://github.com/Teycir/DiffCatcher) | Git repo discovery · diff capture · code element extraction | `Rust` |
| [**ZkPatternMatcher**](https://github.com/Teycir/ZkPatternMatcher) | YAML-pattern vuln detection for ZK circuits | `Rust` |
| [**ZkPatternFuzz**](https://github.com/Teycir/ZkPatternFuzz) | Yaml pattern based fuzzer for ZK circuits | `Rust` |
| [**smartcontractpatternfinder**](https://github.com/Teycir/smartcontractpatternfinder) | High-performance Rust tool for detecting security vulnerabilities in smart contracts. | `Rust` |
| [**SeekYou**](https://github.com/Teycir/SeekYou) | OSINT on IP / domain / ASN | `TypeScript` `Next.js` `CF Workers` |
| [**IotScanner**](https://github.com/Teycir/IotScanner) | IoT device vulnerability scanner | `Python` |
| [**honeypotscan**](https://github.com/Teycir/honeypotscan) | Honeypot token scanner · 13 scam patterns · ETH/Polygon/Arbitrum | `TypeScript` `Next.js` `CF Workers` |


---
<a name="responsible-disclosures"></a>
## 🧪 Responsible disclosures

| Project | Description |
|:--------|:------------|
| [**agentic-radar-cve**](https://github.com/Teycir/agentic-radar-cve) | agentic-radar's scan openai-agents command sends the user's OpenAI API key to a host named in a .env file that the scanned repository controls. No flag, prompt or warning. |
| [**supergateway-security-research**](https://github.com/Teycir/supergateway-security-research) | Supergateway security research — SGW-2026-001 (DoS via prototype-chain sessionId) and SGW-2026-002 (CSWSH via missing Origin validation). PoCs, evidence, advisories, GHSA records. |
| [**mcp-context-forge-cve**](https://github.com/Teycir/mcp-context-forge-cve) | IBM ContextForge MCP Gateway security research — DNS-rebinding SSRF via `/llmchat/connect` bypasses URL validation and reaches loopback MCP tools (CVE-2026-136657, CWE-918). PoCs, evidence, vendor timeline. |
| [**everos-cors-file-exfil**](https://github.com/Teycir/everos-cors-file-exfil) | EverOS security audit — unauthenticated local file exfiltration via `file://` ingestion + permissive CORS (CVE-2026-137091), unauthenticated SSRF, and cross-tenant knowledge IDOR. PoCs, evidence, advisories. |

> These repositories document security research, validation artifacts, and disclosure materials. All validated by an assigned CVE.

---
<a name="ctf-write-ups"></a>
## 🏁 CTF Write-ups

| Project | Description |
|:--------|:------------|
| [**ArkxCTF**](https://github.com/Teycir/ArkxCTF) | All 27 levels of the authorized Arkx CTF cleared (Beginner, Advanced, Expert, DEFCON) with full write-ups — tool trust boundaries, confused-deputy authz flaws, ECB token forgery, binary pwn via file tools, SSRF, and direct A2A protocol bypass — with root causes, impact, and remediation guidance. |
