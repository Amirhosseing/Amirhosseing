# Finding shadow MCP before attackers do — authorized, passive-first, read-only

MCP servers and A2A agents are appearing outside the perimeter faster than inventories can track them. Most MCP security tooling today scans a server you point it at or inspects a local config. The external question — *what agent endpoints do we expose, and what do they reveal?* — needs a different workflow: scoped, passive-first, authorized and read-only.

[MCPMap](https://github.com/Amirhosseing/mcpmap) is that workflow.

## Scope is a hard gate, not a suggestion

Every command starts from a YAML scope file (`mcpmap.scope/v1`):

- written authorization (`accepted: true`, authorizer, contacts, expiry);
- allowed domains and CIDRs (CIDRs authorize literal IP endpoints only — there is no range sweeping or port scanning);
- explicit endpoints and seeds;
- rate limits and per-host/total request budgets;
- `active_probing: false/true`.

Active traffic needs double opt-in: `active_probing: true` **and** `--active`, and `--plan-only` always wins. Private/loopback addresses need explicit CIDRs *and* `allow_private_addresses: true`; link-local, metadata and multicast addresses are always blocked. Redirects are scope-checked, proxy environment variables are ignored and no credentials or cookies are sent.

## Passive-first discovery

`mcpmap plan` discovers without touching targets: offline `--passive-fixture`, Certificate Transparency (`certspotter`, `crt.sh`) and DNS produce hosts and candidate paths (`/mcp`, OAuth protected-resource/authorization-server metadata, A2A agent cards). The offline demo discovers 2 hosts and 10 candidate assets from its fixture with **0 target requests and 0 findings** — every asset stays in `candidate` state. CI asserts those exact numbers on every push.

## Read-only probing, audited

When active mode is enabled on an authorized engagement, the prober only sends:

- MCP JSON-RPC `initialize` and `tools/list` over Streamable HTTP (following `nextCursor` for up to 5 pages, capped at 200 tools, with repeated-cursor and loop protection), plus a legacy HTTP+SSE handshake (GET event stream → announced same-origin message endpoint → POST `initialize`/`tools/list`, with bounded reads and timeouts; scope `transport: auto|streamable|sse`, fallback only on 404/405/406);
- A2A agent-card metadata GETs;
- OAuth metadata GETs;
- generic HTTP/TLS fingerprint GETs.

**There is no `tools/call` anywhere in the codebase.** Every request goes through one function that enforces scope, per-host/total budgets and rate pacing, and writes to a JSONL audit log; limit refusals are audited too. For example, a discovered host has 5 candidate paths plus optional `tools/list`, which is why the default per-host budget of 6 allows `initialize` + one `tools/list` page; pagination pages consume extra budget or are audited as skipped.

## Findings and inventory

The inventory schema (`mcpmap.inventory/v1`) is deterministic and diffable. Eight rules (`ASM-001` … `ASM-008`) cover:

- unauthenticated MCP tool enumeration;
- high-impact tool names / destructive hints;
- plaintext HTTP agent endpoints;
- unauthenticated A2A skills;
- TLS expiry, name mismatch and self-signed certificates;
- OAuth dynamic client registration;
- new MCP/A2A assets since baseline;
- changed tools/skills/auth state since baseline (the rug-pull signal).

Reports come as text, JSON, Markdown and self-contained HTML; `mcpmap diff` compares saved inventories offline. `mcpmap doctor` runs an offline self-test against local dummy servers and synthetic baseline: **8/8 rule coverage, status OK**, with no public network access.

## Limits

- Findings are exposure leads; unauthenticated `tools/list` does not mean tools are callable.
- No CIDR sweeps, port scans, DNS brute force or auth bypass. No exploitation. Inventories and audit logs can be signed with detached Ed25519 signatures (`mcpmap keygen`/`sign`/`verify`), but scan/diff do not enforce signatures automatically and audit logs are not hash-chained.
- `tools/list` pagination is bounded to 5 pages / 200 tools.
- CT sources are third-party and rate-limited; fixture mode is deterministic.
- You are responsible for having authorization before running active mode. When in doubt, stay in `plan` or `passive`.

## Try it

```sh
go build -o bin/mcpmap ./cmd/mcpmap
./bin/mcpmap doctor
./bin/mcpmap plan --scope examples/plan-scope.yaml \
  --passive-fixture examples/passive-fixture.json --out html --output plan.html
```

v0.5.0 adds a hash-chained audit log (each JSONL entry carries `prev_hash` and `hash`; `mcpmap audit verify` pinpoints the first broken entry and supports `--expect-head`/`--expect-count`), deterministic `diff --out jsonl` events, and opt-in strict signature enforcement (`--require-signature` with `--public-key`) for baselines and signed inventories before any target traffic is sent. v0.5.1 adds CycloneDX SBOMs, keyless cosign signatures, build-provenance attestations, a published JSON Schema (`schemas/mcpmap.inventory.v1.schema.json`), CodeQL/Scorecard and Homebrew/Scoop/winget manifests.

Repository: https://github.com/Amirhosseing/mcpmap (release `v0.5.1`, Apache-2.0).
