# When your coding agent goes rogue: reconstructing what it did, offline

Incident response for AI coding agents has a data problem before it has a detection problem. Claude Code, Codex CLI, OpenCode and Gemini CLI each write different logs in different places. A responder needs to preserve those files without altering them, know whether they changed later, and reconstruct a timeline that can be explained to someone who was not there.

[AgentIR](https://github.com/Amirhosseing/agentir) is an offline DFIR toolkit for that job.

## Evidence first

```sh
agentir collect --home "$HOME" --case cases/laptop-01
agentir verify cases/laptop-01
agentir analyze cases/laptop-01 --out html --output report.html --fail-on none
```

`collect` is read-only. It copies artifacts into a case directory, writes a SHA-256 manifest and appends every action to a JSONL custody log (`case_created`, `artifact_collected`, `manifest_written`). Cursor raw artifacts (`state.vscdb`, logs) are collected only with `--include-raw` for preservation — AgentIR does not query SQLite yet and marks them as raw.

`verify` recomputes hashes, flags unlisted files and fails closed. `analyze` automatically verifies a case directory before parsing; tampered evidence stops analysis.

## Timeline and detections

Parsers cover Claude Code sessions/history, Codex rollouts/history, OpenCode message exports, Gemini CLI session exports and a generic JSON/JSONL schema. Events are normalized to commands, file reads/writes, network calls, MCP calls, prompts, model output and errors. Secret redaction is on by default; originals in the vault never change.

`detect` contains **14 forensic detections (`IR-001` … `IR-014`)**, including credential access followed by network or MCP egress sequences, cloud metadata access, defense evasion, data staging and persistence.

The synthetic demo case shows the full flow:

- 11 evidence artifacts, hashed and verified;
- 48 canonical events across 6 sessions;
- 26 findings: 8 critical, 15 high, 3 medium;
- **14/14 detection coverage**, with **0 findings on the included benign near-miss session**.

Reports render as text, JSON, JSONL, self-contained HTML and Markdown.

## New: JSONL timeline export

The v0.2.0 release adds `analyze --out jsonl` (alias `ndjson`): one canonical, chronologically sorted, redacted and clipped event object per line, ready for SIEM or timeline ingestion. On the demo that is 48 lines, one per event. `--no-timeline` produces empty JSONL; findings stay in the JSON/HTML/Markdown reports.

```sh
agentir analyze cases/laptop-01 --out jsonl --output timeline.jsonl --fail-on none
```

## New: signed manifests

SHA-256 hashes catch changed evidence only if the manifest itself is trusted. v0.3.0 adds Ed25519 manifest signing:

```sh
agentir keygen --private agentir-private.pem --public agentir-public.pem
agentir sign cases/laptop-01 --key agentir-private.pem
agentir verify cases/laptop-01 --public-key agentir-public.pem
agentir analyze cases/laptop-01 --public-key agentir-public.pem --fail-on high
```

`sign` writes a detached `manifest.json.sig` with key ID, signing time, manifest SHA-256 and an Ed25519 signature over the raw manifest bytes. `verify --public-key` fails on a changed manifest, wrong key, unsupported schema or invalid signature; `analyze --public-key` refuses the case and records `signature_verified`/`signature` in its JSON report. The custody log itself is not signed yet.

v0.5.0 adds two more harness parsers and OCSF output (v0.4.0): a read-only Cursor `state.vscdb` SQLite parser (immutable mode, chat/composer `ItemTable` rows only, logs and other tables untouched), a GitHub Copilot CLI parser (`~/.copilot/session-state/events.jsonl`, wrapped and SDK-style exports), and `agentir analyze --out ocsf` for OCSF 1.3 Detection Finding export.

AgentIR timelines can also be replayed by Preflight Detect: export `agentir analyze ... --out json` and run `preflight-detect scan report.json --format agentir` to apply detection rules across the reconstructed timeline.

## Limits

- Parsers are tolerant of format changes but skip unrecognized lines; warnings and `--out json` show what was reconstructed.
- Redaction is regex-based, not a DLP guarantee. Treat reports and vaults as sensitive.
- Cursor parsing covers `state.vscdb` `ItemTable` chat/composer rows only; Cursor logs, `cli.json`, terminal history and non-chat tables are not parsed. Copilot parsing covers CLI event streams and SDK-style message arrays, not VS Code extension logs. There is no live acquisition or memory/disk imaging yet.
- Manifests can be signed with Ed25519; the custody log itself is not signed yet, and there is no encryption at rest.
- Detections are heuristics; absence of findings is not proof of benign activity.

Those gaps are on the roadmap: read-only Cursor `state.vscdb` parsing, a Copilot/other-harness parser, signed manifests, and OCSF export.

## Try it

```sh
go build -o bin/agentir ./cmd/agentir
./bin/agentir doctor
./bin/agentir collect --home examples/demo/home --case /tmp/agentir-demo --include-raw --now 2026-12-17T00:00:00Z
./bin/agentir analyze /tmp/agentir-demo --fail-on none
```

v0.6.0 adds OTel GenAI span/log ingestion (`--format otel`), Windows forensic inputs (PSReadLine `ConsoleHost_history.txt` and `wevtutil`/`Get-WinEvent` JSON or XML event logs), multi-machine case merge (`agentir merge`, with deduplication and custody entries) and client-side text/severity/agent/event filters in the offline HTML report. v0.6.1 adds CycloneDX SBOMs, keyless cosign signatures, build-provenance attestations, a published JSON Schema (`schemas/`), CodeQL/Scorecard and Homebrew/Scoop/winget manifests. Sigma-lite and YARA-lite rule evaluation remain roadmap items.

Repository: https://github.com/Amirhosseing/agentir (release `v0.6.1`, Apache-2.0).
