# ADR 0001: Publish generated collections across repositories

Publication design and operating requirements for maintainers of `agentic-src` and `agentic`.

Status: Proposed.

## Context

`agentic-src` owns upstream selections, lockfiles, and local content. Consumers install generated collections from `agentic`. Source changes need to reach that distribution without manual regeneration.

## Decision

The [source workflow](../../.github/workflows/notify-source-updated.yml) sends a `source-updated` repository dispatch on changes to `src/` or the notification workflow on `main`.

The [receiving workflow](https://github.com/asmundwien/agentic/blob/main/.github/workflows/collections.yml) builds from both repositories' latest `main` branches using locked dependencies. It commits only changed output. The triggering SHA is informational, not the build revision.

Keep generated content in `agentic`; edit collection sources in `agentic-src`.

## Consequences

Publication follows current `main`, not each intermediate source revision. Notification success confirms event delivery, not publication. Check the generation run in `agentic`.

Cross-repository dispatch requires a separate credential with write access to `agentic`.
