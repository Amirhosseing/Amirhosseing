# Testable detections for AI agents: why untested rules are guesses

Detection engineering has a simple standard: a rule is not finished when it looks right in a query editor. It is finished when it fires on an attack trace and stays quiet on a benign trace that looks similar, and when re-running that evidence is a single command.

I built [Preflight Detect](https://github.com/Amirhosseing/preflight-detect) around that idea for AI coding-agent telemetry.

## What it does

Preflight Detect normalizes agent logs into a canonical event model and runs behavioral detections against them. Today it covers:

- **Inputs:** Claude Code project JSONL, Codex CLI rollout JSONL, OpenCode message exports, and generic JSON/JSONL.
- **25 detections** (`PD-001` … `PD-025`) across command execution, credential access, exfiltration, agent/MCP configuration tampering, persistence, prompt injection, cloud metadata access and defense evasion.
- **Single-event and sequence rules.** For example, sensitive file read followed by network egress (`PD-008`) or by an MCP tool call (`PD-009`) within a configurable window per session.
- **Secret redaction by default** before events reach detectors or reports.
- **Reports** in text, JSON, SARIF 2.1.0, OCSF 1.3 Detection Finding events, Markdown and self-contained HTML.

The latest addition is the **OCSF export**: `scan --out ocsf` maps each finding to an OCSF Detection Finding (`class_uid` 2004) with standard severity IDs, deterministic finding UIDs, evidence data and an `unmapped` block for rule ID, tags, references and false-positive notes. That makes the output consumable by OCSF-aware pipelines without throwing away the detection-engineering context.

v0.3.0 adds two more telemetry inputs. `scan report.json --format agentir` ingests an AgentIR investigation report (`agentir.report/v1`) and replays its reconstructed DFIR timeline against Preflight Detect rules — an AgentIR timeline with an SSH key read followed by outbound network triggers `PD-008` on replay. `--format otlp` ingests OTLP JSON trace and log exports: GenAI semantic-convention spans become canonical prompt/model/tool/command/file/network/MCP events, and log records are mapped through the generic normalizer. Both formats are auto-detected from file contents.

## The part that matters: the fixture harness

The repository ships **18 fixtures**: 13 attack traces and 5 benign ones. `preflight-detect test` replays every fixture, compares the triggered rule IDs with the expected set, and fails on missing **or** unexpected findings.

On the included suite that gives:

- 100% rule coverage in fixtures (all 25 rules exercised);
- 0 findings on the benign traces;
- a CI job that runs the replay on Linux, macOS and Windows.

That benign set is not decoration. It includes near-misses that share keywords or tools with attack rules, so tightening or loosening a matcher shows up as a concrete regression.

## Converting rules without lying about coverage

`preflight-detect convert` exports to Sigma-style YAML, KQL and Splunk SPL where the semantics can be represented faithfully. Rules that cannot be represented — sequence correlation, negated combinations — are skipped and listed with reasons instead of being silently approximated. A converted rule that means something different from the original is worse than no conversion.

## Limits

- Detections are heuristics: prompt-injection rules detect language patterns, not intent. Findings are leads, not verdicts.
- Sigma/KQL/Splunk outputs are single-event translations; sequence rules need backend-specific correlation.
- There is no live OTLP collector yet — telemetry must be exported to JSON/JSONL first.
- Redaction covers common secret patterns, not every custom format.

## Try it

```sh
git clone https://github.com/Amirhosseing/preflight-detect.git
cd preflight-detect
go build -o bin/preflight-detect ./cmd/preflight-detect

./bin/preflight-detect doctor
./bin/preflight-detect test --min-coverage 100
./bin/preflight-detect scan ./fixtures/attacks --out ocsf --output findings.ocsf.json --fail-on none
```

Release `v0.4.1` includes cross-platform archives and checksums on the [releases page](https://github.com/Amirhosseing/preflight-detect/releases). Since the launch, v0.4.0 added an opt-in live OTLP JSON receiver (`serve`, loopback by default, bearer token required for non-loopback binds, bounded bodies, stateful sequence correlation), `preflight-detect init` scaffolding, fuzz targets and deterministic mutation testing (`preflight-detect mutate`). v0.4.1 adds CycloneDX SBOMs, keyless cosign signatures, build-provenance attestations, a published JSON Schema (`schemas/`), CodeQL/Scorecard and Homebrew/Scoop/winget manifests. AgentIR report timelines (`--format agentir`) and OTLP JSON traces/logs (`--format otlp`) can also be replayed directly. If you maintain agent telemetry pipelines, contributions of new harness normalizers and benign near-miss traces are the most useful next step.
