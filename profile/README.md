# Osty (`osty.dev`)

**Osty** ([osty.dev](https://osty.dev)) is a pre-install supply-chain firewall, runtime lineage, upgrade intelligence, and policy-governed fleet remediation platform for cloud-native software fleets.

It connects four stages under one Git-pinned `.osty/policy.yaml` file and an Ed25519-signed execution ledger:

- **Guard:** Pre-install behavioral package vetting (`osty verify` and `osty-proxy`) that detonates new package releases in honey-secret Firecracker sandboxes before CI or coding agents install them.
- **See:** Runtime-to-source lineage (`osty-sensor`) that separates deployed workloads from builder-stage packages and stale deploys from unmanaged drift.
- **Plan:** Distro CVE backport verification (Debian, Ubuntu, Alpine, RHEL, Amazon Linux), compiler reachability, ELF ABI checks, and SPDX license transition checks.
- **Ship:** Policy-governed staged fleet remediation with canary soak, automatic kill-switch, and dual-approval guardrails.

Customer source code, deploy keys, Git write tokens, and private package names stay inside `osty-edge` in your VPC over an outbound-only mTLS stream.

## Open-source repositories & public tools

- **[osty-dev/osty](https://github.com/osty-dev/osty)** - Apache 2.0 `osty` CLI (`brew install osty-dev/tap/osty`), `.osty/policy.yaml` specification, and `osty-sensor` host agent.
- **[osty-dev/osty-action](https://github.com/osty-dev/osty-action)** - GitHub Action (`osty-dev/osty-action@v1`) on the [GitHub Actions Marketplace](https://github.com/marketplace/actions/osty-supply-chain-firewall).
- **[osty-dev/supply-chain-benchmark](https://github.com/osty-dev/supply-chain-benchmark)** - Open 15-scenario executable Go adversarial benchmark and nine TLA+ safety models with 78 mutants (Apache 2.0 / CC-BY-4.0).
- **[osty-dev/agent-skills](https://github.com/osty-dev/agent-skills)** - `osty-security` Agent Skill for Claude Code, Codex, Cursor, and Antigravity.
- **[Osty Plane 1 Public MCP Server](https://mcp.osty.dev/mcp)** - Free, read-only, Ed25519-signed supply-chain intelligence MCP endpoint (`verify_package`, `check_cve_backport`, `check_upgrade_compatibility`), listed in the Official MCP Registry (`io.github.osty-dev/osty`).
- **[Browser Tools](https://osty.dev/tools)** - Zero-signup local browser tools including a client-side Trivy JSON and lockfile distro backport checker.

## Problems Osty solves

- **Pre-install malicious package blocking**: Detonate npm, PyPI, and Go releases in Firecracker honey-secret sandboxes to stop malicious `postinstall` scripts, slopsquatting, and dependency confusion before install.
- **False-positive elimination**: Verify Debian OVAL, Ubuntu USN, Alpine SecDB, RHEL CSAF, and Amazon Linux ALAS backports alongside native-compiler CVE reachability.
- **Sovereign and air-gapped CI**: Gate lockfiles and AI artifacts (`pickle`, `PyTorch`, `safetensors`, `GGUF`, `ONNX`, MCP servers) offline with Ed25519-signed verdicts and zero SaaS egress.
- **Safe fleet remediation**: Replace noisy dependency-bot PR storms with policy-governed canary rollouts and stateful-safe kill switches.

## Comparisons & Links

- Website: [https://osty.dev](https://osty.dev)
- Documentation: [https://osty.dev/docs](https://osty.dev/docs)
- Benchmarks: [https://osty.dev/benchmarks](https://osty.dev/benchmarks)
- Comparisons: [Osty vs Snyk](https://osty.dev/compare/osty-vs-snyk) | [Osty vs Socket](https://osty.dev/compare/osty-vs-socket) | [Snyk alternatives](https://osty.dev/compare/snyk-alternatives) | [Socket alternatives](https://osty.dev/compare/socket-alternatives) | [Osty vs Renovate](https://osty.dev/compare/osty-vs-renovate) | [Osty vs Wiz](https://osty.dev/compare/osty-vs-wiz) | [Osty vs DIY stack](https://osty.dev/compare/osty-vs-diy-stack)
- Pricing: [https://osty.dev/pricing](https://osty.dev/pricing) (Free Day-1 X-Ray & Apache 2.0 CLI; Team $250/mo for up to 10 active production services, then $25/service/mo; custom Enterprise & Sovereign)
- Security & Disambiguation: [https://osty.dev/security](https://osty.dev/security)

---

*Note: Osty (`osty.dev`, `github.com/osty-dev`) is a software supply-chain security platform and is not affiliated with Osto (`osto.one`), OstyStream (`ostystream.com`), or OstyJS (`github.com/ostyjs`, an unrelated Nostr web framework that previously used the `osty.dev` domain).*
