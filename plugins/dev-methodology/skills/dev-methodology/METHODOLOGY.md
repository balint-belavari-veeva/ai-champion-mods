# Dev methodology: how to build for Services colleagues

**Type:** decision
**Last updated:** 2026-12-01
**For:** AI Champions and anyone building a skill, hook, plugin, script or automation for colleagues.

**Read when:** designing, building or reviewing something for colleagues, or deciding baseline vs project placement. Not needed for day-to-day ticket, briefing or hours work.

The standard every consultant follows (pipeline, loop, Git, environments, the `crm-field-core` skills) is in [CONSULTANT-STANDARDS.md](CONSULTANT-STANDARDS.md). Read it first. This file only covers what you add as a builder. Anything you build must fit that pipeline, not sit beside it.

## Two layers

| Layer | What it is | Owner | Rule |
|---|---|---|---|
| **Baseline** | `Veeva-Services/crm-field-skills` (plugin `crm-field-core`) on top of Veeva's `vault`, `vault-administrator`, `vault-developer` plugins. Shared across all consultants; a preview of what is coming to everyone. | Veeva tools team | Use it, feed it (retro reports), never edit it by hand. It lives in `~/.claude/plugins`. |
| **Project layer** | Add-ons for one engagement: customer knowledge, ticket workflows, trackers, migration and backup tooling. | The project leaders for that engagement | Build on the baseline, not beside it. Ship a narrow MVP to the team first. Anyone (AI Champion included) contributes through the project's leaders. |

If the baseline already does it, don't rebuild it. If it only fits one customer, it stays in the project layer. If it fits every consultant, propose it upstream rather than keeping it local.

## The baseline loop is already built

`/crm-field-core:design` → `/crm-field-core:build`, with `/crm-field-core:triage` in front for defects, is the Vault configuration half of the pipeline. Don't restate or rebuild it. It keeps tickets, checks and decisions inside a Vault folder and works in the dev sandbox.

The three loop skills are not model-invocable, so another skill can't call them. It can only hand off to them.

## Layering custom skills on the baseline

`crm-field-skills` (`crm-field-core`) is the base plugin consultants rely on. Add-ons assume it is installed. A project whose colleagues don't have it yet may hold that dependency back; record that in the project's own `CLAUDE.md`, not here.

Custom (project-layer) skills sit on top of the baseline. Reuse its primitives, hand off at its seams, never fork it.

1. **Any skill that runs `vault` loads `crm-field-core:field-notes` first.** It holds the CLI traps (sign-in scope, exit codes, MDL checks).
2. **Reuse Veeva's skills for Vault mechanics:** `vault:query` (VQL), `vault:login`, `vault-administrator:config` (pull/diff), `vault-administrator:reporting`, `vault-developer:api` (Loader). A custom skill adds the customer or workflow logic around them and doesn't reimplement them.
3. **Hand off at the seam.** A custom investigation skill ends where the loop begins. When the conclusion is "this needs a Vault config change", the output is a requirement for `/crm-field-core:design`, run in the right Vault folder.
4. **Follow the baseline's formats** for anything a person reads: `WRITING-RULES.md`; and `DESIGN-FORMAT.md` / `CHECKS-FORMAT.md` for a spec.
5. **What only the project layer owns:** customer rules, non-Vault systems (other CRMs, ticketing, trackers), reporting and hours workflows, read-only production guards.

Each add-on skill should say which baseline skills it builds on. The project's own docs hold the current status of that (for example `projects/<customer>/CLAUDE.md`), not this file.

Contributing to `crm-field-skills` itself (Skill Builder path) is a different flow: see [CONTRIBUTING.md](https://github.com/Veeva-Services/crm-field-skills/blob/main/CONTRIBUTING.md) (Linear ticket, branch per feature, PR, the driver merges, ADRs in `docs/decisions/`).

## Rules for anything you build

1. **Fit the pipeline.** Config changes go through files, Git and dry-run. No tool changes Vault outside that path. Production is read-only for investigation.
2. **One Vault per folder.** Tickets, demands and notes live in the project, never in a Vault folder.
3. **The human stays the decision-maker.** Skills gather facts, propose, and wait for confirmation before writes.
4. **Narrow MVP, then adopt.** Smallest useful version, into colleagues' hands, usage drives iteration.
5. **Feed the baseline.** Promote anything cross-customer upstream. Colleagues' `/crm-field-core:retro` reports are your evidence of what is actually hard.
6. **Show the MDL.** Reviewing Claude's output is the consultant's job, so skills show the MDL, diff or plan, not hide it.
7. **Design for the newcomer.** Assume the user has no Git background. Say what a step does and whether it touches Vault. Never print a bare command or state without its meaning.

## Sources
- Deck: *CDP Tech Enablement, Nov 2026, Budapest* ("Configuring Vault Like a Developer"). Slide 66 is the pipeline diagram.
- Repo: `Veeva-Services/crm-field-skills` (local: `~/.claude/plugins/marketplaces/crm-field-skills`; start at `README.md`, `GLOSSARY.md`, `docs/decisions/`).
