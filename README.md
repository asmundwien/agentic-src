# Agentic source

Source selections, version pins, and local content for [Agentic](https://github.com/asmundwien/agentic). [Install collections](https://github.com/asmundwien/agentic#install) from `agentic`; edit them here.

## Collections

| Collection | Content |
| --- | --- |
| [agent-authoring](src/agent-authoring/) | Skill creation and instruction writing. |
| [architecture-and-design](src/architecture-and-design/) | Codebase design, domain modeling, typing, and effects. |
| [base](src/base/) | Skill discovery, prose rules, context management, how/why explanations, and [behavior capture](src/base/.rulesync/skills/report-on/SKILL.md). |
| [cli](src/cli/) | CLI design for agents. |
| [code-quality](src/code-quality/) | Code review and architecture improvements. |
| [debugging](src/debugging/) | Bug diagnosis. |
| [documentation](src/documentation/) | READMEs and technical writing. |
| [human-growth](src/human-growth/) | Teaching and learning. |
| [human-operations](src/human-operations/) | Guided operational tasks. |
| [node](src/node/) | JavaScript, Node.js, and TypeScript. |
| [planning-and-research](src/planning-and-research/) | Requirements, prototyping, research, and planning. |
| [testing](src/testing/) | TDD and JavaScript testing. |
| [version-control](src/version-control/) | Conventional commits and merge conflicts. |

## Work on collections

Requires Node.js 22.22.0+. From the repository root:

```sh
pnpm install
```

Fetch a collection's locked upstream content:

```sh
cd src/base
pnpm exec rulesync install --frozen
```

For GitHub rate limits, set `GH_TOKEN` or `GITHUB_TOKEN`, for example `export GH_TOKEN="$(gh auth token)"`.

### Change upstream selections

Edit `rulesync.jsonc`, then run `pnpm exec rulesync install` from the collection directory to update `rulesync.lock`. Keep both files in the change.

To upgrade a pinned source, change its SHA in the configuration. `--update` alone does not advance it.

### Edit local content

Rules go in `.rulesync/rules/`; skills and supporting files go in `.rulesync/skills/<name>/`. Preserve licenses and attribution.

Local rules override matching upstream paths. A local skill replaces the entire upstream skill directory, including supporting files. Do not edit or commit `.curated/` downloads.

### Add a collection

Create `src/<collection>/rulesync.jsonc` and run `pnpm exec rulesync install` there. Publication discovers collections automatically.

## Publish collections

Collection changes on `main` publish automatically to `agentic`. See the [publication ADR](docs/adr/0001-publish-generated-collections.md) for the design, setup, and recovery.

## Repository-local agent tooling

The root [configuration](rulesync.jsonc) and [`rulesync:*` scripts](package.json) manage this repository's `.omp/` skills using published collections, not unpublished `src/` edits.

## Credits

See [Agentic's credits](https://github.com/asmundwien/agentic#credits). Upstream sources and versions are recorded in each collection's `rulesync.jsonc` and `rulesync.lock`.
