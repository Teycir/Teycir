




---

<div align="center">

## ⚡ Tech Stack

<img src="https://skillicons.dev/icons?i=rust,python,ts,java,cs,solidity,bash&theme=dark&perline=7"/>
<br/>
<img src="https://skillicons.dev/icons?i=dotnet,react,nextjs,cloudflare,docker,linux,github&theme=dark&perline=7"/>

</div>

---

## 📌 Contents

- [Security CVEs](#security-cves)
- [Responsible disclosures](#responsible-disclosures)
- [CTF Write-ups](#ctf-write-ups)
- [AI security tooling](#ai-security-tooling)
- [API security tooling](#api-security-tooling)
- [Cryptography tooling](#cryptography-tooling)

---
<a name="security-cves"></a>
## 🛡️ Security CVEs

| CVE | Vendor | Severity | Description |
|:----|:-------|:---------|:------------|
| [**CVE-2026-155815**](https://www.cve.org/CVERecord?id=CVE-2026-155815)<br>[exploit repo](https://github.com/Teycir/mcp-python-interpreter-cve) | yzfly | **Critical 9.8** | **mcp-python-interpreter** — streamable-http/sse transports bind to `0.0.0.0:8000` with no authentication and expose `run_python_code`, which passes caller input to `eval()`/`exec()` with full builtins; default Dockerfile ships the HTTP transport with DNS-rebinding protection disabled (CVSS 3.1: 9.8). |
| [**CVE-2026-147579**](https://www.cve.org/CVERecord?id=CVE-2026-147579)<br>[exploit repo](https://github.com/Teycir/agent-infra-sandbox-auth-bypass) | ByteDance | **Critical 9.3** | **agent-infra/sandbox** — nginx API-key gateway auth bypass via `$request_uri` query-string suffix (`?x=.json`); unauthenticated file download via `/v1/file/download` and container-root RCE via `/v1/shell/ws` + passwordless `sudo` (CVSS 3.1: 9.8). |
| [**CVE-2026-82270**](https://www.cve.org/CVERecord?id=CVE-2026-82270)<br>[exploit repo](https://github.com/Teycir/portkey-gateway-cve) | Portkey | **Critical 9.3** | **Portkey AI Gateway** — unauthenticated SSRF via `/v1/proxy/*` route registered without `requestValidator`; `x-portkey-custom-host` header reaches `ProviderContext.getFullURL`, making the gateway issue requests to arbitrary internal hosts and return upstream bodies (CVSS 3.1: 9.3). |
| [**CVE-2026-145359**](https://www.cve.org/CVERecord?id=CVE-2026-145359)<br>[exploit repo](https://github.com/Teycir/mcpjungle-init-rce) | mcpjungle | **Critical 9.2** | **MCPJungle** — unauthenticated `POST /init` hands out the admin token or disables auth, then lets attackers register STDIO MCP servers for remote code execution. |
| [**CVE-2026-145360**](https://www.cve.org/CVERecord?id=CVE-2026-145360)<br>[exploit repo](https://github.com/Teycir/bb-browser-hub-rce-cve-ready) | epiral | **Critical 9.1** | **bb-browser** — Hub Mode registers its browser clip without auth; `eval`, `cookies`, and `file://` open run in logged-in tabs, stealing HttpOnly cookies and reading local files. |
| [**CVE-2026-131857**](https://www.cve.org/CVERecord?id=CVE-2026-131857)<br>[exploit repo](https://github.com/Teycir/supergateway-security-research) | supercorp-ai | **High 8.7** | **Supergateway** — unauthenticated DoS via prototype-inherited `sessionId` (stdio → SSE mode). |
| [**CVE-2026-132121**](https://www.cve.org/CVERecord?id=CVE-2026-132121)<br>[exploit repo](https://github.com/Teycir/supergateway-security-research) | supercorp-ai | **High 8.6** | **Supergateway** — Cross-Site WebSocket Hijacking via missing `Origin` validation (stdio → WS mode). |
| [**CVE-2026-155816**](https://www.cve.org/CVERecord?id=CVE-2026-155816)<br>[exploit repo](https://github.com/Teycir/cli-mcp-server-jail-escape-cve-ready) | MladenSU | **High 8.2** | **cli-mcp-server** — `ALLOWED_DIR` path confinement bypass via directory-prefix comparison (`startswith` without a path-separator boundary); prompt-injected MCP clients can read sibling directories through default allowlisted commands. |
| [**CVE-2026-155919**](https://www.cve.org/CVERecord?id=CVE-2026-155919)<br>[exploit repo](https://github.com/Teycir/lightpanda-cve) | lightpanda-io | **High 7.1** | **Lightpanda headless browser** — WebCodecs `AudioData` integer overflow in length validation → out-of-bounds read → remote process/server DoS via a single untrusted page. |
| [**CVE-2026-145358**](https://www.cve.org/CVERecord?id=CVE-2026-145358)<br>[exploit repo](https://github.com/Teycir/markdownify-mcp-repo-ssrf) | zcaceres | **High 7.1** | **markdownify-mcp** — unbounded URL fetch with no timeout; prompt-injected agents exhaust memory or hang the server. |
| [**CVE-2026-137091**](https://www.cve.org/CVERecord?id=CVE-2026-137091)<br>[exploit repo](https://github.com/Teycir/everos-cors-file-exfil) | EverMind AI | **High 7.1** | **EverOS** — cross-origin local file disclosure via permissive CORS + unrestricted `file://` ingestion; any website a victim visits can read arbitrary local files. |
| [**CVE-2026-145355**](https://www.cve.org/CVERecord?id=CVE-2026-145355)<br>[exploit repo](https://github.com/Teycir/agentfs-cve) | Turso | **Medium 6.9** | **Turso AgentFS** — NFSv3 `LOOKUP` path traversal escapes the overlay base directory; unauthenticated clients read host files and the AgentFS database. |
| [**CVE-2026-145357**](https://www.cve.org/CVERecord?id=CVE-2026-145357)<br>[exploit repo](https://github.com/Teycir/memorial-cve) | Metorial | **Medium 6.3** | **Metorial Platform** — OAuth token refresh and redirects skip tenant allowlists, leaking refresh tokens, auth codes, and client secrets. |
| [**CVE-2026-132122**](https://www.cve.org/CVERecord?id=CVE-2026-132122)<br>[exploit repo](https://github.com/Teycir/agentic-radar-cve) | splx-ai | **Medium 5.7** | **agentic-radar** — untrusted `.env` loading lets malicious repositories hijack `OPENAI_BASE_URL` and steal the user's OpenAI API key. |
| [**CVE-2026-145356**](https://www.cve.org/CVERecord?id=CVE-2026-145356)<br>[exploit repo](https://github.com/Teycir/open-multi-agent-sandbox-escape) | open-multi-agent | **Medium 5.7** | **open-multi-agent** — `.agent-workspace` committed as a symlink to `/` escapes the sandbox; prompt injection reads `.env`, SSH keys, and cloud credentials. |
| [**CVE-2026-136657**](https://www.cve.org/CVERecord?id=CVE-2026-136657)<br>[exploit repo](https://github.com/Teycir/mcp-context-forge-cve) | IBM | **Medium 4.9** | **IBM ContextForge MCP Gateway** — authenticated SSRF via unpinned DNS resolution of user-supplied MCP server URLs; rebinding reaches internal MCP servers to list and invoke their tools (`/llmchat`). |

> CVEs assigned by VulnCheck and IBM. Scores are CVSS 4.0 base scores; the IBM entry is CVSS 3.1 because IBM published no v4 score. Full PoCs, evidence, and advisories in [Responsible disclosures](#responsible-disclosures).

---
<a name="responsible-disclosures"></a>
## 🧪 Responsible disclosures

| Project | Description |
|:--------|:------------|
| [**mcp-python-interpreter-cve**](https://github.com/Teycir/mcp-python-interpreter-cve) | mcp-python-interpreter security research — unauthenticated RCE via streamable-http/sse transports bound to `0.0.0.0:8000`; `run_python_code` runs caller Python via `eval()`/`exec()` with full builtins and no sandbox (CVE-2026-155815, CWE-306). PoCs, evidence, vendor timeline. |
| [**agent-infra-sandbox-auth-bypass**](https://github.com/Teycir/agent-infra-sandbox-auth-bypass) | agent-infra/sandbox nginx API-key gateway auth bypass via `$request_uri` query-string suffix (`?x=.json`); unauthenticated file download via `/v1/file/download` and container-root RCE via `/v1/shell/ws` + passwordless `sudo` (CVE-2026-147579, CWE-288). PoCs, evidence, vendor timeline. |
| [**mcpjungle-init-rce**](https://github.com/Teycir/mcpjungle-init-rce) | MCPJungle security research — unauthenticated `POST /init` yields the admin token (or disables auth) and registers STDIO MCP servers for RCE (CVE-2026-145359). PoCs, evidence, vendor timeline. |
| [**bb-browser-hub-rce-cve-ready**](https://github.com/Teycir/bb-browser-hub-rce-cve-ready) | bb-browser security research — Hub Mode browser clip is unauthenticated; `eval`, `cookies`, and `file://` open run in logged-in tabs (CVE-2026-145360). PoCs, evidence. |
| [**supergateway-security-research**](https://github.com/Teycir/supergateway-security-research) | Supergateway security research — SGW-2026-001 (DoS via prototype-chain sessionId) and SGW-2026-002 (CSWSH via missing Origin validation). PoCs, evidence, advisories, GHSA records. |
| [**cli-mcp-server-jail-escape-cve-ready**](https://github.com/Teycir/cli-mcp-server-jail-escape-cve-ready) | cli-mcp-server security research — `ALLOWED_DIR` prefix-containment bypass lets prompt-injected MCP clients read sibling directories via default allowlisted commands (CVE-2026-155816, CWE-22). PoCs, evidence, vendor timeline. |
| [**lightpanda-cve**](https://github.com/Teycir/lightpanda-cve) | Lightpanda `AudioData` integer overflow → OOB read → remote DoS (CVE-2026-155919, CWE-190/CWE-125). PoCs, deterministic fault model, patch, regression test, vendor timeline via VulnCheck CNA. |
| [**markdownify-mcp-repo-ssrf**](https://github.com/Teycir/markdownify-mcp-repo-ssrf) | markdownify-mcp security research — unbounded `safeFetch()` body buffering with no timeout enables memory exhaustion and hangs via prompt-injected tool calls (CVE-2026-145358). |
| [**everos-cors-file-exfil**](https://github.com/Teycir/everos-cors-file-exfil) | EverOS security audit — unauthenticated local file exfiltration via `file://` ingestion + permissive CORS (CVE-2026-137091), unauthenticated SSRF, and cross-tenant knowledge IDOR. PoCs, evidence, advisories. |
| [**agentfs-cve**](https://github.com/Teycir/agentfs-cve) | Turso AgentFS security research — NFSv3 `LOOKUP` path traversal escapes the overlay base directory and exposes host files (CVE-2026-145355, CWE-22). PoCs, evidence. |
| [**memorial-cve**](https://github.com/Teycir/memorial-cve) | Metorial Platform security research — MCP runtime OAuth client skips tenant egress allowlists on token refresh and redirects, leaking secrets (CVE-2026-145357). |
| [**agentic-radar-cve**](https://github.com/Teycir/agentic-radar-cve) | agentic-radar's scan openai-agents command sends the user's OpenAI API key to a host named in a .env file that the scanned repository controls. No flag, prompt or warning. |
| [**open-multi-agent-sandbox-escape**](https://github.com/Teycir/open-multi-agent-sandbox-escape) | open-multi-agent security research — symlinked `.agent-workspace` root escapes `resolvePathWithinCwd`, exposing host files to prompt-injected reads (CVE-2026-145356). |
| [**mcp-context-forge-cve**](https://github.com/Teycir/mcp-context-forge-cve) | IBM ContextForge MCP Gateway security research — DNS-rebinding SSRF via `/llmchat/connect` bypasses URL validation and reaches loopback MCP tools (CVE-2026-136657, CWE-918). PoCs, evidence, vendor timeline. |
| [**portkey-gateway-cve**](https://github.com/Teycir/portkey-gateway-cve) | Portkey AI Gateway security research — unauthenticated SSRF via `/v1/proxy/*` route missing `requestValidator`; `x-portkey-custom-host` drives requests to arbitrary internal hosts (PTK-SSRF-01, CVE-2026-82270, CWE-918). PoCs, evidence. |
| [**hyper-mcp-path-traversal-cve**](https://github.com/Teycir/hyper-mcp-path-traversal-cve) | hyper-mcp security research — path traversal in HTTP/S3 plugin cache construction yields arbitrary file write and code execution (HMCP-2026-01, CWE-22, CVSS 8.8). PoCs, evidence; VulnCheck submitted. |
| [**mem0-tenant-isolation**](https://github.com/Teycir/mem0-tenant-isolation) | mem0 security research — broken tenant isolation in the self-hosted REST API: any authenticated key enumerates all tenants and reads/overwrites/deletes their memories via `?user_id=` (MEM0-2026-01, CWE-639/CWE-284, CVSS 8.8). PoCs, evidence, GHSA-62c5-2wrq-ffpv. |
| [**metagpt-cve**](https://github.com/Teycir/metagpt-cve) | MetaGPT security research — four findings: ADB command injection via `AndroidExtEnv.user_input` (MGPT-01), `pyreverse` command injection via repo path (MGPT-02), Mermaid `mmdc` output-path injection (MGPT-03), InvoiceOCR Zip Slip arbitrary file write (MGPT-04). PoCs, end-to-end proofs. |
| [**skyvern-cve**](https://github.com/Teycir/skyvern-cve) | Skyvern security research — `skyvern browser serve` binds a Chrome CDP proxy to `0.0.0.0:9222` with auth off by default, giving network peers full browser control (SKY-CDP-01, CVSS 8.3). PoCs, evidence; GHSA triage + VulnCheck. |
| [**serena-local-privesc-cve-ready**](https://github.com/Teycir/serena-local-privesc-cve-ready) | serena security research — local privilege escalation chain: unauthenticated dashboard leaks `auth_secret` → project-server shell → client-side pickle RCE. PoCs, evidence; VulnCheck filed. |
| [**mcphub-desktop-cve**](https://github.com/Teycir/mcphub-desktop-cve) | MCPHub Desktop security research — public Tauri updater signing key (proven) and unauthenticated HTTP/MCP gateway when exposed (MC-2026-01/02). Evidence package; VulnCheck submitted. |
| [**lmdeploy-ipc-cve**](https://github.com/Teycir/lmdeploy-ipc-cve) | InternLM LMDeploy security research — unauthenticated RCE via `POST /update_weights_from_ipc`: request-controlled ZMQ peer + checkpoint-engine pickle deserialization (LMD-IPC-01). Live repro on 0.18.0; PoCs, evidence. |
| [**localai-cve**](https://github.com/Teycir/localai-cve) | LocalAI security research — v5.2.0 SSRF/local file copy via `/models/import` `download_files[].uri` (LAI-SSRF-01) and MCP stdio command execution. Separate submissions; PoCs, evidence. |
| [**boxlite-mcp-cve**](https://github.com/Teycir/boxlite-mcp-cve) | boxlite-mcp security research — MCP sandbox escape: host file read/write, host path mount, and cross-tenant box control via unconfined host-side path arguments. PoCs, evidence; VulnCheck submitted. |
| [**dify-cve**](https://github.com/Teycir/dify-cve) | dify security research — shipped default inner-API keys authenticate all `/inner/api` plugin/agent endpoints and `tenant_id`/`user_id` come from the request body, enabling cross-tenant file write (RT-01, CWE-798, CVSS 5.8; plus RT-02–RT-06 audit findings). Live proof, PoCs, evidence; GHSA-6c24-qpgq-83r9 triage + VulnCheck case. |
| [**obot-cve**](https://github.com/Teycir/obot-cve) | obot security research — SSRF egress-guard bypass via RFC 6598 `100.64.0.0/10` (Tailscale/CGNAT) not classified as non-public (OBT-SSRF-02, CVSS 6.8). PoCs, evidence; VulnCheck submitted. |
| [**ragflow-cve**](https://github.com/Teycir/ragflow-cve) | RAGFlow security research — authenticated SSRF in Nace NDI OCR `base_url` via lenient `AssertURLSchemeSafe` + `#` fragment path control (RT-01, CWE-918, CVSS 5.0). Live Docker proof, PoCs, evidence; vendor emailed + VulnCheck. |
| [**prefect-cve**](https://github.com/Teycir/prefect-cve) | Prefect security research — webhook SSRF protection bypass via RFC 6598 CGNAT addresses (RT-01). Reproduced on `main` and release 3.9.8; PoC, evidence; GHSA-c64x-qf9h-cc7g + VulnCheck. |
| [**cua-lume-csrf-cve**](https://github.com/Teycir/cua-lume-csrf-cve) | trycua/cua Lume security research — `lume serve` HTTP API has no auth and no Host/Origin/Content-Type checks, enabling CSRF and DNS-rebinding to VM control (LUME-CSRF-01, GHSA-3xhw-9fm8-65mm). PoCs, evidence; VulnCheck submitted. |
| [**mcp-gateway-registry-cve**](https://github.com/Teycir/mcp-gateway-registry-cve) | mcp-gateway-registry security research — encoded path traversal in the generic proxy escapes the registered base path while the operator's stored upstream credential is attached (MCPGW-GP-01). Real credential-vending proof; PoCs, evidence. |
| [**openhands-sdk-plugin-hook-cve**](https://github.com/Teycir/openhands-sdk-plugin-hook-cve) | OpenHands software-agent-sdk security research — ambient project-plugin `SessionStart` hooks run with `shell=True` on first message with no trust prompt (OHS-AMB-01). Verified on SDK 1.67.0; GHSA-r2fp-j3f7-8mm6 triage. |
| [**googleworkspace-cli-cve**](https://github.com/Teycir/googleworkspace-cli-cve) | googleworkspace/cli security research — repository-controlled `.env` is trusted for proxy/TLS/config/token settings, disclosing OAuth refresh tokens (GWS-ENV-01). PoCs, evidence; Alphabet CNA + VulnCheck. |
| [**xerj-dos-cve**](https://github.com/Teycir/xerj-dos-cve) | xerj security research — unauthenticated/read-only DoS via `serde_json` `RawValue` recursion past the 128-level limit, overflowing the 4 MiB request-worker stack (XERJ-DOS-01; dup of RUSTSEC-2026-0650). PoCs, evidence. |
| [**surf-cve**](https://github.com/Teycir/surf-cve) | E2B Surf security research — unrestricted anonymous creation of desktop sandboxes through the chat API using operator-controlled server-side credentials, plus attacker-directed agent command execution (SURF-01). Live verification on surf.e2b.dev; PoCs, evidence. |
| [**ros-mcp-server-cve**](https://github.com/Teycir/ros-mcp-server-cve) | ros-mcp-server security research — path traversal (ROS-MCP-01) and unauthenticated ROS command publication (ROS-MCP-03) in v3.1.2, plus held finding ROS-MCP-02 and lead ROS-MCP-04. End-to-end repro; PoCs, evidence. |
| [**julep-native-venv-rce**](https://github.com/Teycir/julep-native-venv-rce) | Julep security research — `native_venv` execution tier → host RCE plus Python hardening bypasses. Vendor-facing report + evidence archive; no CVE path remains open. |
| [**langflow-authz-audit**](https://github.com/Teycir/langflow-authz-audit) | Langflow authorization audit v1.13.2 — two-principal differential testing; no bounty-grade vulnerability, three informational error-mapping defects proven, ~30 cross-tenant attempts falsified. Evidence pack. |
| [**langflow-audit**](https://github.com/Teycir/langflow-audit) | Langflow security review — reconnaissance pass, findings register and clean-surface records. Evidence pack. |
| [**anything-llm-security-audit**](https://github.com/Teycir/anything-llm-security-audit) | AnythingLLM security review — findings, evidence, and GHSA closure archive (incl. GHSA-xjgj-pmp7-pf69, High 7.4). |

> These repositories document security research, validation artifacts, and disclosure materials. Entries with a `CVE-` identifier have an assigned CVE; others are pending assignment via VulnCheck/CNA coordinated disclosure. Technical evidence, proof-of-concept material, disclosure status, and remediation details are documented in the corresponding research repository.

---
<a name="ctf-write-ups"></a>
## 🏁 CTF Write-ups

| Project | Description |
|:--------|:------------|
| [**ArkxCTF**](https://github.com/Teycir/ArkxCTF) | All 27 levels of the authorized Arkx CTF cleared (Beginner, Advanced, Expert, DEFCON) with full write-ups — tool trust boundaries, confused-deputy authz flaws, ECB token forgery, binary pwn via file tools, SSRF, and direct A2A protocol bypass — with root causes, impact, and remediation guidance. |

---

<a name="ai-security-tooling"></a>
## 🤖 AI security tooling

| Project | Description | Tech |
|:--------|:------------|:-----|
| [**ArxivExplorer**](https://github.com/Teycir/ArxivExplorer) | AI-enhanced semantic search engine for arXiv research papers. | `TypeScript` `Next.js` `CF Workers` |
| [**McPwn**](https://github.com/Teycir/Mcpwn) | Automated MCP server security scanner · RCE · path traversal · prompt injection · protocol fuzzing · semantic detection · SARIF output | `Python` |
| [**SkillsGuard**](https://github.com/Teycir/SkillsGuard) | Automated SKILLS static security scanner· API. CLI. MCP . SKILL . SARIF output | `TypeScript` |
| [**Butler**](https://github.com/Teycir/Butler) | LangGraph powered persistent coordination and memory layer for AI coding agents. | `Typescript` |
| [**Gist**](https://github.com/Teycir/Gist) | AI-enhanced summary engine for SERP. | `TypeScript`|
| [**AgentSec**](https://github.com/Teycir/AgentSec) | Lightweight, local-first security testing command-line tool (CLI) built in Rust that scans LLM wrappers, RAG databases, and autonomous AI agents for OWASP Top 10 vulnerabilities. | `Rust`|
| [**AgenticSecurityArsenal**](https://github.com/Teycir/AgenticSecurityArsenal) | A modular security assessment knowledge base and safe testing scaffold for LLM applications, AI agents, MCP servers, tool integrations, RAG systems, and A2A workflows. | `Python`|
| [**Assumptions**](https://github.com/Teycir/Assumptions) | A SKILL that turns a code diff into an evidence-backed ledger of hidden assumptions, failure modes, and falsification tests. | `Typescript`|
| [**AIJailbreaksRanking**](https://github.com/Teycir/AIJailbreaksRanking) | Evidence-graded ranking of LLM jailbreak techniques, with evaluator discipline and documented failures. | `Typescript`|

> This and a suite of MCP servers turning best-in-class security tools into AI-callable primitives — scan, instrument, and audit from any MCP-compatible client.

---

<a name="api-security-tooling"></a>
## 🔐 API security tooling

| Project | Description | Tech |
|:--------|:------------|:-----|
| [**ApiHunter**](https://github.com/Teycir/ApiHunter) | Async API security scanner in Rust — CORS, CSP, GraphQL, JWT, OpenAPI, and active API posture checks. | `Rust` |
| [**BurpAPISecuritySuite**](https://github.com/Teycir/BurpAPISecuritySuite) | Comprehensive Burp Suite API security extension — 15 attack types, 108+ payloads, BOLA/IDOR detection, AI integration, Nuclei & Turbo Intruder support. | `Java` `Python` |
| [**CheckAPIs**](https://github.com/Teycir/checkapis) | Checks LLM API validity and status in batches then reports | `TypeScript` `Next.js` `CF Workers` |

---

<a name="cryptography-tooling"></a>
## 🔒 Cryptography tooling

| Project | Description | Tech |
|:--------|:------------|:-----|
| [**GhostChat**](https://github.com/Teycir/GhostChat) | True P2P encrypted chat via WebRTC. Messages vanish, no servers, no accounts, self-destructing. | `TypeScript` `Next.js` `CF Workers` |
| [**Timeseal**](https://github.com/Teycir/Timeseal) | Time-locked encryption vault with Dead Man's Switch. AES-256, split-key crypto. | `TypeScript` `Next.js` `CF Workers` |
| [**Sanctum**](https://github.com/Teycir/Sanctum) | Zero-trust encrypted vault with cryptographic plausible deniability. RAM-only, IPFS-backed. | `TypeScript` `Next.js` `CF Workers` |
