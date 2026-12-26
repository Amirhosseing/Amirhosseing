# Your repo can become admin: auditing GitHub OIDC trust into AWS

zizmor checks the workflow. IAM Access Analyzer checks the role. Almost nothing joins the two end to end.

That gap is where [TrustGate](https://github.com/Amirhosseing/trustgate) lives: it parses GitHub Actions workflows plus Terraform/CloudFormation AWS IAM, models the OIDC claims GitHub actually issues, and proves which workflow job can assume which role — then generates the least-privilege trust policy diff.

## Three ways this goes wrong

**1. Fork PR becomes administrator.** A workflow runs on `pull_request_target` with `id-token: write` and calls `configure-aws-credentials`. The role trust allows `repo:acme/payments:pull_request`, and the role has `AdministratorAccess`. TrustGate's `fork-pr-admin` example reports `TG-003` (critical) and `TG-010` (critical), with the path:

```text
repo:acme/payments → workflow:.github/workflows/pr.yml → job:deploy-preview
→ subject:repo:acme/payments:pull_request (pull_request_target)
→ role:arn:aws:iam::111122223333:role/pr-admin (trust statement #1)
```

**2. Wildcard subject, no audience, unprotected environment.** The `wildcard-sub` example trusts `StringLike repo:acme/payments:*` without an `aud` condition, attaches `s3:*` on the bucket path, grants workflow-level `id-token: write` to a job that never assumes a role, and deploys from an environment with no protection rules. That is five findings: `TG-001` high, `TG-008` high, `TG-002` medium, `TG-005` medium, `TG-004` low. The fix plan suggests an exact `environment:prod` subject with `aud: sts.amazonaws.com` and job-level permissions.

**3. Cross-account role chain.** The `cross-account-chain` example has a CI role in account `111122223333` whose identity policy allows `sts:AssumeRole` on `arn:aws:iam::222233334444:role/prod-admin`. That role trusts the CI role and carries `AdministratorAccess`. TrustGate reports `TG-006` critical (chain), `TG-007` medium (cross-account trust) and `TG-010` high.

## How it works

- **Parsers** for GitHub Actions (triggers, branches/tags, permissions, environments, OIDC steps), Terraform HCL (`aws_iam_role`, `jsonencode`, heredocs, common `data.aws_iam_policy_document` blocks, attachments) and CloudFormation JSON/YAML IAM resources.
- **Subject derivation**: `push` refs, tags, `pull_request`/`pull_request_target`, `environment:<name>`, `schedule`, `release`, reusable-workflow calls.
- **Trust matching** with `StringEquals`, `StringLike`, ignore-case, `ForAnyValue`/`ForAllValues` and `IfExists` classification, wildcard matching and exact glob intersection.
- **10 checks (`TG-001` … `TG-010`)**: wildcard subject, audience, fork-PR exposure, unused `id-token`, over-broad policies, role chaining, cross-account trust, unprotected environment, stale branch trust, admin policy attachment.
- **Explainable findings**: every finding carries an identifier, path, evidence and recommendation; `trustgate explain <id>` prints the whole chain.
- **Fix generator**: review-only unified diffs for role trust policies (preserving non-GitHub statements), plus job-level permission guidance. It never edits files.
- **Outputs**: text, JSON, SARIF 2.1.0, Markdown, Mermaid graph; a composite GitHub Action; and an optional read-only `trustgate context` command that fetches branches and environment protection rules so `TG-008`/`TG-009` have real evidence.

## Safety and honesty

`scan`, `explain`, `graph`, `fix` and `doctor` are fully offline and need no cloud credentials. There is no network import in the parser or analysis packages. The `context` command is the only networking path and performs `GET` requests only. File sizes and YAML alias expansion are bounded because it is designed to run on fork pull requests.

The limits are documented too: GitHub Actions + AWS only in v0.1; offline IaC only (no live AWS import, drift, SCPs or permission boundaries); Terraform variables and CloudFormation `Fn::Sub` documents are not evaluated and produce warnings or `TrustError`; job `if:` conditions and repository rulesets are not modeled. Findings are static reachability leads.

## Try it

```sh
go build -o bin/trustgate ./cmd/trustgate
./bin/trustgate doctor                       # 10/10 rules, benign fixture: 0 findings
./bin/trustgate scan examples/fork-pr-admin --repo acme/payments \
  --context examples/fork-pr-admin/context.json
./bin/trustgate explain TG-003-f122fe59 --root examples/fork-pr-admin \
  --repo acme/payments --context examples/fork-pr-admin/context.json
./bin/trustgate fix examples/wildcard-sub --repo acme/payments \
  --context examples/wildcard-sub/context.json
```

Since the launch, v0.2.0 added Terraform variable/local resolution, CloudFormation `Fn::Sub` evaluation, same-repository reusable workflow resolution (with cycle detection), and `scan --baseline` with SARIF `partialFingerprints` so only new findings fail CI. v0.2.1 adds CycloneDX SBOMs, keyless cosign signatures, build-provenance attestations, a published JSON Schema (`schemas/`), CodeQL/Scorecard and Homebrew/Scoop/winget manifests. Built-in policy profiles and `--changed-only` remain on the roadmap.

Repository: https://github.com/Amirhosseing/trustgate (release `v0.2.1`, Apache-2.0).
