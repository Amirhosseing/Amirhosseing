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
| **Prevent (CI→cloud)** | **[trustgate](https://github.com/Amirhosseing/trustgate)** | Offline CI-to-cloud OIDC identity trust auditor for GitHub Actions + AWS IAM (10 checks, Terraform/CloudFormation resolution, reusable workflows, baseline diff, SARIF) |
| **Detect** | **[preflight-detect](https://github.com/Amirhosseing/preflight-detect)** | Testable detections and fixture replay for agent/MCP telemetry (25 rules, 100% fixture coverage, opt-in live OTLP JSON receiver, mutation tests) |
| **Map identity** | **[agent-identity-graph](https://github.com/Amirhosseing/agent-identity-graph)** | Blast-radius graph from agents to credentials, roles and resources (11 path queries incl. unused grants, snapshot drift, least-privilege Terraform proposals) |
| **Respond** | **[agentir](https://github.com/Amirhosseing/agentir)** | Offline DFIR, hashed evidence vault and timeline reconstruction (14 detections, OTel GenAI ingestion, multi-machine case merge) |
| **External ASM** | **[mcpmap](https://github.com/Amirhosseing/mcpmap)** | Authorized, passive-first discovery of MCP, A2A and OAuth endpoints (8 rules, hash-chained audit log, detached Ed25519 signatures) |
| **Catalog** | **[agent-catalog](https://github.com/Amirhosseing/agent-catalog)** | Persistent merged registry of agents, MCP servers and skills built from MCPMap, AIG, agent-preflight and AgentIR artifacts (query, export, diff, read-only web UI/API, Ed25519 signing, expiring attestations) |

Each project ships tests, CI, a synthetic demo that exercises every built-in rule/query, and a documented safety model. Technical launch drafts and deep dives live in [`blog/`](blog/).

## Featured projects

| Project | Description |
|:--|:--|
| **[agentsec](https://github.com/Amirhosseing/agentsec)**<br>`Go` `CLI` `Bundle` `MCP` `Orchestration` | One CLI and single versioned bundle for all eight tools. `agentsec <tool>` passes args, stdio and exit code through without a shell; `agentsec tools` shows resolved paths and versions; `agentsec doctor --require-all` runs every tool's offline self-test from the bundle; `agentsec run catalog|incident|validate-preflight|pipeline` orchestrates cross-tool recipes. It also ships a built-in MCP server (`agentsec mcp serve`, stdio + Streamable HTTP with workspace confinement, thirteen allowlisted tools — eleven read-only — MCP annotations, progress notifications, resources, prompts, TLS and named role tokens), with ready config guides for **Hermes Agent, OpenClaw, NanoClaw and Open WebUI** plus an AgentSkills skill for CLI use. v0.3.0 added SHA-256-pinned tool downloads, CycloneDX SBOMs, build-provenance attestations and a 3-OS bundle test matrix. v0.4.0 added an offline browser **web GUI** (`agentsec web`, embedded SPA + JSON API over the same tool layer) and the official multi-arch **Docker image** `ghcr.io/amirhosseing/agentsec` (distroless, nonroot, read-only-rootfs Compose example). v0.5.0 turned the GUI into a live operator console (async jobs with SSE progress streaming and cancel, workspace file browser with 2 MiB uploads, output/report downloads) and added three read-only MCP tools. v0.6.0 adds the unified offline `agentsec scan` that merges agent-preflight, preflight, trustgate, preflight-detect and aig into one `agentsec.report/v1` JSON report or SARIF 2.1.0 (also packaged as a composite GitHub Action), HTTPS via `--tls-cert`/`--tls-key`, named `viewer`/`operator` role tokens (`--tokens-file`) with audit attribution and Prometheus `/metrics`, MCP progress notifications/resources/prompts, resumable SSE job history with file previews, and 13 MCP tools (11 read-only). v0.7.0 adds CI-grade scanning — stable finding fingerprints, `--baseline`/`--changed-only` diffs with SARIF suppressions and a `--config`-friendly `agentsec init` — plus GitHub Action v2 (build-provenance verification and sticky PR comments), `agentsec verify` (offline SBOM SHA-256/size check) and a `pipeline` recipe. v0.7.1 rejects non-loopback `Host` headers in no-token mode, blocking DNS-rebinding access to the local web API. Zero third-party dependencies; each tool repository stays authoritative. |
| **[agent-preflight](https://github.com/Amirhosseing/agent-preflight)** · [Docs](https://amirhosseing.github.io/agent-preflight/) · [Marketplace](https://github.com/marketplace/actions/agent-preflight-security)<br>`Go` `CLI` `GitHub Action` `MCP` | Offline config preflight for AI coding agents and MCP servers. 20 rules for dangerous launch and permission settings, unsafe MCP transports, literal credentials, overbroad filesystem access, and supply-chain risks — with no server execution and no network access. |
| **[preflight](https://github.com/Amirhosseing/preflight)** · [Docs](https://amirhosseing.github.io/preflight/) · [Marketplace](https://github.com/marketplace/actions/preflight-security-config)<br>`Go` `CLI` `GitHub Action` `SARIF` | Runtime-aware configuration preflight for self-hosted security stacks: 14 adapters and 121 checks across Vaultwarden, Keycloak, Authelia, Vault/OpenBao, authentik, Dex, Zitadel, oauth2-proxy, Trivy, Falco, CrowdSec, Tetragon, and Goiabada. |
| **[trustgate](https://github.com/Amirhosseing/trustgate)**<br>`Go` `OIDC` `AWS IAM` `GitHub Actions` `SARIF` | Offline CI-to-cloud OIDC identity trust auditor. Joins GitHub Actions workflows with Terraform HCL and CloudFormation AWS IAM, proves workflow → subject → role reachability, role chains and cross-account trust with 10 checks and explainable paths, and generates least-privilege trust-policy diffs plus a composite GitHub Action. No cloud credentials or network access required. v0.2.0 resolves Terraform variables/locals and CloudFormation `Fn::Sub`, follows same-repo reusable workflows and adds `scan --baseline` with SARIF fingerprints. v0.2.1 treats AWS/Federated star-principal maps as wildcards. |
| **[mcpmap](https://github.com/Amirhosseing/mcpmap)**<br>`Go` `ASM` `MCP` `A2A` | Passive-first external attack surface discovery for MCP, A2A, and AI-agent endpoints. Authorization-gated, read-only probes, baseline inventory, and exposure findings with an auditable request log. v0.5.0 adds hash-chained audit logs (`mcpmap audit verify`), deterministic JSONL diffs and opt-in `--require-signature` enforcement before any traffic. v0.5.1 vets resolved addresses at dial time so an allowed hostname cannot reach metadata or loopback targets. |
| **[agent-catalog](https://github.com/Amirhosseing/agent-catalog)**<br>`Go` `Catalog` `MCP` `Skills` | Offline, persistent registry of agents, MCP servers and skills. Imports MCPMap inventories, AIG snapshots and agent-preflight reports, merges by deterministic identity (URL-based cross-tool linking, observations, findings), and supports search, show, JSON/Markdown/CSV export and catalog diff. v0.2.0 adds a read-only `serve` JSON API with an embedded HTML UI, Ed25519 keygen/sign/verify (including sibling tool signature formats), ownership annotations with expiring attestations and AgentIR manifest import. v0.2.1 skips AIG edges with missing endpoints instead of panicking. Zero third-party dependencies. |
| **[preflight-detect](https://github.com/Amirhosseing/preflight-detect)**<br>`Go` `Detection-as-code` `MITRE ATT&CK` | Offline detection-as-code for AI-agent telemetry. 25 behavioral detections, 18 fixtures at 100% rule coverage, and reports mapped to MITRE ATT&CK and MITRE ATLAS. v0.4.0 adds an opt-in loopback OTLP JSON receiver (`serve`), `init` scaffolding and deterministic mutation testing. v0.4.1 clamps future-dated timestamps so they cannot evict the state buffer. |
| **[agent-identity-graph](https://github.com/Amirhosseing/agent-identity-graph)**<br>`Go` `OPA` `Graph` | Offline identity and privilege graph across AI agents, MCP servers, credentials, CI workflows, cloud roles, and resources — 11 path queries (adding unused-grant analysis `AIG-011`), snapshot drift (`aig diff`) and least-privilege Terraform/JSON proposals, with Ed25519-signed snapshots. |
| **[agentir](https://github.com/Amirhosseing/agentir)**<br>`Go` `DFIR` | Offline DFIR and evidence reconstruction for AI coding agents — SHA-256 evidence vault, custody log, timeline reconstruction, and 14 forensic detections across Claude Code, Codex, OpenCode, and Gemini CLI. v0.6.0 adds OTel GenAI span/log ingestion, PowerShell history and Windows event-log parsers, multi-machine case merge (`agentir merge`) and filterable HTML reports. |

Companion demos: [agent-preflight-demo](https://github.com/Amirhosseing/agent-preflight-demo) · [preflight-demo](https://github.com/Amirhosseing/preflight-demo) — both run the `Amirhosseing/agentsec@v0.7.0` scan Action (SARIF + sticky PR comment) alongside their own tool workflows.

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
| **[secureflow](https://github.com/clubpay/secureflow)** | [#29](https://github.com/clubpay/secureflow/pull/29) stopped secret and input expansion inside `run:` scripts in reusable security workflows; [#31](https://github.com/clubpay/secureflow/pull/31) made DefectDojo and Slack alert errors fail loudly instead of reporting zeros |
| **[ExtensionShield](https://github.com/ExtensionShield/ExtensionShield)** | [#402](https://github.com/ExtensionShield/ExtensionShield/pull/402) bounded streamed chrome-stats.com packages that omit `Content-Length` and removed partial files when the cap is exceeded |
| **[ARTEX](https://github.com/BaaRai/ARTEX)** | [#847](https://github.com/BaaRai/ARTEX/pull/847) pinned task DNS servers on the egress proxy; [#906](https://github.com/BaaRai/ARTEX/pull/906) resolved sandbox container-name conflicts; [#996](https://github.com/BaaRai/ARTEX/pull/996) added an operator waiver for goals; [#1450](https://github.com/BaaRai/ARTEX/pull/1450) approved operator test-asset scope rows; [#1563](https://github.com/BaaRai/ARTEX/pull/1563) quieted canceled proxy request stack dumps; [#1714](https://github.com/BaaRai/ARTEX/pull/1714) allowed Dreamer memory passes for completed tasks; [#1906](https://github.com/BaaRai/ARTEX/pull/1906) isolated shared-IP scope matches across tasks |
| **[Tetragon](https://github.com/cilium/tetragon)** | [#6267](https://github.com/cilium/tetragon/pull/6267) rejected negative and overflowing sizes in `pkg/strutils`, closing a startup panic path; [#6269](https://github.com/cilium/tetragon/pull/6269) replaced an unparseable pid file instead of failing startup |
| **[nuclei](https://github.com/projectdiscovery/nuclei)** | [#9025](https://github.com/projectdiscovery/nuclei/pull/9025) returned the context error when a DNS trace lookup deadline expires |
| **[httpx](https://github.com/projectdiscovery/httpx)** | [#2922](https://github.com/projectdiscovery/httpx/pull/2922) honored configured redirect options in unsafe mode |

## Open pull requests

Current work across cloud/IaC, runtime, supply-chain, secret scanning, and application security:

- **[Goiabada](https://github.com/leodip/goiabada)** — [#1312](https://github.com/leodip/goiabada/pull/1312) restricts the generated secrets-file ACL on Windows; [#1311](https://github.com/leodip/goiabada/pull/1311) refits profile-picture crops on resize.
- **[Tetragon](https://github.com/cilium/tetragon)** — [#6337](https://github.com/cilium/tetragon/pull/6337) includes the policy domain in per-policy tracing-policy metrics.
- **[TruffleHog](https://github.com/trufflesecurity/trufflehog)** — [#5757](https://github.com/trufflesecurity/trufflehog/pull/5757) falls back to archive scanning when APK resources fail.
- **[KICS](https://github.com/Checkmarx/kics)** — [#8258](https://github.com/Checkmarx/kics/pull/8258) reports image lines for Kubernetes image checks; [#8250](https://github.com/Checkmarx/kics/pull/8250) creates a traversable results directory; [#8251](https://github.com/Checkmarx/kics/pull/8251) supports query-scoped Terraform disable-block/disable-line comments.
- **[Checkov](https://github.com/bridgecrewio/checkov)** — [#7975](https://github.com/bridgecrewio/checkov/pull/7975) skips ignored directories during module discovery; [#7930](https://github.com/bridgecrewio/checkov/pull/7930) reads the ECS `privileged` field in `CKV_AWS_334`.
- **[Syft](https://github.com/anchore/syft)** — [#5769](https://github.com/anchore/syft/pull/5769) parses git `mix.lock` URLs with ports.
- **[Grype](https://github.com/anchore/grype)** — [#4019](https://github.com/anchore/grype/pull/4019) treats a missing pacman epoch as zero.
- **[Kata Containers](https://github.com/kata-containers/kata-containers)** — [#14690](https://github.com/kata-containers/kata-containers/pull/14690) copies Firecracker block-device cache options through the runtime; [#14689](https://github.com/kata-containers/kata-containers/pull/14689) fixes byte and word writes to PCI config space.
- **[Gitleaks](https://github.com/gitleaks/gitleaks)** — [#2430](https://github.com/gitleaks/gitleaks/pull/2430) rejects multiple paths for the `dir` command instead of silently ignoring one.
- **[ScopeSentry](https://github.com/Autumn-27/ScopeSentry)** — [#356](https://github.com/Autumn-27/ScopeSentry/pull/356) handles a missing asset in `GetAssetByID`; [#351](https://github.com/Autumn-27/ScopeSentry/pull/351) makes Go 1.24 builds and `go test ./...` pass; [#352](https://github.com/Autumn-27/ScopeSentry/pull/352) prevents an infinite loop in `GenerateIPRange`; [#353](https://github.com/Autumn-27/ScopeSentry/pull/353) adds CI build/test on pushes and pull requests.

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
