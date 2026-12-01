# Dev methodology — how a Veeva consultant works with Claude

**Type:** decision
**Last updated:** 2026-12-01

**Read when:** designing, building or reviewing a skill/tool/automation for colleagues, or deciding baseline vs project placement. Not needed for day-to-day ticket, briefing or hours work.

The methodology behind everything built here for Services: configuration as code, moved by Vault CLI, versioned by Git, edited by Claude Code inside VS Code. Anything I build must fit this pipeline, not sit beside it.

## Two layers

| Layer | What it is | Owner | Rule |
|---|---|---|---|
| **Baseline** | `Veeva-Services/crm-field-skills` (plugin `crm-field-core`) on top of Veeva's `vault`, `vault-administrator`, `vault-developer` plugins. Shared across all consultants; a preview of what is coming to everyone. | Veeva tools team | Use it, feed it (retro reports), never edit it by hand. It lives in `~/.claude/plugins`. |
| **Project layer** | Add-ons for one engagement: customer knowledge, ticket workflows, trackers, migration and backup tooling. Skills and scripts specific to the customer. | The project leaders for that engagement | Build on the baseline, not beside it. Ship a narrow MVP to the team first. Anyone (AI Champion included) contributes through the project's leaders. |

If the baseline already does it, don't rebuild it. If it only fits one customer, it stays in the project layer. If it fits every consultant, propose it upstream rather than keeping it local.

## The pipeline (mental model from the CDP Tech Enablement, Nov 2026)

```
Vault Admin UI ──pull──▶ Vault CLI ──▶ MDL files in a local workspace ◀── VS Code + Claude Code
                                              │                                   (edits, runs Git & CLI)
                                              ▼
                                  Git: commit / branch / diff / merge
                                              │
         dev sandbox ──▶ validation/full (UAT) ──▶ production   (push = deploy, dry-run first)
```

Kitchen analogy used in training: Vault = kitchen, VS Code = prep counter, Git = recipe binder, MDL = recipe cards, Claude Code = sous-chef, Vault CLI = courier, dry-run = courier comparing new card with the kitchen's.

Core idea: configuration lives as **files**. Git and Vault CLI move and version them. Claude and its plugins act on them. Blue arrows (Git, VS Code, Claude) stay on the laptop; only Vault CLI talks to Vault.

## Baseline knowledge a consultant is expected to have

- **Roles:** VS Code (editor, workspace/explorer/terminal), Claude Code (assistant with per-step approval), Git (local history), Vault CLI (`vault login`, `config pull`, `config push`, dry-run), Vault plugins (skills + MCP).
- **Vault config:** components, sub-components, attributes. Everything is MDL underneath, even UI clicks. Commands: `CREATE`, `ALTER`, `RECREATE` (force upsert, overwrites), `DROP`, `RENAME`. Know enough MDL to **review Claude's output**, not just accept it.
- **Environments:** Commercial = Development → Full → Production. R&D = Sandbox → Validation → Production. All configuration happens in the dev sandbox. Parallel work = one `config/<n>` branch per dev sandbox, `main` stays releasable, `release/<period>` for promotion.
- **The loop:** pull → branch & edit → commit → **dry-run** → review the plan against intent → push. Dry-run shows what Vault would change; Git diff shows what changed locally. Different tools, different questions.
- **Git:** commit = save point, branch = safe copy, checkout = swap versions locally (Vault untouched), diff = tracked changes, merge = combine. Undo ladder: discard (unsaved, unrecoverable) → revert/checkout (saved) → never pushed means Vault never touched.
- **Where to make a change:** structural (object, field, lifecycle, workflow, picklist) → MDL + CLI, tracked. Visual (page layout, dashboard) → Admin UI, then **pull + commit**, or Git won't know. Data question → VQL, not a config change. Rule of thumb: if it's quicker in Admin, do it in Admin.
- **Claude usage:** Manual mode by default for config work; Plan mode to review before changes; Auto only for reviewed low-risk work. Right model for the task, don't switch mid-session (cache cost). Ask → review diff → decide.

## Baseline skills (`crm-field-core`) and where to use them

