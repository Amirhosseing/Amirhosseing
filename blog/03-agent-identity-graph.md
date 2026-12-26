# Who can your agent become? Mapping non-human identity blast radius

Ask a simple question about an agentic platform: *which agents or credentials can reach an administrative role, a production resource or a secret?* Answering it usually means hopping between a GitHub manifest, an AWS account export, Kubernetes RBAC and usage logs — mentally joining them into paths nobody has written down.

[Agent Identity Graph](https://github.com/Amirhosseing/agent-identity-graph) (`aig`) does that join offline and makes every path explainable.

## What it builds

`aig build` imports read-only exports:

- GitHub/agent manifests (agents, MCP servers, tools, workflows, credentials, grants);
- AWS IAM users, roles, policies, trust policies and resources;
- Kubernetes RBAC (ServiceAccounts, Users, Groups, Roles, ClusterRoles, bindings);
- `agent-preflight` JSON reports;
- usage events (granted vs used).

It expands wildcards scoped by provider and cluster and writes one deterministic snapshot. On the included demo that is **44 nodes, 56 edges and 7 usage events**.

Then `aig analyze` runs 10 path queries (`AIG-001` … `AIG-010`) covering admin-role reachability, secret and production reachability, public trust, cross-account assumption, credential exposure, unused credentials and MCP/tool reach. The demo exercises **10/10 queries** and produces **22 findings: 13 critical, 6 high, 3 medium** — each with the full path, edge evidence, explanation and fix.

## Snapshot integrity

Snapshots can be signed with Ed25519:

```sh
aig snapshot keygen --private aig-private.pem --public aig-public.pem
aig snapshot sign snapshot.json --key aig-private.pem
aig analyze snapshot.json --public-key aig-public.pem --sig snapshot.json.sig \
  --out sarif --output aig.sarif --fail-on high
```

Analysis with `--public-key` verifies the signature first and refuses to run on a tampered or unsigned snapshot. Unverified offline work remains available without the flag.

## New: Neo4j Cypher export

The v0.2.0 release adds `aig export`:

```sh
aig export snapshot.json --format cypher --output aig.cypher
cypher-shell -f aig.cypher
```

The script is deterministic and idempotent: `MERGE` for every node with typed labels, relationships with upper-snake-case types, usage-event nodes, node/edge properties, proper string escaping, and sorted output for clean diffs. On the demo it emits 44 node merges, 56 relationship merges and 7 usage-event nodes. `--format json` re-emits the canonical snapshot. Both formats accept `--public-key`/`--sig`.

## New: import external MCPMap inventories

v0.3.0 adds `aig build --mcpmap inventory.json` for MCPMap's `mcpmap.inventory/v1` format. External MCP servers and their discovered tools (with read-only/destructive hints and `exposes` edges), A2A agents (skills, security schemes) and OAuth metadata resources are added to the graph. Assets MCPMap observed reachable are marked `internet_exposed`; candidates stay unexposed. Imported nodes use `mcpmap-`-prefixed IDs so an external endpoint named "docs" is never silently merged with an internal `mcp:docs` node.

```sh
aig build --github examples/demo/github.json --aws examples/demo/aws.json \
  --mcpmap ../mcpmap/inventory.json --generated-at 2026-12-17T00:00:00Z -o snapshot.json
```

This is an inventory bridge, not automatic correlation: cross-linking external endpoints to internal agents, roles or resources needs additional evidence and is the next integration step.

## What it does not do

- No live cloud API calls: exports are the trust boundary.
- IAM/Kubernetes evaluation is simplified. Explicit `Allow` actions/resources, trust principals and conditions are captured; `Deny`, `NotAction`, SCPs, permission boundaries and condition solving are not.
- Role chaining comes from trust-policy principals and explicit references, not a full IAM policy engine.
- No persistent server, live Neo4j sync or web UI; export produces a reviewable Cypher script.
- Heuristic path queries can report multiple findings for one resource; findings are investigative leads.

## Try it

```sh
go build -o bin/aig ./cmd/aig
./bin/aig doctor
./bin/aig analyze examples/demo/snapshot.json --out html --output report.html --fail-on none
./bin/aig export examples/demo/snapshot.json --format cypher --output aig.cypher
```

v0.4.0 adds the first live read-only collector, `aig collect k8s` (GET-only requests to the Kubernetes API for ClusterRoles, Roles, bindings and ServiceAccounts; emits a `--k8s` export). v0.5.0 adds `aig export --sign-key PRIV` to write a detached Ed25519 signature (`aig.file-signature/v1`) for exported Cypher/JSON files. MCPMap assets whose URL exactly matches an internal MCP server/agent are now correlated onto that node automatically.

v0.6.0 adds snapshot drift (`aig diff`, with `--fail-on-drift`/`--fail-on-risk` gates), unused-grant analysis (`AIG-011`, which raises the catalog to 11 path queries; the demo now reports 42 findings including 20 unused grants) and `aig least-privilege`, which emits deterministic Terraform/JSON proposals (scoping admin policies, pruning unused actions and removing unused grants). v0.6.1 adds CycloneDX SBOMs, keyless cosign signatures, build-provenance attestations, a published JSON Schema (`schemas/agent-identity-graph.v1.schema.json`), CodeQL/Scorecard and Homebrew/Scoop/winget manifests. Live read-only AWS/GitHub collectors and multi-hop attribution remain roadmap items.

Repository: https://github.com/Amirhosseing/agent-identity-graph (release `v0.6.1`, Apache-2.0).
