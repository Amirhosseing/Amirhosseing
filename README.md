<div align="center">

# Amirhossein Ghasemi

**Security tooling · attack surface management · Go / Python / TypeScript**

I build reconnaissance and security automation, and contribute upstream fixes to the
projects I use — reproduced first, regression-tested, and shipped as focused pull requests.

[Featured project](#featured-project) · [Merged contributions](#selected-merged-contributions) · [Open pull requests](#open-pull-requests)

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>

---

## Focus

- **Attack surface management** — asset discovery, DNS/TLS/HTTP fingerprinting, and evidence-backed findings.
- **Security automation** — scanners, CI security workflows, and the glue that makes them usable.
- **Upstream maintenance** — fixing real bugs in the security and developer tools I depend on.

## Selected merged contributions

| Project | Contribution |
|:--|:--|
| **[AFFiNE](https://github.com/toeverything/AFFiNE)** | [#16057](https://github.com/toeverything/AFFiNE/pull/16057) fixed self-referencing database backlinks and `databaseName` parsing; [#16062](https://github.com/toeverything/AFFiNE/pull/16062) released a transient document reference in `ensureDocLoaded` |
| **[Goiabada](https://github.com/leodip/goiabada)** | [#1164](https://github.com/leodip/goiabada/pull/1164) enforced the client-secret policy during first-start bootstrap, so seeding, recovery, and the Admin API share one rule |
| **[secureflow](https://github.com/clubpay/secureflow)** | [#29](https://github.com/clubpay/secureflow/pull/29) stopped secret and input expansion inside `run:` scripts in reusable security workflows |
| **[pqc-atlas](https://github.com/cy83rc0llect0r/pqc-atlas)** | [#1](https://github.com/cy83rc0llect0r/pqc-atlas/pull/1) fixed three SSH algorithm-classification bugs; [#4](https://github.com/cy83rc0llect0r/pqc-atlas/pull/4) added LDAP StartTLS probing; [#5](https://github.com/cy83rc0llect0r/pqc-atlas/pull/5)–[#7](https://github.com/cy83rc0llect0r/pqc-atlas/pull/7) repaired report generation and cross-platform tests |
| **[ARTEX](https://github.com/BaaRai/ARTEX)** | [#847](https://github.com/BaaRai/ARTEX/pull/847) pinned task DNS servers on the egress proxy; [#906](https://github.com/BaaRai/ARTEX/pull/906) resolved sandbox container-name conflicts; [#996](https://github.com/BaaRai/ARTEX/pull/996) added an operator waiver for goals |

## Featured project

### [recon-pipeline](https://github.com/Amirhosseing/recon-pipeline)

An automated attack surface management platform that orchestrates a 13-stage
reconnaissance pipeline — subdomain discovery, DNS resolution, CDN filtering, port
scanning, TLS/HTTP probing, crawling, vhost/SNI discovery, vulnerability scanning, and
screenshots — behind a Flask UI with live WebSocket progress, MongoDB persistence,
resumable scans, Telegram alerts, and optional LLM-assisted triage.

`Python` · `Flask` · `MongoDB` · `Docker` · `Nuclei` · `WebSockets`

## Open pull requests

Current work across cloud, runtime, and application security:

- **[Checkov](https://github.com/bridgecrewio/checkov/pull/7930)** — CKV_AWS_334 must read the ECS `privileged` field, not the non-existent `privilege` key.
- **[Tetragon](https://github.com/cilium/tetragon/pull/6269)** — replace an unparseable pid file instead of blocking startup.
- **[Kata Containers](https://github.com/kata-containers/kata-containers/pull/14690)** — copy Firecracker block-device cache options through the runtime.
- **[Gitleaks](https://github.com/gitleaks/gitleaks/pull/2430)** — reject multiple paths for the `dir` command instead of silently ignoring one.
- **[Goiabada](https://github.com/leodip/goiabada/pull/1181)** — apply the client-secret rule at startup.

## Toolbox

- **Languages** — Go, Python, TypeScript, SQL
- **Security** — Nuclei, Nmap, httpx, subfinder, TLS/HTTP fingerprinting, OAuth2 / OIDC
- **Platform** — Linux, Docker, Kubernetes, GitHub Actions, PostgreSQL, MongoDB

## How I work

Reproduce the bug. Add the failing test. Keep the patch small. Explain the trade-off in
the pull request. That is the standard I hold my own tools to as well.

---

<div align="center">
  <sub>Open to collaboration on security tooling, attack surface management, and developer-facing security.</sub>
</div>
