<!-- markdownlint-disable MD013 MD033 MD036 MD041 -->
<!-- A centred header needs inline HTML, a banner image and badge
     lines past 80 columns, so those four rules are off for this file.
     The prose below the header still wraps at 80. -->
<!-- SPDX-FileCopyrightText: Tekmora contributors -->
<!-- SPDX-License-Identifier: EUPL-1.2 -->
<div align="center">

  <picture>
    <source media="(max-width: 540px)" srcset="tekmora-phone.png">
    <img src="tekmora-wide.png" alt="Tekmora — open tools for building software with AI agents, evidence before compute" width="100%">
  </picture>

Tekmora makes open tools for building software with AI agents, where a claim counts only with evidence.

[![20 Watts release](https://img.shields.io/github/v/release/tekmora/20-watts-was-enough?sort=semver&filter=v*&label=20%20Watts)](https://github.com/tekmora/20-watts-was-enough/releases)
[![20 Watts checks](https://github.com/tekmora/20-watts-was-enough/actions/workflows/ci.yml/badge.svg)](https://github.com/tekmora/20-watts-was-enough/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-EUPL--1.2-3b82f6?style=for-the-badge&labelColor=111a35)](https://github.com/tekmora/.github/blob/main/LICENSE)

  [Discord](https://discord.gg/xrNmh56vb7) · [Standards](https://github.com/tekmora/.github/blob/main/AGENTS.md) · [Plurano](https://github.com/plurano) · [GitHub Sponsors](https://github.com/sponsors/lusoris) · [Ko-fi](https://ko-fi.com/lusoris)

</div>

## Start here

- **Govern a repository for coding agents:** compile one `AGENTS.md` and run
  machine checks with [Praetor](https://tekmora.github.io/praetor/).
- **Run the Codacy MCP server in a container:** copy the command from
  [mcp-images](https://tekmora.github.io/mcp-images/getting-started/); it names
  the image version.
- **Install a hardened Linux kernel:** verify the signed checksums for the
  [Nucleus](https://tekmora.github.io/nucleus/) Debian packages before installing.
- **Share a GPU between models:** preview [QDO](https://tekmora.github.io/qdo/)
  to see how it drains pending requests before a model swap.

## Projects

### Agents and governance

- [**praetor**](https://tekmora.github.io/praetor/) · *in development*<br>
  Governance engine for repositories (Go): compiles one `AGENTS.md` for several coding clients and runs machine checks; no release yet.

- [**epitrop**](https://tekmora.github.io/epitrop/) · *early releases*<br>
  Agent runtime and task-graph engine (Go) with a signed job event log ([`internal/eventlog`](https://github.com/tekmora/epitrop/tree/main/internal/eventlog)).

- [**diallak**](https://tekmora.github.io/diallak/) · *early releases*<br>
  Community bot (Go) that answers questions with cited sources ([design record](https://github.com/tekmora/diallak/blob/main/docs/adr/0003-answer-pipeline.md)); not live yet.

- [**ActaSig**](https://tekmora.github.io/actasig/) · *in development*<br>
  Packages task evidence for review and checks whether a decision covers the recorded work.

### Knowledge

- [**knowledge**](https://tekmora.github.io/knowledge/) · *in development*<br>
  Inventory indexer, signed registry and MCP retrieval. No release yet.

- [**mcp-images**](https://tekmora.github.io/mcp-images/) · *released*<br>
  Container images of third-party MCP servers; one image so far, for Codacy.

### Model serving and GPUs

- [**QDO**](https://tekmora.github.io/qdo/) · *in development*<br>
  Drains queued requests before swapping language models on a GPU.

- [**Cordana Gateway**](https://tekmora.github.io/gateway/) · *in development*<br>
  Lets agents inspect a LiteLLM proxy through a fixed set of read-only queries.

- [**XeVisor**](https://tekmora.github.io/xevisor/) · *in development*<br>
  Reports Intel Xe GPU memory use to Prometheus and can limit memory per container.

- [**Nodavia**](https://tekmora.github.io/nodavia/) · *design proposal*<br>
  Proposes a way for workstations to lend idle GPU time to a Kubernetes queue and reclaim it when local work resumes.

### Operating system

- [**Aegis-OS**](https://tekmora.github.io/Aegis-OS/) · *in development*<br>
  Image-based Linux. No release, product image or hardware boot yet.

- [**nucleus**](https://tekmora.github.io/nucleus/) · *released*<br>
  Builds hardened Linux kernels for `imago` and signs the checksums of the Debian packages.

- [**imago**](https://tekmora.github.io/imago/) · *in development*<br>
  Hardened OS image forge on Ubuntu 26.04.

### Research

- [**20-watts-was-enough**](https://www.cordana.dev/) · *released*<br>
  Research blueprint for energy-efficient AI.

### How they relate

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'ui-sans-serif, Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '15px', 'primaryColor': '#111a35', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#3b82f6', 'lineColor': '#3b82f6', 'edgeLabelBackground': '#111a35', 'tertiaryColor': '#0b1020'}}}%%
flowchart TD
classDef input fill:#0b1020,stroke:#06b6d4,stroke-width:2px,color:#e2e8f0
classDef step fill:#111a35,stroke:#3b82f6,stroke-width:2px,color:#e2e8f0
classDef decide fill:#111a35,stroke:#8b5cf6,stroke-width:2px,color:#e2e8f0
praetor["praetor<br/>repository governance"]:::decide
repos["Tekmora repositories<br/>compiled AGENTS.md"]:::step
nucleus["nucleus<br/>Linux kernel packages"]:::input
imago["imago<br/>hardened OS images"]:::step
knowledge["knowledge<br/>inventory and signed registry"]:::input
mcp["MCP retrieval"]:::step
praetor -->|checks| repos
repos ~~~ nucleus
nucleus -->|kernels go into| imago
imago ~~~ knowledge
knowledge -->|serves facts over| mcp
```

## Names

- **Tekmora** (*TEK-mo-ra*): Greek *tekmor*, a set goal and the sign that shows
  the way to it.
- **Praetor** (*PREE-tor*): Latin *praetor*, a Roman magistrate whose rulings
  set legal precedent.
- **Epitrop** (*eh-PEE-trop*): Greek *epitropos*, appointed trustee.
- **Diallak** (*dee-AHL-lak*): Greek *diallaktes*, impartial mediator.
- **ActaSig** (*AK-tah-sig*): Latin *acta*, recorded proceedings, plus *signature*.
- **QDO** (*cue-dee-oh*): Queue-Drain Optimizer.
- **Cordana Gateway** (*kor-DAH-nah GATE-way*): the Cordana name in
  [`cordana-litellmctl`](https://github.com/tekmora/gateway/tree/main/tools/cordana-litellmctl)
  paired with *gateway*, the access point for inspecting a LiteLLM proxy.
- **XeVisor** (*zee-VY-zor*): the Intel Xe driver name paired with *visor*.
- **Nodavia** (*noh-DAH-vee-ah*): *node* and Latin *via*, a route.

## Contribute

- **Questions and ideas:** join Discussions in
  [praetor](https://github.com/tekmora/praetor/discussions),
  [epitrop](https://github.com/tekmora/epitrop/discussions),
  [diallak](https://github.com/tekmora/diallak/discussions),
  [Aegis-OS](https://github.com/tekmora/Aegis-OS/discussions),
  [nucleus](https://github.com/tekmora/nucleus/discussions) or
  [imago](https://github.com/tekmora/imago/discussions), or
  [Discord](https://discord.gg/xrNmh56vb7). For
  [knowledge](https://github.com/tekmora/knowledge/issues),
  [mcp-images](https://github.com/tekmora/mcp-images/issues) and
  [20-watts-was-enough](https://github.com/tekmora/20-watts-was-enough/issues),
  open an issue.
- **Security:** report vulnerabilities privately through the security advisories
  of [praetor](https://github.com/tekmora/praetor/security/advisories/new),
  [epitrop](https://github.com/tekmora/epitrop/security/advisories/new),
  [diallak](https://github.com/tekmora/diallak/security/advisories/new),
  [knowledge](https://github.com/tekmora/knowledge/security/advisories/new),
  [mcp-images](https://github.com/tekmora/mcp-images/security/advisories/new),
  [imago](https://github.com/tekmora/imago/security/advisories/new) or
  [20-watts-was-enough](https://github.com/tekmora/20-watts-was-enough/security/advisories/new).
  For any other Tekmora project, use the
  [praetor form](https://github.com/tekmora/praetor/security/advisories/new) and
  name the project.
- **Code of conduct:** all community spaces follow the
  [Code of Conduct](https://github.com/tekmora/.github/blob/main/CODE_OF_CONDUCT.md).

## Support

Sponsor the work on [GitHub Sponsors](https://github.com/sponsors/lusoris) or
[Ko-fi](https://ko-fi.com/lusoris) in any amount; sponsorship buys no support
or priority.

## Upstream and licence

Shared libraries live at [Plurano](https://github.com/plurano). Licence:
EUPL-1.2 ([`LICENSE`](https://github.com/tekmora/.github/blob/main/LICENSE)).

[![HISS-21](https://img.shields.io/badge/Standards-HISS--21-06b6d4?style=for-the-badge&logo=nasa&labelColor=111a35)](https://github.com/tekmora/.github/blob/main/AGENTS.md)
[![Conventional Commits](https://img.shields.io/badge/Commits-Conventional-8b5cf6?style=for-the-badge&logo=conventionalcommits&logoColor=white&labelColor=111a35)](https://www.conventionalcommits.org/en/v1.0.0/)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-8b5cf6?style=for-the-badge&logo=githubsponsors&logoColor=white&labelColor=111a35)](https://github.com/sponsors/lusoris)
[![Ko-fi](https://img.shields.io/badge/Support-Ko--fi-8b5cf6?style=for-the-badge&logo=kofi&logoColor=white&labelColor=111a35)](https://ko-fi.com/lusoris)
