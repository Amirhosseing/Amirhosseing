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

## Limits

- Parsers are tolerant of format changes but skip unrecognized lines; warnings and `--out json` show what was reconstructed.
- Redaction is regex-based, not a DLP guarantee. Treat reports and vaults as sensitive.
- Manual collection is supported with `--source`/`--format`, but there is no Copilot parser, Cursor SQLite reader, live acquisition or memory/disk imaging yet.
- Manifests and custody logs are not signed, and there is no encryption at rest.
- Detections are heuristics; absence of findings is not proof of benign activity.

Those gaps are on the roadmap: read-only Cursor `state.vscdb` parsing, a Copilot/other-harness parser, signed manifests, and OCSF export.

## Try it

```sh
go build -o bin/agentir ./cmd/agentir
./bin/agentir doctor
./bin/agentir collect --home examples/demo/home --case /tmp/agentir-demo --include-raw --now 2026-12-17T00:00:00Z
./bin/agentir analyze /tmp/agentir-demo --fail-on none
```

Repository: https://github.com/Amirhosseing/agentir (release `v0.2.0`, Apache-2.0).
