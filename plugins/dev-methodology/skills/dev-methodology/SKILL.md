---
name: dev-methodology
description: Use before creating, editing or reviewing a skill, hook, plugin, script or automation meant for colleagues or for Vault/CRM services work, and when deciding whether something belongs in the crm-field-core baseline, a customer project layer, or upstream. Checks it builds on crm-field-core and the Vault plugins instead of duplicating them. Not for running an existing skill, and not for the customer Vault config loop itself (use /crm-field-core:design, /build, /triage).
---

# Dev methodology: build on the baseline

1. Read `${CLAUDE_SKILL_DIR}/METHODOLOGY.md` (the layer split and the rules for layering custom skills on the baseline). It points to `${CLAUDE_SKILL_DIR}/CONSULTANT-STANDARDS.md` (the pipeline and loop the consultant follows); read that too if you don't already know the pipeline. If a colleague asks how the Vault, Git and Claude workflow works, answer from CONSULTANT-STANDARDS.md, not the builder file.
2. Answer these before writing anything, in one short message to the user:
   - Does the baseline (`crm-field-core`, `vault*` plugins) already do this? Name the skill.
   - Which layer is it: project add-on (owned by that project's leaders; involve them), shared with colleagues, or upstream?
   - Which baseline primitives does it reuse (`field-notes`, `vault:query`, `vault-administrator:config`, ...)?
   - Where does the human decide, and what is the narrow MVP?
   - Does it show the MDL, diff or plan rather than hide it?
3. `crm-field-skills` is the base plugin: a skill that runs `vault` loads `crm-field-core:field-notes` first. Exception: if the project's `CLAUDE.md` says its colleagues don't have the plugin yet, add no dependency (design the seam, add it later).
4. If it ends in a Vault config change, hand off to `/crm-field-core:design`; don't build a parallel loop.
5. If it is a contribution to `Veeva-Services/crm-field-skills`, follow its `CONTRIBUTING.md` and `docs/decisions/`.
6. Pair with `skill-creator` for how to write the skill; this skill decides whether and where. Check the skill against "Skill authoring standard" in `METHODOLOGY.md` (frontmatter, description, size, evals, security read) before it goes to colleagues.

Push back if the answer is "rebuild something the baseline has".
