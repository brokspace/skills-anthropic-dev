# skills-anthropic-dev

Developer skills from Anthropic's public skills repository: **frontend design, MCP servers, skill authoring, web app testing and the Claude API**, packaged for [Brokspace](https://github.com/brokspace/brok).

> **Third-party source.** Community import from [anthropics/skills](https://github.com/anthropics/skills), not an official Brokspace skill and not affiliated
> with or endorsed by the upstream authors. The skills keep their original license: **Apache-2.0**.

This is a **skill shard**: Markdown, references and the upstream helper scripts. brok runs nothing on install, it
asks for no permissions and sends nothing.

| Skill | What it does (upstream description) | License |
|---|---|---|
| `/claude-api` | \|-... | Apache-2.0 (`LICENSE.txt`) |
| `/frontend-design` | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typog... | Apache-2.0 (`LICENSE.txt`) |
| `/mcp-builder` | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-design... | Apache-2.0 (`LICENSE.txt`) |
| `/skill-creator` | Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, ed... | Apache-2.0 (`LICENSE.txt`) |
| `/web-artifacts-builder` | Suite of tools for creating elaborate, multi-component claude.ai HTML artifacts using modern frontend web technologies (React, Tailwind CSS,... | Apache-2.0 (`LICENSE.txt`) |
| `/webapp-testing` | Toolkit for interacting with and testing local web applications using Playwright. Supports verifying frontend functionality, debugging UI be... | Apache-2.0 (`LICENSE.txt`) |

## Install

Needs brok 0.37 or newer. In your workspace:

```sh
brok shard install https://github.com/brokspace/skills-anthropic-dev
brok skill export          # makes the skills available to your coding agent
```

Some skills call tools of their own (Python, Node, a CLI); each SKILL.md says which.

## Upstream, license and credits

| | |
|---|---|
| Source | [anthropics/skills](https://github.com/anthropics/skills), path `skills/` |
| Pinned commit | [`c82f95bc9d46711013adb11f692bcd915f559ce0`](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills) |
| License | Apache-2.0, shipped unmodified: each skill folder keeps its own upstream `LICENSE.txt` (and `NOTICE.txt` where there is one); [`LICENSE`](LICENSE) at the root is a copy of the upstream Apache-2.0 text |
| Copyright | Copyright 2026 Anthropic, PBC. |
| Authors | The upstream authors and contributors of [anthropics/skills](https://github.com/anthropics/skills/graphs/contributors). All credit for the skills is theirs. |
| Notices | [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md), copied verbatim from upstream |
| Changes | Modified by Brokspace (Apache-2.0 section 4(b)): the frontmatter `description` of `skills/claude-api/SKILL.md` is shortened to brok's 400-character limit, keeping its meaning and trigger words; the exact diff is [`patches/0001-shorten-skill-descriptions.patch`](patches/0001-shorten-skill-descriptions.patch). Everything else in the skill folders is a byte-for-byte copy of the pinned commit; `scripts/check.sh` fails if they drift. Brokspace adds only the packaging: `shard.json`, `UPSTREAM.json`, this README, `scripts/` and `.github/`, under the MIT license in [`LICENSE-BROKSPACE`](LICENSE-BROKSPACE). |

Names such as Anthropic, Claude, OpenAI, Codex, Google and Gemini are trademarks of their owners and are used here
only to say where the skills come from.

Left out of this shard on purpose:

- `doc-coauthoring`: no LICENSE in its folder at this commit.
- `brand-guidelines`, `academy-guide`, `discernment-nudge`: Anthropic-specific (brand, product guidance), not general skills.
- `slack-gif-creator`, `canvas-design`, `algorithmic-art`, `theme-factory`, `internal-comms`: creative and communication skills, outside the scope of this shard (`slack-gif-creator` also relates to the FFmpeg/GPL entry in the upstream third-party notices, and `canvas-design` bundles fonts that need their own review).
- The document skills (`docx`, `pdf`, `pptx`, `xlsx`): in [skills-anthropic-documents](https://github.com/brokspace/skills-anthropic-documents).

## Update from upstream

```sh
scripts/sync.sh                 # re-pull at the pinned commit (must change nothing)
scripts/sync.sh <new-commit-sha> # move the pin; fails if a skill lost its LICENSE or it is no longer Apache-2.0, MIT or BSD
git diff -- '*LICENSE*' '*NOTICE*'  # a person reviews every license and notice change before the pull request
scripts/check.sh
```

Then bump `version` in `shard.json`, note the new commit in `CHANGELOG.md` and open the pull request against
`staging`. The skills list lives in `UPSTREAM.json`: add a skill only after checking its folder's license at the
new commit.

## Release

A `v<version>` tag on `main` builds `skills-anthropic-dev-<version>.tar.gz` with an attestation (see
`.github/workflows/release.yml`); `hub-evidence.yml` then records the checker's result on the Shard Hub.
