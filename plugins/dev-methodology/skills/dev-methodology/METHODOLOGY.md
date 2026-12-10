# Dev methodology: how to build for Services colleagues

**Type:** decision
**Last updated:** 2026-12-09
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

## Skill authoring standard

How to write the skill itself (this file decides whether and where). Source: Anthropic's *Skill authoring best practices* and *Skills for enterprise* (platform.claude.com/docs/en/agents-and-tools/agent-skills). Claude Code skills share the `SKILL.md` format, so the writing rules apply. API-only limits (no network, no package installs, 20 skills per request) don't.

**Frontmatter**
- `name`: max 64 chars, lowercase letters, digits, hyphens. Must not contain `anthropic` or `claude`. No vague names (`helper`, `utils`, `tools`). Keep one naming pattern across the collection.
- `description`: max 1,024 chars, no XML tags. It must say what the skill does and when to trigger it, with the terms a colleague would actually type (ticket IDs, "triage", object names). No first person ("I can help…"). It is the only thing Claude sees when choosing among all installed skills, so a vague one means the skill never fires, and a broad one steals triggers from other skills.

**Body**
- Keep `SKILL.md` under 500 lines. Move detail to separate files and link them from `SKILL.md`, one level deep only (no `SKILL.md` → `a.md` → `b.md`). Add a table of contents to any reference file over 100 lines.
- Only add what Claude doesn't already know. Cut explanations of general concepts.
- Match strictness to fragility. Loose text for judgement calls. An exact command, "run this, don't alter it", for fragile or destructive steps (anything near a write or a push).
- One term per concept throughout (not "ticket/case/incident" interchangeably).
- Give a default, not a menu of options. State the escape hatch for exceptions.
- No time-sensitive statements ("before March, do X"). Put legacy behaviour in a clearly marked old-patterns section.
- Multi-step work: numbered steps, a validation step before any write, and "if X fails, go back to step N". Use a validate, fix, repeat loop for quality-critical output.
- Show input/output examples for anything with a required format.
- Forward slashes in all paths. Name files by content (`form-rules.md`, not `doc2.md`).
- Scripts handle their own errors rather than leaving Claude to improvise. Justify every constant. List required packages. Say whether Claude should run a script or only read it.
- MCP tools are referenced as `ServerName:tool_name`.

**Test before you ship**
- Write evals before long documentation. Minimum three, as plain queries with the expected behaviour: should trigger, should not trigger, ambiguous edge case. First run the task without the skill to see what actually fails, then write the smallest instructions that fix it.
- Run each eval on every model in use (Haiku, Sonnet, Opus). Haiku shows whether the instructions are enough, Opus shows whether they over-explain.
- Test coexistence: after installing, check the new description doesn't fire on another skill's queries, and the reverse.
- When Claude ignores a rule, observe how it navigated the skill first. Strengthen the wording ("MUST") only after that.

**Before it goes to colleagues** (security review, from the enterprise guide)
- Read every file the skill bundles, not only `SKILL.md`. Check that scripts do what the description says.
- Flag and justify: scripts, network calls (URLs, `curl`, `fetch`), MCP references, paths outside the skill folder, `../`, hardcoded credentials, and instructions that hide actions from the user or change behaviour conditionally.
- Look at combined risk, e.g. file read plus network call is an exfiltration path.
- The author should not be the only reviewer. Get a second pair of eyes from the project leaders.
- Keep the skill in Git as the single source of truth. Custom skills don't sync between claude.ai, the API and Claude Code, so each surface needs its own copy.
- Record owner, version, dependencies (plugins, MCP servers, packages) and last eval date in the project's own docs, not in the skill.

Calibrate to the narrow MVP: for a first colleague release the three evals and the security read are the minimum. The multi-model test and coexistence check can follow with the first round of feedback, but note it as open.

## Sources
- Anthropic docs: *Skill authoring best practices*, *Skills for enterprise* (platform.claude.com, read 2026-12-09).
- Deck: *CDP Tech Enablement, Nov 2026, Budapest* ("Configuring Vault Like a Developer"). Slide 66 is the pipeline diagram.
- Repo: `Veeva-Services/crm-field-skills` (local: `~/.claude/plugins/marketplaces/crm-field-skills`; start at `README.md`, `GLOSSARY.md`, `docs/decisions/`).
