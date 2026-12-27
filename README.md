<div align="center">

**Security engineering · AI-agent & MCP security · configuration preflight**

**Go / Python / TypeScript**

I build open-source security tooling for AI agents, MCP servers, and self-hosted
infrastructure — and contribute focused, regression-tested fixes upstream to the
projects I use.

[Agent Security Stack](#agent-security-stack) · [Upstream contributions](#upstream-contributions) · [Toolbox](#toolbox)

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>

---

## Focus

- **AI-agent & MCP security** — configuration preflight, external exposure discovery, behavioral detection, identity/privilege graphs, DFIR, and cataloging.
- **CI/CD & cloud identity** — GitHub Actions OIDC trust into AWS IAM, role chains, and least-privilege fixes.
- **Configuration security** — runtime-aware preflight checks for self-hosted security stacks.
- **Upstream maintenance** — small, regression-tested fixes in the security and developer tools I use.

## Agent Security Stack

Eight open-source tools covering the lifecycle of an AI-agent incident, from
configuration and CI identity to external exposure and a merged agent/MCP/skills
catalog — available individually or through the versioned
**[agentsec](https://github.com/Amirhosseing/agentsec)** bundle:

| Layer | Project | What it does |
|---|---|---|
| **Unified CLI** | **[agentsec](https://github.com/Amirhosseing/agentsec)** | One CLI and versioned bundle for the stack: unified scan, MCP server, web console, SARIF, and GitHub Action |
| **Prevent** | **[preflight](https://github.com/Amirhosseing/preflight)** · [docs](https://amirhosseing.github.io/preflight/) · [marketplace](https://github.com/marketplace/actions/preflight-security-config) | Runtime-aware config preflight for 14 self-hosted security products (121 checks) |
| **Prevent** | **[agent-preflight](https://github.com/Amirhosseing/agent-preflight)** · [docs](https://amirhosseing.github.io/agent-preflight/) · [marketplace](https://github.com/marketplace/actions/agent-preflight-security) | Zero-execution config preflight for AI coding agents and MCP servers (20 rules) |
| **Prevent (CI→cloud)** | **[trustgate](https://github.com/Amirhosseing/trustgate)** | Offline OIDC identity-trust auditor for GitHub Actions and AWS/GCP/Azure (13 checks) |
| **Detect** | **[preflight-detect](https://github.com/Amirhosseing/preflight-detect)** | Detection-as-code and fixture replay for agent/MCP telemetry (25 rules) |
| **Map identity** | **[agent-identity-graph](https://github.com/Amirhosseing/agent-identity-graph)** | Agent → credential → role → resource blast-radius graph (11 path queries) |
| **Respond** | **[agentir](https://github.com/Amirhosseing/agentir)** | Offline DFIR, hashed evidence vault, and timeline reconstruction (14 detections) |
| **External ASM** | **[mcpmap](https://github.com/Amirhosseing/mcpmap)** | Authorized, passive-first discovery of MCP, A2A, and OAuth endpoints (10 rules) |
| **Catalog** | **[agent-catalog](https://github.com/Amirhosseing/agent-catalog)** | Persistent merged catalog of agents, MCP servers, and skills |

**agentsec** bundles the stack behind one versioned CLI: a unified offline `scan`
producing `agentsec.report/v1` JSON or SARIF, a composite GitHub Action with
build-provenance verification, an embedded web console, a distroless multi-arch Docker
image, a built-in MCP server (13 allowlisted tools, 11 read-only), and a
pinned-download/SBOM/provenance/cosign release pipeline. v0.9.0 adds baseline lifecycle management, `fail-on: new`, baseline expiry metadata, inline waivers, Action v4 (baseline TTL, changed-only scans and merged SARIF), and baseline controls in the web console. The official MCP Registry entry is published as `io.github.Amirhosseing/agentsec`; Homebrew, Scoop and winget manifests are maintained in the repository. Each tool ships its own tests, CI,
synthetic demo, and documented safety model; launch drafts and deep dives live in
[`blog/`](blog/).

**Also:** [recon-pipeline](https://github.com/Amirhosseing/recon-pipeline) — 13-stage
attack surface management pipeline with a Flask UI, MongoDB persistence, live WebSocket
progress, Telegram alerts, and optional LLM-assisted triage.

Companion demos:
[agent-preflight-demo](https://github.com/Amirhosseing/agent-preflight-demo) ·
[preflight-demo](https://github.com/Amirhosseing/preflight-demo)

## Upstream contributions

### Merged

| Project | What landed |
|:--|:--|
| **[AFFiNE](https://github.com/toeverything/AFFiNE)** | Fixed self-referencing database backlinks and `databaseName` parsing ([#16057](https://github.com/toeverything/AFFiNE/pull/16057)); released a transient document reference in `ensureDocLoaded` ([#16062](https://github.com/toeverything/AFFiNE/pull/16062)) |
| **[Goiabada](https://github.com/leodip/goiabada)** | Enforced one client-secret rule during first-start bootstrap ([#1164](https://github.com/leodip/goiabada/pull/1164)) and Admin Console startup ([#1181](https://github.com/leodip/goiabada/pull/1181)) |
| **[secureflow](https://github.com/clubpay/secureflow)** | Stopped secret and input expansion in `run:` scripts ([#29](https://github.com/clubpay/secureflow/pull/29)); made DefectDojo and Slack alert failures loud instead of reporting zeros ([#31](https://github.com/clubpay/secureflow/pull/31)) |
| **[ExtensionShield](https://github.com/ExtensionShield/ExtensionShield)** | Bounded streamed chrome-stats.com packages missing `Content-Length` and removed partial files when the cap is exceeded ([#402](https://github.com/ExtensionShield/ExtensionShield/pull/402)) |
| **[ARTEX](https://github.com/BaaRai/ARTEX)** | Egress DNS pinning, sandbox conflict handling, goal waivers, test-asset scope approval, proxy log quieting, Dreamer memory passes, and shared-IP scope isolation ([#847](https://github.com/BaaRai/ARTEX/pull/847), [#906](https://github.com/BaaRai/ARTEX/pull/906), [#996](https://github.com/BaaRai/ARTEX/pull/996), [#1450](https://github.com/BaaRai/ARTEX/pull/1450), [#1563](https://github.com/BaaRai/ARTEX/pull/1563), [#1714](https://github.com/BaaRai/ARTEX/pull/1714), [#1906](https://github.com/BaaRai/ARTEX/pull/1906)) |
| **[Tetragon](https://github.com/cilium/tetragon)** | Hardened `pkg/strutils` size parsing ([#6267](https://github.com/cilium/tetragon/pull/6267)) and replaced unparseable pid files instead of failing startup ([#6269](https://github.com/cilium/tetragon/pull/6269)) |
| **[nuclei](https://github.com/projectdiscovery/nuclei)** | Returned the context error when a DNS trace lookup deadline expires ([#9025](https://github.com/projectdiscovery/nuclei/pull/9025)) |
| **[httpx](https://github.com/projectdiscovery/httpx)** | Honored configured redirect options in unsafe mode ([#2922](https://github.com/projectdiscovery/httpx/pull/2922)) |

### Open

Active pull requests across cloud/IaC, runtime, supply-chain, secret scanning, and
application security: [Goiabada](https://github.com/leodip/goiabada),
[Tetragon](https://github.com/cilium/tetragon),
[TruffleHog](https://github.com/trufflesecurity/trufflehog),
[KICS](https://github.com/Checkmarx/kics),
[Checkov](https://github.com/bridgecrewio/checkov),
[Syft](https://github.com/anchore/syft),
[Grype](https://github.com/anchore/grype),
[Kata Containers](https://github.com/kata-containers/kata-containers),
[Gitleaks](https://github.com/gitleaks/gitleaks), and
[ScopeSentry](https://github.com/Autumn-27/ScopeSentry).

[All open pull requests →](https://github.com/search?q=is%3Apr+author%3AAmirhosseing+is%3Aopen&type=pullrequests)

## Toolbox

- **Languages** — Go, Python, TypeScript, SQL
- **Security** — AI-agent & MCP security, configuration preflight, CI-to-cloud OIDC trust, attack surface management, IaC/secret scanning, runtime security, OAuth2 / OIDC
- **Platform** — Linux, Docker, Kubernetes, GitHub Actions, PostgreSQL, MongoDB

## How I work

Reproduce the bug. Add the failing test. Keep the patch small. Explain the trade-off in
the pull request. That is the standard I hold my own tools to as well.

---

<div align="center">
  <sub>Open to collaboration on security tooling, AI-agent security, configuration preflight, attack surface management, and developer-facing security.</sub>
</div>
