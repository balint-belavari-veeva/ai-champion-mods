# Working with Claude Code on Vault: the consultant standard

**Type:** decision
**Last updated:** 2026-12-01
**For:** every Veeva consultant who configures Vault with Claude Code in VS Code. No Git or coding background assumed.

Configuration lives as **files** on your laptop. Git saves and versions them. Vault CLI moves them to and from Vault. Claude Code edits them with you. You decide what goes into Vault.

If you remember one thing: **nothing reaches Vault until you push, and a push is always preceded by a dry-run you have read.**

## The picture

```
Vault Admin UI ──pull──▶ Vault CLI ──▶ MDL files in a local workspace ◀── VS Code + Claude Code
                                              │                                   (edits, runs Git & CLI)
                                              ▼
                                  Git: commit / branch / diff / merge
                                              │
         dev sandbox ──▶ validation/full (UAT) ──▶ production   (push = deploy, dry-run first)
```

Everything on the laptop side (Git, VS Code, Claude) can't hurt Vault. Only Vault CLI talks to Vault.

Kitchen analogy from training: Vault = the kitchen. VS Code = the prep counter. Git = the recipe binder. MDL = the recipe cards. Claude Code = the sous-chef. Vault CLI = the courier. Dry-run = the courier comparing your new card with what the kitchen has.

## The tools, in one line each

| Tool | What it does for you |
|---|---|
| **VS Code** | The editor. Explorer = your files, terminal = where commands run, Source Control panel = Git without typing. |
| **Claude Code** | The assistant. Asks before each step. You approve or refuse. |
| **Git** | Local history. Only on your laptop. |
| **Vault CLI** | `vault login`, `config pull`, `config push`, dry-run. The only tool that touches Vault. |
| **Vault plugins** | Skills and connectors that teach Claude how Vault works. |

## The loop

1. **Pull** the dev sandbox's current configuration into your workspace.
2. **Branch and edit.** One branch per dev sandbox: `config/<n>`. `main` stays releasable.
3. **Commit.** A commit is a save point.
4. **Dry-run.** Vault tells you what it *would* change.
5. **Review** the dry-run plan against what you intended.
6. **Push.** Only now does Vault change.

Dry-run and Git diff answer different questions. **Git diff:** what changed in my files? **Dry-run:** what will change in Vault? Read both.

When you read a dry-run plan, look first for `RECREATE` and `DROP`. `RECREATE` overwrites what is in Vault. `DROP` deletes. If you didn't intend either, stop and ask Claude why it is there.

## Where to make a change

| Kind of change | Where | Afterwards |
|---|---|---|
| Structural: object, field, lifecycle, workflow, picklist | MDL files + CLI (the loop above) | Commit |
| Visual: page layout, dashboard | Admin UI is fine | **Pull and commit**, or Git doesn't know it happened |
| A data question ("how many…", "which records…") | VQL query | Nothing: it isn't a config change |

If it is quicker in Admin, do it in Admin. The rule is not "never use the UI". The rule is that **a UI change doesn't count until you've pulled and committed it**.

## Environments

- **Commercial:** Development → Full → Production.
- **R&D:** Sandbox → Validation → Production.
- All configuration is built in the dev sandbox. Parallel work: one `config/<n>` branch per dev sandbox. Promotion uses a `release/<period>` branch.
- One Vault per folder. Don't mix Vaults in one workspace.
- Production is read-only while you investigate. It changes only through a promotion that has gone through the steps above.

## Git in five words

- **Commit:** a save point.
- **Branch:** a safe copy.
- **Checkout:** swap between versions on your laptop. Vault is not touched.
- **Diff:** what changed since the last save point.
- **Merge:** combine two branches.

### Something went wrong: the undo ladder

Start at the top and stop at the first step that fixes it.

1. **Not saved yet?** Discard the change. This can't be undone, so check the diff first.
2. **Already committed?** Revert or check out the earlier version.
3. **Never pushed?** Vault was never touched. Nothing to undo in Vault.
4. **Already pushed?** Stop. Don't try to fix it by pushing again. Tell Claude what you pushed and where, and get a second pair of eyes before the next step.

## You must be able to read MDL

Everything in Vault is MDL underneath, even a UI click. The commands are `CREATE`, `ALTER`, `RECREATE` (force upsert, overwrites), `DROP` and `RENAME`.

You don't need to write it. You need to **review what Claude wrote**. If you can't explain what a change does, don't push it. Ask Claude to walk through it line by line.

## Using Claude well

- **Manual mode** (approve each step) is the default for config work.
- **Plan mode** to review before anything changes.
- **Auto mode** only for work you have reviewed and that is low-risk.
- Pick the right model for the task and don't switch mid-session: it costs cache.
- The rhythm is: ask, review the diff, decide.
- Claude is a draft partner, not the decision-maker. You are.

## The skills you use (`crm-field-core`)

These come with Veeva's `crm-field-skills` plugin on top of the `vault`, `vault-administrator` and `vault-developer` plugins.

| Skill | Use it when | How it starts |
|---|---|---|
| `/crm-field-core:design` | A customer requirement needs a Vault config change. This is where the loop starts. | You type it |
| `/crm-field-core:triage` | An incoming defect or request against a Vault needs sorting and reproducing in the dev sandbox. | You type it |
| `/crm-field-core:build` | A confirmed design needs building in the dev sandbox, with checks green and a review. | You type it |
| `field-notes` | Any session that runs `vault`. Holds the traps the Vault plugins leave out. | Automatic |
| `retro` | End of a Vault session: sends a use-case report to the tools team. | Automatic |
| `setup` | New Vault folder, sign-in, first config pull. | Hook, or `/setup` |

Start a requirement with `design`, then `build`. For a defect, start with `triage`.

## Your standing rules

1. **Config changes go through files, Git and dry-run.** The visual exceptions above still end in a pull and a commit.
2. **One Vault per folder.** Tickets, demands and notes live outside the Vault folder.
3. **You decide.** Claude gathers facts and proposes. You confirm before anything writes.
4. **Read the plan.** Show the MDL, the diff and the dry-run before you push.
5. **Run `/crm-field-core:retro` after a Vault session.** It is how the tools team learns what is hard.

## Sources

- Deck: *CDP Tech Enablement, Nov 2026, Budapest* ("Configuring Vault Like a Developer"). Slide 66 is the pipeline diagram.
- Repo: `Veeva-Services/crm-field-skills` (start at `README.md` and `GLOSSARY.md`).
