<!-- markdownlint-disable MD013 MD033 MD036 MD041 -->
<!-- A centred header needs inline HTML, a banner image, a bold tagline and
     badge lines past 80 columns, so those four rules are off for this file.
     Same directive style as golusoris/.github. The prose below still wraps at
     80. -->
<!-- SPDX-FileCopyrightText: Tekmora contributors -->
<!-- SPDX-License-Identifier: EUPL-1.2 -->
<div align="center">

  <img src="tekmora-readme-banner.svg" alt="Tekmora — open tools for building software with AI agents, evidence before compute" height="120" />

  <!-- README-STANDARD badge block: one group, fixed order (VMAFx docs/README-STANDARD.md) -->
  <!-- 4 standards -->
  [![HISS-21](https://img.shields.io/badge/Standards-HISS--21-06b6d4?style=for-the-badge&logo=nasa&labelColor=111a35)](https://github.com/tekmora/.github/blob/main/AGENTS.md)
  [![Conventional Commits](https://img.shields.io/badge/Commits-Conventional-8b5cf6?style=for-the-badge&logo=conventionalcommits&logoColor=white&labelColor=111a35)](https://www.conventionalcommits.org/en/v1.0.0/)
  <!-- 5 licence -->
  [![License](https://img.shields.io/badge/License-EUPL--1.2-3b82f6?style=for-the-badge&labelColor=111a35)](https://github.com/tekmora/.github/blob/main/LICENSE)
  <!-- 6 support -->
  [![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-8b5cf6?style=for-the-badge&logo=githubsponsors&logoColor=white&labelColor=111a35)](https://github.com/sponsors/lusoris)
  [![Ko-fi](https://img.shields.io/badge/Support-Ko--fi-8b5cf6?style=for-the-badge&logo=kofi&logoColor=white&labelColor=111a35)](https://ko-fi.com/lusoris)

  **Evidence before compute.**

  *Open tools for building software with AI agents, where a claim counts only with evidence behind it.*

  **Community:** [Discord](https://discord.gg/xrNmh56vb7)

</div>

Tekmora is the GitHub organisation for these tools: an agent runtime and a
community bot today, with more projects on their way here.

---

## Why Tekmora

Agents make claims fast: a test passes, a change is safe, a task is done.
Tekmora tools aim to tie each such claim to evidence that anyone can check
again. Epitrop records every job event and side-effect claim in a signed event
log ([`internal/eventlog`](https://github.com/tekmora/epitrop/tree/main/internal/eventlog)),
and Diallak answers with cited excerpts from the project documentation
([ADR-0003](https://github.com/tekmora/diallak/blob/main/docs/adr/0003-answer-pipeline.md)).

### The name

From Greek *tekmor*: a set goal, and the sign that shows the way to it. Said
*TEK-mo-ra*.

## At a glance

| Repository | What it is |
| --- | --- |
| [**epitrop**](https://github.com/tekmora/epitrop) | Agent runtime and task-graph engine for the Tekmora ecosystem (Go); [documentation](https://tekmora.github.io/epitrop/). Name: Epitrop (eh-PEE-trop), from Greek *epitropos*, appointed trustee. |
| [**diallak**](https://github.com/tekmora/diallak) | Community bot for the Lusoris Discord hub that answers questions from the project documentation and cites its sources. Name: Diallak (dee-AHL-lak), from Greek *diallaktes*, the impartial mediator. |

More projects are moving here from their earlier home. Each arrives with its
first release under its new name.

## Contribute

- **Questions and ideas:** join the project Discussions in
  [epitrop](https://github.com/tekmora/epitrop/discussions) and
  [diallak](https://github.com/tekmora/diallak/discussions).
- **Security:** report vulnerabilities privately through each repository's
  security advisories ([epitrop](https://github.com/tekmora/epitrop/security/advisories/new),
  [diallak](https://github.com/tekmora/diallak/security/advisories/new)).
- **Code of conduct:** all community spaces follow the
  [Code of Conduct](https://github.com/tekmora/.github/blob/main/CODE_OF_CONDUCT.md).

## Support

Sponsor the work on [GitHub Sponsors](https://github.com/sponsors/lusoris) or
[Ko-fi](https://ko-fi.com/lusoris), any amount; no support or priority is sold.

## Upstream and licence

The libraries these projects build on live at
[Plurano](https://github.com/plurano).

Licence: EUPL-1.2 ([`LICENSE`](https://github.com/tekmora/.github/blob/main/LICENSE)).
