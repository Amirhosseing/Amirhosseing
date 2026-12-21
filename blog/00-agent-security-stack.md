# Eight tools for the lifecycle of an AI-agent security incident

AI-agent security is usually discussed one layer at a time: prompt injection, MCP configuration, telemetry, cloud identity, forensics. In practice an incident crosses all of them. A misconfigured agent writes a secret to a log, a CI workflow assumes a role through a wildcard OIDC trust, an external MCP endpoint nobody inventoried answers unauthenticated, and the responder has to reconstruct which agent did what from four different harness formats.

I have been building an open-source stack around that full path. Every tool is offline-first and read-only by default, ships synthetic fixtures, and documents its safety boundary. Here is how the eight projects fit together, and how one CLI, [`agentsec`](https://github.com/Amirhosseing/agentsec), bundles them for day-to-day use.

## The stack

| Layer | Project | What it answers | Verified demo facts |
|---|---|---|---|
| Prevent (config) | [preflight](https://github.com/Amirhosseing/preflight) | Will this self-hosted security stack start and run securely? | 14 adapters, 121 checks |
| Prevent (agents) | [agent-preflight](https://github.com/Amirhosseing/agent-preflight) | Is this AI-coding-agent and MCP configuration safe before anything runs? | 20 rules, 15 config formats |
| Prevent (CI→cloud) | [trustgate](https://github.com/Amirhosseing/trustgate) | Which workflow can assume which AWS role, and what is the least-privilege fix? | 10 checks, doctor 10/10 |
| Detect | [preflight-detect](https://github.com/Amirhosseing/preflight-detect) | Do these normalized agent traces match tested detections? | 25 rules, 18 fixtures, 100% fixture coverage |
| Map identity | [agent-identity-graph](https://github.com/Amirhosseing/agent-identity-graph) | How can an agent or credential reach admin, secrets or production? | 10 path queries, 44 nodes/56 edges demo |
| Respond | [agentir](https://github.com/Amirhosseing/agentir) | What did the agent actually do, and is the evidence intact? | 14 detections, 48-event demo, 14/14 coverage |
| External ASM | [mcpmap](https://github.com/Amirhosseing/mcpmap) | What MCP, A2A and OAuth endpoints exist outside, within authorized scope? | 8 rules, offline plan: 10 candidate assets, 0 requests |
| Catalog | [agent-catalog](https://github.com/Amirhosseing/agent-catalog) | Which agents, MCP servers and skills do we have, merged across MCPMap, AIG and agent-preflight artifacts? | doctor: 2 agents/2 MCP/2 skills, 15/15 checks, idempotent re-import |
| Bundle | [agentsec](https://github.com/Amirhosseing/agentsec) | How do I install, inspect and run the whole stack as one product — and call it from my agent runtime? | v0.2.0: 14-check bundle smoke test, 18-check MCP stdio/HTTP smoke test, official Python MCP SDK handshake passed |

All eight are Go CLIs with cross-platform tests and CI. All share the same rules of engagement:

- **Offline or read-only by default.** No cloud credentials are required. `mcpmap` active probing needs double opt-in; `trustgate` scans local workflows and IaC without network access.
- **Evidence over assertions.** Fixtures and demo cases are checked by `doctor` commands; findings carry paths and evidence.
- **Explicit limits.** Every README says what the tool does not prove.

## A worked path across the tools

1. **Before running an agent**, `agent-preflight` checks the local MCP and agent configuration without executing anything. `preflight` does the same for the self-hosted security services around it.
2. **Before trusting CI**, `trustgate` joins GitHub Actions workflows with Terraform/CloudFormation IAM. In the `fork-pr-admin` example it finds a `pull_request_target` job that can assume an administrator role (`TG-003` + `TG-010`, both critical), explains the path, and generates a scoped trust-policy diff.
3. **At runtime or during review**, `preflight-detect` replays attack and benign agent traces against 25 detections. The included fixtures prove every rule fires on its attack case and fires nothing on the benign set.
4. **During investigation**, `agent-identity-graph` turns exported GitHub/AWS/Kubernetes/usage data into a graph: in the demo, 10/10 path queries produce 22 explained findings, and snapshots can be Ed25519-signed. `aig export --format cypher` now emits an idempotent Neo4j script.
5. **When something happens**, `agentir collect` hashes evidence into a custody-logged vault, `verify` fails closed on tampering, and `analyze` reconstructs a cross-harness timeline with 14 forensic detections. `analyze --out jsonl` exports the redacted timeline for SIEM ingestion.
6. **Outside the perimeter**, `mcpmap` starts with an authorization-scoped plan. Its offline demo produces 10 candidate assets for two discovered hosts with zero requests; active mode is read-only MCP `initialize` + paginated `tools/list` (Streamable HTTP and legacy SSE), A2A/OAuth metadata and TLS/HTTP fingerprinting, with rate limits and an audit log.
7. **Across all artifacts**, `agent-catalog` imports MCPMap inventories, AIG snapshots and agent-preflight reports into one persistent JSON registry of agents, MCP servers and skills. External entries merge across tools by URL, local entries by name/harness, skills by owner+name; observations and findings accumulate; `list`, `show`, `export` and `diff` make the merged catalog queryable and versionable.
8. **To run any of it**, download one `agentsec` bundle for your OS/arch. It contains `agentsec` and all eight pinned tool binaries (pinned in `tools.lock`) plus the synthetic demo/rules/fixtures needed by `aig`, `agentir` and `preflight-detect` self-tests. `agentsec tools` shows resolved paths and versions, `agentsec doctor --require-all` runs every tool's offline doctor from any working directory, `agentsec run catalog|incident|validate-preflight` chains documented workflows while printing each exact command, and `agentsec <tool> [args...]` passes args, stdio and exit code through unchanged without a shell. Nothing is downloaded or auto-updated at runtime. Since v0.2.0, `agentsec mcp serve` also exposes allowlisted tools over MCP (stdio or Streamable HTTP, paths confined to a workspace) for **Hermes Agent, OpenClaw, NanoClaw and Open WebUI**, with setup guides in `integrations/` and an AgentSkills `SKILL.md` for CLI-driven agents. v0.3.0 expands this to nine tools (seven read-only, including trustgate, preflight-detect, mcpmap plan and aig analyze) with annotations, structured results and `--read-only`/`--tools`, and makes releases verifiable with pinned SHA-256 digests, CycloneDX SBOMs and build-provenance attestations. v0.4.0 adds `agentsec web` — an offline browser GUI and JSON API over the same tool layer — plus the official Docker image `ghcr.io/amirhosseing/agentsec` (linux/amd64 + arm64, distroless nonroot, hardened Compose example). v0.5.0 expanded the MCP surface to twelve tools and upgraded the web GUI with live SSE progress streaming, run cancellation, a workspace file browser with safe uploads and downloadable reports. v0.6.0 adds the unified offline `agentsec scan` (one command merges agent-preflight, preflight, trustgate, preflight-detect and aig into an `agentsec.report/v1` report or SARIF 2.1.0) plus a composite GitHub Action that downloads the verified bundle and uploads SARIF to code scanning; TLS (`--tls-cert`/`--tls-key`), named viewer/operator role tokens (`--tokens-file`) with audit attribution and Prometheus `/metrics`; MCP progress notifications, resources and prompts; and a web GUI with resumable SSE job history and bounded file previews (13 MCP tools: 11 read-only).

## What is deliberately not claimed

These tools are not an EDR, a cloud CSPM, or a replacement for zizmor, IAM Access Analyzer, or a full DFIR platform. Heuristic detections and path queries are investigative leads. Identity evaluation omits SCPs, permission boundaries and several AWS condition keys. `mcpmap` findings are exposure leads, not proof a tool is callable. Each project documents its own limits and roadmap.

## Try them

Each repository has a quick start, a synthetic demo, and a release with prebuilt binaries:

- https://github.com/Amirhosseing/preflight
- https://github.com/Amirhosseing/agent-preflight
- https://github.com/Amirhosseing/trustgate
- https://github.com/Amirhosseing/preflight-detect
- https://github.com/Amirhosseing/agent-identity-graph
- https://github.com/Amirhosseing/agentir
- https://github.com/Amirhosseing/mcpmap
- https://github.com/Amirhosseing/agent-catalog
- https://github.com/Amirhosseing/agentsec — or grab the [`v0.6.0` bundle](https://github.com/Amirhosseing/agentsec/releases/tag/v0.6.0) for linux/darwin (amd64/arm64) or windows/amd64 with per-bundle SBOMs, `checksums.txt` and build-provenance attestations, or pull `ghcr.io/amirhosseing/agentsec:0.6.0` for the web GUI/MCP/CLI in one container

The artifacts flow together: `aig build --mcpmap inventory.json` imports MCPMap inventories as external MCP servers, tools, A2A agents and OAuth metadata nodes (exact-URL entries correlate onto internal nodes), `agent-catalog import` merges MCPMap inventories, AIG snapshots and agent-preflight reports into one agents/MCP/skills catalog, and `preflight-detect scan report.json --format agentir` replays AgentIR report timelines (plus OTLP JSON trace/log exports via `--format otlp`) against the detection catalog. Since then: AIG added a live read-only Kubernetes collector and URL-based MCPMap correlation, AgentIR added a read-only Cursor SQLite parser, a Copilot parser, OCSF export and Ed25519 manifest signing, Preflight Detect added AgentIR/OTLP ingestion and OCSF export, MCPMap added legacy SSE transport plus detached Ed25519 file signing, and `agentsec` added a single CLI + bundle that pins all eight tools. Remaining gaps include live read-only AWS/GitHub collectors, a hash-chained audit log in MCPMap, and a single-binary workspace build (AgentSec is a launcher/distribution layer today, not a monorepo rewrite).
