# Linggar Bhakti Pratama

I build automation that other people can actually run: test frameworks, a test-automation platform,
desktop RPA, the AI layer that triages the failures, and the infrastructure that ships and watches
all of it.

Indonesia · [LinkedIn](https://www.linkedin.com/in/linggarbp/)

## SDET / test automation

Each repo below is a standalone reference for how a suite is put together, and each one has CI that
runs it instead of only type-checking it.

| Repo | What |
| --- | --- |
| [playwright-testing](https://github.com/linggarbp/playwright-testing) | Playwright + Cucumber (BDD) in TypeScript. Page objects shared by two runners, tag-driven selection, per-step failure evidence, CI that dry-runs the Gherkin so an undefined step fails the build. |
| [appium-testing](https://github.com/linggarbp/appium-testing) | Cucumber + WebdriverIO 9 + Appium 3 for Android. One session abstraction owns capabilities and waits; screenshots and the UI hierarchy are captured on failure, not on every run. |
| [newman-testing](https://github.com/linggarbp/newman-testing) | Postman collection plus a programmatic Newman runner. One folder is one scenario, one JSON report each, exit codes 0 / 1 / 2 so CI can tell a failed assertion from a broken run. |
| [k6-testing](https://github.com/linggarbp/k6-testing) | Grafana k6 performance toolkit with zero runtime dependencies. Pure core under `node:test`, thin k6 adapter, checked requests and an errors rate you can threshold directly. |
| [ARO](https://github.com/linggarbp/ARO) | The platform they plug into: suites from a bundle or a Git clone, `docker run` on a worker, a device farm leasing real Android devices, run history and evidence. |

## RPA

[rpa-testing](https://github.com/linggarbp/rpa-testing) - desktop automation in Node: a JSON workflow
format, an engine driving the real screen (UIA / fuzzy / image / anchor targeting), a Studio that runs
in the browser, and a robot client speaking Aro's dispatch protocol unchanged. Built on the open
nut.js lineage as one of three swappable backends, so the desktop lane stays maintained instead of
rented.

## Gen AI / ML engineering

| Repo | What |
| --- | --- |
| [knowledge-base](https://github.com/linggarbp/knowledge-base) | MCP server over Qdrant. Dense `bge-m3` plus BM25 sparse, RRF fusion, cross-encoder rerank; OCR ingest for PDF, Office and images; project-scoped tokens so one workspace cannot read another's documents. |
| ARO AI layer | Per-project chat / vision / embeddings / rerank credentials, no deployment-wide key and no default vendor. The exploratory agent sends a screenshot with every decision and heals its own locators from screenshot plus DOM. |
| [hiotey-platform](https://github.com/linggarbp/hiotey-platform) | IoT platform with an edge gateway: TensorFlow anomaly model served as TFLite over sensor telemetry, LLM router, RAG pipeline over Qdrant. |

## DevOps / DevSecOps

| Repo | What |
| --- | --- |
| [infra](https://github.com/linggarbp/infra) | One-operator platform. Terraform for tunnel, DNS and Cloudflare Access; Caddy as the only ingress; Ansible for node bootstrap plus drift, gate and remediation timers; Prometheus, Loki and VictoriaMetrics; sops/age secrets; a Rust fleet control plane. `make check` gates every change. |
| [ARO](https://github.com/linggarbp/ARO) | Jenkins pipeline where a green `main` deploys dev by default, dev and prod as separate compose stacks, a preflight that refuses placeholder secrets before a deploy can start. |
| hiotey-platform | Tag-triggered multi-arch builds to GHCR with `govulncheck` and `gosec` in CI. |

## Cyber security

[ARO security review](https://github.com/linggarbp/ARO/blob/main/docs/SECURITY.md) - 44 findings, each
tagged with its OWASP category, every critical, high and medium fixed, 31 accepted risks written down
with the reason instead of left silent. Found by probing the running system, not by grepping it:
stored XSS in the run views, a login rate limit that was dead code at runtime, SSRF through
admin-set integration URLs, a shell-injected `docker run` that reached the host socket, a live shell
token written to nginx's access log. Every fix ships with the test that fails on the old shape.

## Stack

    languages     C# / .NET, TypeScript, Go, Python, Java, Rust, Bash
    testing       Playwright, Appium, WebdriverIO, Cucumber, Selenium, Postman / Newman, k6, NUnit, xUnit
    infra         Docker, Compose, Kubernetes (k3s), Jenkins, GitHub Actions, Terraform, Ansible
    edge          Caddy, Cloudflare Tunnel and Access, nginx
    observability Prometheus, Grafana, Loki, VictoriaMetrics
    data          Postgres, Redis, Qdrant, SQLite, Cloudflare R2
    ai            per-project LLM / vision / embedding / rerank endpoints, MCP, TFLite

## How I work

- Verification means deployed and probed, not a green unit test.
- A bug is fixed at the root, once, in the shared code.
- Docs are the contract. When a doc and the code disagree, both get fixed in the same commit.
