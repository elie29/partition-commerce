# partition-commerce

Spring Boot service that sells products from price lists and bills them.

## Prerequisites

- Java 21

## Build

- `./mvnw clean install` builds and runs every test.

## Partition

The project uses Partition, `elie29/partition` 1.2.0 pinned in `apm.yml`, on GitHub Copilot, with APM 0.39.2 or later (1.0.0 here). Its instruction is in `.github/instructions/partition.instructions.md`, deployed by `apm install` and recorded in `apm.lock.yaml`; the project's own rules are in `.apm/instructions/`, deployed to `.github/instructions/` by `apm install`. The skills are in `.agents/skills/`, the `spec-auditor` agent in `.github/agents/`, and `AGENTS.md` holds what binds the whole project. Run no `apm compile` after `apm install`: it copies the instruction and the rules into `AGENTS.md`, which would load them twice.

Never edit `.github/instructions/`: edit `.apm/instructions/` and run `apm install` again.
