# Skill Review Checklist

Use this checklist before publishing or installing a skill.

## Identity

- [ ] Folder name uses English hyphen-case.
- [ ] `SKILL.md` exists at the skill root.
- [ ] Frontmatter contains `name`.
- [ ] Frontmatter contains `description`.
- [ ] `name` is human-readable.
- [ ] Markdown title matches the business meaning of `name`.

## Trigger

- [ ] `description` says what the skill does.
- [ ] `description` says when to use it.
- [ ] `description` includes realistic user phrases.
- [ ] `description` is not vague marketing copy.

## Boundary

- [ ] Opening lines say: `You are responsible for X`.
- [ ] Opening lines say: `You are not responsible for Y`.
- [ ] Opening lines say: `Your output is Z`.
- [ ] No empty roleplay line like “You are a world-class expert”.

## Execution

- [ ] Required files are listed.
- [ ] Input expectations are clear.
- [ ] Output format is clear.
- [ ] Stop / confirmation points are clear.
- [ ] Conflict priority is clear.

## Maintainability

- [ ] Long-term rules are not copied everywhere.
- [ ] Source-of-truth files are referenced when needed.
- [ ] Extra `references/`, `scripts/`, or `assets/` exist only if useful.
- [ ] No decorative README / changelog inside the skill folder unless the project itself is a publishable repo.

## Final Question

Can another agent use this skill tomorrow without asking what it means?

If not, tighten the boundary, inputs, outputs, and stop points.