Repo: [skills folder](https://github.com/Veeva-Services/crm-field-skills/tree/main/plugins/crm-field-core/skills). Local copy: `~/.claude/plugins/marketplaces/crm-field-skills/plugins/crm-field-core/skills/`.

| Skill | Use it when | Fires |
|---|---|---|
| `/crm-field-core:design` | A new customer requirement needs a Vault config change. Entry point of the loop. | You type it |
| `/crm-field-core:triage` | An incoming defect or request against a Vault needs sorting, reproduced in the dev sandbox. | You type it |
| `/crm-field-core:build` | A confirmed design needs making in the dev sandbox, checks green, reviewed. | You type it |
| `field-notes` | Any session that runs `vault`. Traps the Vault DX plugins leave out, plus `WRITING-RULES.md`, `DESIGN-FORMAT.md`, `CHECKS-FORMAT.md`. | Auto |
| `retro` | End of a Vault DX session: use-case report to the tools team. | Auto |
| `setup` | New Vault folder, sign-in, first config pull. | Hook / `/setup` |

The loop (`design` → `build`, with `triage` in front for defects) is the Vault configuration half of the pipeline, already built. Don't restate or rebuild it. It keeps tickets, checks and decisions inside a Vault folder and works in the dev sandbox. The three loop skills are not model-invocable, so another skill cannot call them; it can only hand off to them.

## Layering custom skills on the baseline

`crm-field-skills` (`crm-field-core`) is the base Claude Code plugin consultants rely on. Add-ons assume it is installed. A project whose colleagues don't have it yet may hold that dependency back; that is recorded in the project's own `CLAUDE.md`, not here.

Custom (project-layer) skills sit on top of the baseline. Reuse its primitives, hand off at its seams, and never fork it.

1. **Any skill that runs `vault` loads `crm-field-core:field-notes` first.** It holds the CLI traps (sign-in scope, exit codes, MDL checks).
2. **Reuse Veeva's skills for Vault mechanics:** `vault:query` (VQL), `vault:login`, `vault-administrator:config` (pull/diff), `vault-administrator:reporting`, `vault-developer:api` (Loader). A custom skill adds the customer or workflow logic around them and doesn't reimplement them.
3. **Hand off at the seam.** A custom investigation skill ends where the loop begins: when the conclusion is "this needs a Vault config change", the output is a requirement for `/crm-field-core:design`, run in the right Vault folder.
4. **Follow the baseline's formats** for anything a person reads: `WRITING-RULES.md`; and `DESIGN-FORMAT.md` / `CHECKS-FORMAT.md` for a spec.
5. **What only the project layer owns:** customer rules, non-Vault systems (other CRMs, ticketing, trackers), reporting and hours workflows, read-only production guards.

A project's add-on skills should each say which baseline skills they build on. The project's own docs keep the current status of that (for example `projects/<customer>/CLAUDE.md`), not this file.

Contributing to `crm-field-skills` itself (Skill Builder path) is a different flow: see [CONTRIBUTING.md](https://github.com/Veeva-Services/crm-field-skills/blob/main/CONTRIBUTING.md) (Linear ticket, branch per feature, PR, the driver merges, ADRs in `docs/decisions/`).

## Rules for anything built for colleagues

1. **Fit the pipeline.** Config changes go through files, Git and dry-run. No tool changes Vault outside that path. Production is read-only for investigation.
2. **One Vault per folder.** Tickets, demands and notes live in the project, never in a Vault folder.
3. **The human stays the decision-maker.** Skills gather facts, propose, and wait for confirmation before writes.
4. **Narrow MVP, then adopt.** Smallest useful version, into colleagues' hands, usage drives iteration.
5. **Feed the baseline.** Run `/crm-field-core:retro` after Vault DX sessions; promote anything cross-customer upstream.
6. **Know the MDL.** Reviewing Claude's output is the consultant's job, so skills show the MDL, diff or plan, not hide it.

## Sources
- Deck: *CDP Tech Enablement, Nov 2026, Budapest* ("Configuring Vault Like a Developer"), slide 66 is the pipeline diagram.
- Repo: `Veeva-Services/crm-field-skills` (local: `~/.claude/plugins/marketplaces/crm-field-skills`; start at `README.md`, `GLOSSARY.md`, `docs/decisions/`).
