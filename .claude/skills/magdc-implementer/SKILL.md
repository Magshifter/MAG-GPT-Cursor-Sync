---
name: magdc-implementer
description: "MAGDC IMPLEMENT. Use for every MAGDC executor prompt when the assigned IMPLEMENT participant is cursor-builder, claude-code-builder, or codex-builder, in the repository that prompt names, including an external repository admitted by docs/ai/rules.yaml executor_preflight."
---

# magdc-implementer

This installed file is a pointer. It is not the skill and restates no rule.
The one normative text is skills/magdc-implementer/SKILL.md in the MAGDC repository.

1. Take the task prompt line `MAGDC source: <absolute checkout root> | <full commit SHA>`.
   If the prompt has no such line, STOP and report:
   "MAGDC source line missing; skills/magdc-implementer/SKILL.md not loaded."
2. Read the normative text at that checkout and commit, and follow it exactly,
   starting with its Load section:
   git -C "<absolute checkout root>" show <full commit SHA>:skills/magdc-implementer/SKILL.md
3. If that read fails, STOP and report:
   "cannot read skills/magdc-implementer/SKILL.md at MAGDC source <root> | <sha>."

Do not use any other copy of this skill, and do not continue from memory.
