<div align="center">

**Security tooling · AI-agent & MCP security · configuration preflight**

**Go / Python / TypeScript**

I build security tooling for AI agents, MCP servers, self-hosted stacks, and attack
surface management, and contribute upstream fixes to the projects I use — reproduced
first, regression-tested, and shipped as focused pull requests.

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

- **AI-agent & MCP security** — config preflight, CI-to-cloud OIDC trust analysis, external attack surface discovery, behavioral detection, identity/privilege graphs, and DFIR.
- **Configuration security** — runtime-aware preflight checks for self-hosted security stacks.
- **CI/CD & cloud identity** — mapping GitHub Actions OIDC trust into AWS IAM, role chains and least-privilege fixes.
- **Attack surface management** — asset discovery, DNS/TLS/HTTP fingerprinting, and evidence-backed findings.
- **Upstream maintenance** — fixes in the security and developer tools I depend on.

## Agent Security Stack

Eight open-source tools covering the lifecycle of an AI-agent incident, from configuration and CI identity to external exposure and a merged agent/MCP/skills catalog — available individually or through one versioned bundle, **[agentsec](https://github.com/Amirhosseing/agentsec)**:

| Layer | Project | What it does |
|---|---|---|
| **Unified CLI** | **[agentsec](https://github.com/Amirhosseing/agentsec)** | One CLI and versioned bundle for the stack: tool passthrough with unchanged streams/exit codes, discovery, aggregated `doctor`, and multi-tool recipes |
| **Prevent** | **[preflight](https://github.com/Amirhosseing/preflight)** | Runtime-aware config preflight for 14 self-hosted security products (121 checks) |
| **Prevent** | **[agent-preflight](https://github.com/Amirhosseing/agent-preflight)** | Offline, zero-execution preflight for AI coding agents and MCP configuration (20 rules) |
| **Prevent (CI→cloud)** | **[trustgate](https://github.com/Amirhosseing/trustgate)** | Offline CI-to-cloud OIDC identity trust auditor for GitHub Actions + AWS IAM (10 checks, trust-policy diffs, SARIF) |
| **Detect** | **[preflight-detect](https://github.com/Amirhosseing/preflight-detect)** | Testable detections and fixture replay for agent/MCP telemetry (25 rules, 100% fixture coverage) |
| **Map identity** | **[agent-identity-graph](https://github.com/Amirhosseing/agent-identity-graph)** | Blast-radius graph from agents to credentials, roles and resources (10 path queries) |
| **Respond** | **[agentir](https://github.com/Amirhosseing/agentir)** | Offline DFIR, hashed evidence vault and timeline reconstruction (14 detections) |
| **External ASM** | **[mcpmap](https://github.com/Amirhosseing/mcpmap)** | Authorized, passive-first discovery of MCP, A2A and OAuth endpoints (8 rules, audited probes) |
| **Catalog** | **[agent-catalog](https://github.com/Amirhosseing/agent-catalog)** | Persistent merged registry of agents, MCP servers and skills built from MCPMap, AIG and agent-preflight artifacts (query, export, diff) |

Each project ships tests, CI, a synthetic demo that exercises every built-in rule/query, and a documented safety model. Technical launch drafts and deep dives live in [`blog/`](blog/).

## Featured projects

| Project | Description |
|:--|:--|
| **[agentsec](https://github.com/Amirhosseing/agentsec)**<br>`Go` `CLI` `Bundle` `MCP` `Orchestration` | One CLI and single versioned bundle for all eight tools. `agentsec <tool>` passes args, stdio and exit code through without a shell; `agentsec tools` shows resolved paths and versions; `agentsec doctor --require-all` runs every tool's offline self-test from the bundle; `agentsec run catalog|incident|validate-preflight` orchestrates cross-tool recipes. It also ships a built-in MCP server (`agentsec mcp serve`, stdio + Streamable HTTP with workspace confinement, thirteen allowlisted tools — eleven read-only — MCP annotations, progress notifications, resources, prompts, TLS and named role tokens), with ready config guides for **Hermes Agent, OpenClaw, NanoClaw and Open WebUI** plus an AgentSkills skill for CLI use. v0.3.0 added SHA-256-pinned tool downloads, CycloneDX SBOMs, build-provenance attestations and a 3-OS bundle test matrix. v0.4.0 added an offline browser **web GUI** (`agentsec web`, embedded SPA + JSON API over the same tool layer) and the official multi-arch **Docker image** `ghcr.io/amirhosseing/agentsec` (distroless, nonroot, read-only-rootfs Compose example). v0.5.0 turned the GUI into a live operator console (async jobs with SSE progress streaming and cancel, workspace file browser with 2 MiB uploads, output/report downloads) and added three read-only MCP tools. v0.6.0 adds the unified offline `agentsec scan` that merges agent-preflight, preflight, trustgate, preflight-detect and aig into one `agentsec.report/v1` JSON report or SARIF 2.1.0 (also packaged as a composite GitHub Action), HTTPS via `--tls-cert`/`--tls-key`, named `viewer`/`operator` role tokens (`--tokens-file`) with audit attribution and Prometheus `/metrics`, MCP progress notifications/resources/prompts, resumable SSE job history with file previews, and 13 MCP tools (11 read-only). Zero third-party dependencies; each tool repository stays authoritative. |
| **[agent-preflight](https://github.com/Amirhosseing/agent-preflight)** · [Docs](https://amirhosseing.github.io/agent-preflight/) · [Marketplace](https://github.com/marketplace/actions/agent-preflight-security)<br>`Go` `CLI` `GitHub Action` `MCP` | Offline config preflight for AI coding agents and MCP servers. 20 rules for dangerous launch and permission settings, unsafe MCP transports, literal credentials, overbroad filesystem access, and supply-chain risks — with no server execution and no network access. |
| **[preflight](https://github.com/Amirhosseing/preflight)** · [Docs](https://amirhosseing.github.io/preflight/) · [Marketplace](https://github.com/marketplace/actions/preflight-security-config)<br>`Go` `CLI` `GitHub Action` `SARIF` | Runtime-aware configuration preflight for self-hosted security stacks: 14 adapters and 121 checks across Vaultwarden, Keycloak, Authelia, Vault/OpenBao, authentik, Dex, Zitadel, oauth2-proxy, Trivy, Falco, CrowdSec, Tetragon, and Goiabada. |
| **[trustgate](https://github.com/Amirhosseing/trustgate)**<br>`Go` `OIDC` `AWS IAM` `GitHub Actions` `SARIF` | Offline CI-to-cloud OIDC identity trust auditor. Joins GitHub Actions workflows with Terraform HCL and CloudFormation AWS IAM, proves workflow → subject → role reachability, role chains and cross-account trust with 10 checks and explainable paths, and generates least-privilege trust-policy diffs plus a composite GitHub Action. No cloud credentials or network access required. |
| **[mcpmap](https://github.com/Amirhosseing/mcpmap)**<br>`Go` `ASM` `MCP` `A2A` | Passive-first external attack surface discovery for MCP, A2A, and AI-agent endpoints. Authorization-gated, read-only probes, baseline inventory, and exposure findings with an auditable request log. |
| **[agent-catalog](https://github.com/Amirhosseing/agent-catalog)**<br>`Go` `Catalog` `MCP` `Skills` | Offline, persistent registry of agents, MCP servers and skills. Imports MCPMap inventories, AIG snapshots and agent-preflight reports, merges by deterministic identity (URL-based cross-tool linking, observations, findings), and supports search, show, JSON/Markdown/CSV export and catalog diff. Zero third-party dependencies. |
| **[preflight-detect](https://github.com/Amirhosseing/preflight-detect)**<br>`Go` `Detection-as-code` `MITRE ATT&CK` | Offline detection-as-code for AI-agent telemetry. 25 behavioral detections, 18 fixtures at 100% rule coverage, and reports mapped to MITRE ATT&CK and MITRE ATLAS. |
| **[agent-identity-graph](https://github.com/Amirhosseing/agent-identity-graph)**<br>`Go` `OPA` `Graph` | Offline identity and privilege graph across AI agents, MCP servers, credentials, CI workflows, cloud roles, and resources — 10 path queries with Ed25519-signed snapshots. |
| **[agentir](https://github.com/Amirhosseing/agentir)**<br>`Go` `DFIR` | Offline DFIR and evidence reconstruction for AI coding agents — SHA-256 evidence vault, custody log, timeline reconstruction, and 14 forensic detections across Claude Code, Codex, OpenCode, and Gemini CLI. |

Companion demos: [agent-preflight-demo](https://github.com/Amirhosseing/agent-preflight-demo) · [preflight-demo](https://github.com/Amirhosseing/preflight-demo)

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
| **[ARTEX](https://github.com/BaaRai/ARTEX)** | [#847](https://github.com/BaaRai/ARTEX/pull/847) pinned task DNS servers on the egress proxy; [#906](https://github.com/BaaRai/ARTEX/pull/906) resolved sandbox container-name conflicts; [#996](https://github.com/BaaRai/ARTEX/pull/996) added an operator waiver for goals; [#1450](https://github.com/BaaRai/ARTEX/pull/1450) approved operator test-asset scope rows; [#1563](https://github.com/BaaRai/ARTEX/pull/1563) quieted canceled proxy request stack dumps |
| **[Tetragon](https://github.com/cilium/tetragon)** | [#6267](https://github.com/cilium/tetragon/pull/6267) rejected negative and overflowing sizes in `pkg/strutils`, closing a startup panic path |

## Open pull requests

Current work across cloud/IaC, runtime, supply-chain, and application security:

- **[Checkov](https://github.com/bridgecrewio/checkov/pull/7930)** — CKV_AWS_334 must read the ECS `privileged` field, not the non-existent `privilege` key.
- **[Tetragon](https://github.com/cilium/tetragon/pull/6269)** — replace an unparseable pid file instead of blocking startup.
- **[Kata Containers](https://github.com/kata-containers/kata-containers/pull/14690)** — copy Firecracker block-device cache options through the runtime; [#14689](https://github.com/kata-containers/kata-containers/pull/14689) fixes byte and word writes to PCI config space.
- **[Gitleaks](https://github.com/gitleaks/gitleaks/pull/2430)** — reject multiple paths for the `dir` command instead of silently ignoring one.
- **[Grype](https://github.com/anchore/grype/pull/4019)** — treat a missing pacman epoch as zero.
- **[secureflow](https://github.com/clubpay/secureflow/pull/31)** — fail loudly when DefectDojo or Slack errors instead of alerting zeros.
- **[ScopeSentry](https://github.com/Autumn-27/ScopeSentry)** — [#351](https://github.com/Autumn-27/ScopeSentry/pull/351) makes Go 1.24 builds and `go test ./...` pass; [#352](https://github.com/Autumn-27/ScopeSentry/pull/352) prevents an infinite loop in `GenerateIPRange`; [#353](https://github.com/Autumn-27/ScopeSentry/pull/353) adds CI build/test on pushes and pull requests.

[All open pull requests →](https://github.com/search?q=is%3Apr+author%3AAmirhosseing+is%3Aopen&type=pullrequests)

## Toolbox

- **Languages** — Go, Python, TypeScript, SQL
- **Security** — configuration preflight, AI-agent & MCP security, CI-to-cloud OIDC trust, attack surface management, IaC/secret scanning, runtime security, OAuth2 / OIDC
- **Platform** — Linux, Docker, Kubernetes, GitHub Actions, PostgreSQL, MongoDB

## How I work

Reproduce the bug. Add the failing test. Keep the patch small. Explain the trade-off in
the pull request. That is the standard I hold my own tools to as well.

---

<div align="center">
  <sub>Open to collaboration on security tooling, AI-agent security, configuration preflight, attack surface management, and developer-facing security.</sub>
</div>
