# partition-commerce

A worked example of [Partition](https://github.com/elie29/partition) on a Spring Boot project that sells products from price lists and bills them. Partition gives a coding assistant one durable spec per bounded context, rules loaded only where they apply, and a measured budget for what it reads.

The project is built twice from the same scaffold, once per assistant, commit by commit:

| Branch | Assistant |
| --- | --- |
| [`claude`](https://github.com/elie29/partition-commerce/tree/claude) | Claude Code |
| [`copilot`](https://github.com/elie29/partition-commerce/tree/copilot) | GitHub Copilot |

This branch, `main`, stops at the scaffold: it holds the starting point and this page.

## The scaffold

Both branches start from the first commit of `main`, [`1d91b31`](https://github.com/elie29/partition-commerce/commit/1d91b31):

- an empty Spring Boot 4 application on Java 21, with Flyway, an H2 database and one test that starts it;
- its Maven build, `./mvnw clean install`;
- nine project rules in `.claude/CLAUDE.md`, all loaded in every session.

It has no business code, no spec and no Partition.

## Adding Partition

The next two commits are the only ones specific to each assistant:

| Commit | What it does |
| --- | --- |
| 2 | Installs Partition 1.2.0 with [APM](https://github.com/microsoft/apm) |
| 3 | Configures it: `docs/partition.yml`, and seven of the nine rules moved to files loaded only with the code they concern |

Each assistant then finds the same content where it looks for it:

| | `claude` | `copilot` |
| --- | --- | --- |
| Entry file | `CLAUDE.md` | `AGENTS.md` |
| Partition instruction and project rules | `.claude/rules/` | `.github/instructions/` |
| Twelve `partition-*` skills | `.claude/skills/` | `.agents/skills/` |
| `spec-auditor` agent | `.claude/agents/` | `.github/agents/` |
| Reminder hook for closing a plan | `.claude/hooks/` | none |

The source of the project rules is `.apm/instructions/` on both branches; `apm install` deploys it.

## Building the project

The 48 commits that follow have the same messages and the same code on both branches.

| Commits | Step |
| --- | --- |
| 4 to 9 | **The first invoice.** The billing PRD and contract 1.0 become the durable spec of `invoice`, then the C4 model, then the code that issues an invoice and reads it back. |
| 10 to 14 | **Billing grows.** An invoice is cancelled and corrected, then paid by card. |
| 15 to 16 | **A split.** `payment` leaves `invoice` and becomes a bounded context of its own. |
| 17 to 21 | **Refunds.** A paid invoice is refunded, and a customer under fraud review can neither pay nor be refunded. The rules shared by the API errors are written down. |
| 22 to 27 | **The catalog.** A second contract brings products, price lists and discounts, and the first invariant shared by two areas, on amounts. |
| 28 to 30 | **A move.** Contract 1.1.0 moves `getProductPrice` from `product` to `price-list`. |
| 31 to 32 | **A new rule.** A product can be retired and is never reactivated: its hexagon goes from thin to rich. |
| 33 to 36 | **Two merges.** `payment` absorbs `refund`, `product` absorbs `price-list`; each absorbed spec is carried over, then deleted. |
| 37 to 40 | **A removal.** Contract 2.0.0 drops the discounts: spec, code and table go. |
| 41 to 45 | **A legacy document.** The risk team's customer spec is broken down; `fraud` owns the reviews and `payment` asks it for the status of a customer. |
| 46 to 47 | **A second application.** `payment` becomes `payment-app`, with its own database, and calls `commerce-app` over an internal API. |
| 48 to 49 | **The reviews.** The quarterly budget assessment and the pattern audit. |
| 50 to 51 | **The CI.** GitHub Actions builds, tests and runs an end-to-end script against the two applications. |

Commits 28, 29, 37 and 38 do not build, on purpose: the contract and the specs change first, the code follows.

At the end, `commerce-app` serves the invoices, the catalog and the internal API, and `payment-app` the payments and the refunds, for five bounded contexts: `invoice`, `payment`, `product`, `customer` and `fraud`.

## What to look at

On either branch, under `docs/`:

- `specs/`: the durable spec of each bounded context, the source of truth for the code;
- `plans/`: one plan per feature, with its decisions, its evidence and the commits it cites;
- `architecture/`: the C4 model, the pattern grid and the record of each split, merge and move;
- `budget/`: the tokens each bounded context loads before any code is read, measured at the time;
- `contracts/` and `sources/`: the OpenAPI contracts and the PRDs everything starts from.

The commits cited and the budget figures are those of the branch you are on.

## Follow it

```bash
git clone https://github.com/elie29/partition-commerce.git
cd partition-commerce
git switch claude                          # or: git switch copilot
git log --reverse --oneline                # the story, from the scaffold
git diff origin/claude origin/copilot      # what changes from one assistant to the other
```

The README of each branch says how to build and run the two applications.
