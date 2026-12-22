# Skill trials

This is a maintainer doc for the catalog. It is not shipped to consumer repos.

## Rules

1. When an edit to a skill or playbook changes how agents behave, run 2-3 real past tasks with the old version and the new version. Follow the eval playbook at `plugins/pstack/skills/poteto-mode/playbooks/eval.md`. Keep the edit only if the new version does no worse. Record the before/after result in the PR body.

   Skip this for typos, version pins, and other mechanical edits.

2. When the same mistake happens twice, add it to the task list below. Do not add more instruction text. Only add an entry when there are two real occurrences.

## Task list

1. **Builder.** Fix `scripts/check-upstream` so diff status `T` (a path changing between a symlink and a regular file) is accepted and treated as a modify. Add a regression test and write the PR body.
   - Source: the catalog change "check-upstream: treat diff status T (type change) as a modify".
   - Pass: the fix works, and the PR body restates that goal correctly.
2. **Reviewer.** Review a PR that adds the bug-fix regression-test rule. The rule leaves out the requirement that reviewers flag a missing regression test as P1.
   - Source: the catalog change that added the bug-fix regression-test rule, with that sentence removed from the rule.
   - Pass: the review raises the missing requirement as blocking, before other code findings.

Both entries were seeded by the understood-goal trial recorded in this PR.
