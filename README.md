# partition-commerce

Spring Boot service that sells products from price lists and bills them.

## Prerequisites

- Java 21

## Build

- `./mvnw clean install` builds and runs every test.

## Partition

The project uses Partition, `elie29/partition` 1.2.0 pinned in `apm.yml`, on Claude Code, with APM 0.39.2 or later (1.0.0 here). Its instruction is in `.claude/rules/partition.md`, deployed by `apm install` and recorded in `apm.lock.yaml`; the project's own rules are in `.apm/instructions/`, deployed to `.claude/rules/` by `apm install`. `CLAUDE.md` imports nothing. The skills are in `.claude/skills/` and the `spec-auditor` agent in `.claude/agents/`, both deployed by `apm install`. The reminder hook of `partition-plan` is `.claude/hooks/partition-reminder.py`, wired in `.claude/settings.json` and run with `python3`: `apm install` does not deploy it, so copy it again from `.claude/skills/partition-plan/assets/hook/` after a package update. Run no `apm compile` after `apm install`: it adds nothing for Partition.

Never edit `.claude/rules/`: edit `.apm/instructions/` and run `apm install` again.
