<div align="center">

**Security tooling · configuration preflight · AI-agent & MCP security**

**Go / Python / TypeScript**

I build configuration preflight and security tooling for self-hosted stacks, AI coding
agents, and attack surface management, and contribute upstream fixes to the projects I
use — reproduced first, regression-tested, and shipped as focused pull requests.

[Featured projects](#featured-projects) · [Merged contributions](#selected-merged-contributions) · [Open pull requests](#open-pull-requests)

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>

---

## Focus

- **Configuration security** — runtime-aware preflight checks for self-hosted services and offline preflight for AI coding agents and MCP servers.
- **Attack surface management** — asset discovery, DNS/TLS/HTTP fingerprinting, and evidence-backed findings.
- **Security automation & upstream maintenance** — scanners, CI security workflows, and fixes in the tools I depend on.

## Featured projects

### [agent-preflight](https://github.com/Amirhosseing/agent-preflight) · [Docs](https://amirhosseing.github.io/agent-preflight/) · [GitHub Marketplace](https://github.com/marketplace/actions/agent-preflight-security)

Offline configuration preflight for AI coding agents and MCP servers. It checks Claude
Code, Claude Desktop, Cursor, VS Code, Codex, Gemini CLI, Cline/Windsurf, Zed, Continue,
Kiro, Amazon Q, Roo Code, and OpenCode for dangerous launch and permission settings,
unsafe MCP transports, literal credentials, overbroad filesystem access, and supply-chain
risks — without starting a server, executing a hook, or making a network request. Ships
20 rules with text, JSON, SARIF, Markdown, Code Climate, CSV, and HTML output, a
zero-execution CI gate, and a companion
[agent-preflight-demo](https://github.com/Amirhosseing/agent-preflight-demo).

`Go` · `CLI` · `GitHub Action` · `MCP` · `SARIF` · `MIT`

### [preflight](https://github.com/Amirhosseing/preflight) · [GitHub Marketplace](https://github.com/marketplace/actions/preflight-security-config)

Runtime-aware configuration preflight for self-hosted security stacks. It validates
configuration against the rules a product applies at startup and on write, catching
values that look valid but make the service fail or run with a guessable secret. Ships
14 adapters and 121 checks for projects including Vaultwarden, Keycloak, Authelia,
Vault/OpenBao, oauth2-proxy, authentik, Dex, Zitadel, Trivy, Falco, CrowdSec, Tetragon,
and Goiabada, with text/JSON/SARIF/JUnit/Markdown output, expiring baselines, a CLI, and
a Docker-based GitHub Action. An accompanying
[preflight-demo](https://github.com/Amirhosseing/preflight-demo) repository contains
intentionally misconfigured stacks for exercising the checks.

`Go` · `CLI` · `GitHub Action` · `SARIF` · `Docker` · `MIT`

### [recon-pipeline](https://github.com/Amirhosseing/recon-pipeline)

An automated attack surface management platform that orchestrates a 13-stage
reconnaissance pipeline — subdomain discovery, DNS resolution, CDN filtering, port
scanning, TLS/HTTP probing, crawling, vhost/SNI discovery, vulnerability scanning, and
screenshots — behind a Flask UI with live WebSocket progress, MongoDB persistence,
resumable scans, Telegram alerts, and optional LLM-assisted triage.

`Python` · `Flask` · `MongoDB` · `Docker` · `Nuclei` · `WebSockets`

## Selected merged contributions

| Project | Contribution |
|:--|:--|
| **[AFFiNE](https://github.com/toeverything/AFFiNE)** | [#16057](https://github.com/toeverything/AFFiNE/pull/16057) fixed self-referencing database backlinks and `databaseName` parsing; [#16062](https://github.com/toeverything/AFFiNE/pull/16062) released a transient document reference in `ensureDocLoaded` |
| **[Goiabada](https://github.com/leodip/goiabada)** | [#1164](https://github.com/leodip/goiabada/pull/1164) enforced the client-secret policy during first-start bootstrap; [#1181](https://github.com/leodip/goiabada/pull/1181) applied the same rule at Admin Console startup |
| **[secureflow](https://github.com/clubpay/secureflow)** | [#29](https://github.com/clubpay/secureflow/pull/29) stopped secret and input expansion inside `run:` scripts in reusable security workflows |
| **[ExtensionShield](https://github.com/ExtensionShield/ExtensionShield)** | [#402](https://github.com/ExtensionShield/ExtensionShield/pull/402) bounded streamed chrome-stats.com packages that omit `Content-Length` and removed partial files when the cap is exceeded |
| **[ARTEX](https://github.com/BaaRai/ARTEX)** | [#847](https://github.com/BaaRai/ARTEX/pull/847) pinned task DNS servers on the egress proxy; [#906](https://github.com/BaaRai/ARTEX/pull/906) resolved sandbox container-name conflicts; [#996](https://github.com/BaaRai/ARTEX/pull/996) added an operator waiver for goals; [#1450](https://github.com/BaaRai/ARTEX/pull/1450) approved operator test-asset scope rows |
| **[Tetragon](https://github.com/cilium/tetragon)** | [#6267](https://github.com/cilium/tetragon/pull/6267) rejected negative and overflowing sizes in `pkg/strutils`, closing a startup panic path |

## Open pull requests

Current work across cloud/IaC, runtime, supply-chain, and application security:

- **[Checkov](https://github.com/bridgecrewio/checkov/pull/7930)** — CKV_AWS_334 must read the ECS `privileged` field, not the non-existent `privilege` key.
- **[Tetragon](https://github.com/cilium/tetragon/pull/6269)** — replace an unparseable pid file instead of blocking startup.
- **[Kata Containers](https://github.com/kata-containers/kata-containers/pull/14690)** — copy Firecracker block-device cache options through the runtime; [#14689](https://github.com/kata-containers/kata-containers/pull/14689) fixes byte and word writes to PCI config space.
- **[Gitleaks](https://github.com/gitleaks/gitleaks/pull/2430)** — reject multiple paths for the `dir` command instead of silently ignoring one.
- **[Grype](https://github.com/anchore/grype/pull/4019)** — treat a missing pacman epoch as zero.
- **[ARTEX](https://github.com/BaaRai/ARTEX/pull/1563)** — stop canceled and timed-out proxy requests from emitting error-level stack dumps.

[All open pull requests →](https://github.com/search?q=is%3Apr+author%3AAmirhosseing+is%3Aopen&type=pullrequests)

## Toolbox

- **Languages** — Go, Python, TypeScript, SQL
- **Security** — configuration preflight, AI-agent & MCP security, attack surface management, IaC/secret scanning, runtime security, OAuth2 / OIDC
- **Platform** — Linux, Docker, Kubernetes, GitHub Actions, PostgreSQL, MongoDB

## How I work

Reproduce the bug. Add the failing test. Keep the patch small. Explain the trade-off in
the pull request. That is the standard I hold my own tools to as well.

---

<div align="center">
  <sub>Open to collaboration on security tooling, configuration preflight, AI-agent security, attack surface management, and developer-facing security.</sub>
</div>
