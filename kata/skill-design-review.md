---
name: skill-design-review
description: 'Use when a SKILL.md was just written or edited and needs auditing before it lands in Kata/skills/, or when asked whether a skill follows the house pattern, triggers well or collides. Triggers: "revisa esta skill", "el frontmatter dispara bien?", "esta skill choca con X?", "por qué esta skill nunca dispara?", "audit my SKILL.md". Not for: skill vs command vs MCP (`mcp-vs-skill-vs-command`).'
---

# Skill Design Review

A skill is code: if the description is off, it fires at the wrong moment — or never. If the scope is ambiguous, it collides with siblings. If it tries to do everything, it matches nothing. Audit the SKILL.md with the same discipline you apply to any other artifact that merges to the repo. Source of truth for the pattern: `docs/skill-design.md` and Kata's own canonical skills.

## The 4 skill shapes in Kata

Every skill that lands here falls into 1 of 4 shapes. If the one under review fits none, that's the primary red flag: bad scope or misclassified.

| Shape | Canonical examples | Body pattern |
|---|---|---|
| **Review** | `supabase-rls-review`, `web-app-security-review`, `github-actions-review` | rubric in tables + workflow + expected output + NOT-for |
| **Producer** | `adr-write`, `runbook-write`, `feature-diagram`, `blameless-postmortem` | inline template + workflow to fill it + expected output + NOT-for |
| **Decision** | `testing-strategy-review`, `security-tiers` | tree / criteria tables + output shape |
| **Stack-tech** | `ue-subsystems`, `ue-actor-lifecycle`, `ue-scene-capture` | concept tables + code examples + integration + pitfalls + NOT-for |

## Frontmatter — checklist

| Field | What to verify |
|---|---|
| `name` | kebab-case; matches the directory (`skills/<name>/SKILL.md`); unique in the pool (no clash with other skills in `Kata/skills/`, or with plugins like `cowork-plugin-management:*` or `anthropic-skills:*`) |
| `description` | 1 single line (no multi-line YAML with `\|`); one "Use when…" sentence saying when, and what it returns |
| triggers | about 5 natural phrases, quoted, exactly as the user would type them; **Spanish first**, an English one when the user pastes English prompts there |
| `Not for` | names only the closest sibling, in backticks; the full list lives in the body's `## What this skill is NOT for` |
| total length | **at most 400 characters** (the value, without `description:`). The listing budget drops descriptions once it overflows, least-invoked skills first; `hooks/tests/skill-filter.Tests.ps1` fails on a longer one |

## Body — checklist by shape

| Section | Review | Producer | Decision | Stack-tech |
|---|:---:|:---:|:---:|:---:|
| `# <Title>` (H1) matches the purpose | yes | yes | yes | yes |
| Intro 2-3 lines, no fluff | yes | yes | yes | yes |
| Tables before long prose | yes | yes | yes | yes |
| Rubric / criteria in a table | yes | optional | yes | optional |
| Inline template (fenced ```md```) | no | **yes** | no | no |
| Code examples (fenced ```py/cpp/sql```) | yes | optional | optional | **yes** |
| `## Workflow` numbered | yes | yes | yes | optional |
| `## Expected output` (fenced) | yes | yes | yes | optional |
| `## What this skill is NOT for` | **yes** | **yes** | **yes** | **yes** |

## House style (source: `docs/skill-design.md`)

- **Body prose**: English. Everything that ships to git is in English (matches the Kata cross-repo rule).
- **Code, identifiers, commands, technical table headers**: English.
- **Zero project-specific**: concrete paths, your app's name, your schema — none of that goes in the global skill. It's the explicit anti-pattern from `docs/skill-design.md`; it lives in `<project>/CLAUDE.md`.
- **References to siblings**: always inline with backticks — `` `sibling-skill-name` ``.
- **Length**: 150-280 lines typically. Producers can be shorter (~100 lines). Comprehensive reviews up to ~300. More than 300: almost certainly 2 skills mixed together.

## Anti-patterns — catalog

| Signal | Why it hurts | Fix |
|---|---|---|
| Project-specific knowledge in a global skill | Misfires in every other project. Explicit anti-pattern from `docs/skill-design.md` | Move to the corresponding project's `CLAUDE.md` |
| `description` without concrete trigger phrases | Matcher has no signal → never fires, or fires on anything | Add about 5 natural phrases in quotes, Spanish first |
| No `Not for` | Collides with its closest sibling; fires where it shouldn't | Name that sibling in the description, the rest in the body's NOT-for |
| Kitchen-sink: review + producer + tutorial in one | Scope too wide, matches nothing well | Split into 2-3 separate skills |
| Multi-line YAML with `\|` in `description` | Breaks the 1-line pattern; harder to grep/diff | Collapse to 1 line unless justified |
| `description` over 400 characters | Costs other skills their descriptions once the listing overflows, and the test fails | Keep one "Use when…" sentence, ~5 triggers and one `Not for`; move the rest to the body |
| Not in `hooks/skill-domains.json` | Listed in no project's profile; the manifest test fails | Add it to its domain |
| Settles a choice but has no line in `hooks/skill-moments.json` | Rarely loads: a description alone almost never fires the skill | Add the observable moment the choice comes up |
| No `## Workflow` | Undefined behavior when the skill is invoked | Add numbered steps |
| No `## What this skill is NOT for` | Unclear boundaries → collision with siblings | Bulleted list naming siblings |
| Body in Spanish | Drift from the working agreement (Kata artifacts ship in English) | Translate the prose (tables and code stay in English) |
| No intro, jumps straight to tables | Hard to skim in 5 seconds | Add 2-3 lines of framing |
| No expected-output block | User doesn't know what will come back | Add a realistic fenced example |
| Triggers only in English | Half the natural cases are lost — the user types the prompt in Spanish | Lead with the Spanish phrases |
| Name collides with a plugin skill (`plugin:skill`) | Resolution ambiguity | Pick a different `name` |
| Covers what a sibling already covers | Duplication → drift → docs out of sync | Merge or refine the scope of one of the two |
| Tutorial-shaped: teaches WHAT X is instead of DOING X on the user's material | It's reference doc, not a skill; misfires | Rewrite as review / producer / decision |
| Skill duplicated in `~/.claude/skills/` and `Kata/skills/` as physical directories (not junctioned) | Silent drift between copies | Junction, or delete one and link |
| Filename `skill.md` lowercased | Case-sensitive on Linux; the harness won't find it | Rename to `SKILL.md` |

## Collision detection

Before approving a new skill:

1. List the descriptions of every skill in `Kata/skills/*/SKILL.md`.
2. Look for overlap in trigger phrases — same keywords, same triggering verbs.
3. If two skills would both fire on the same user prompt, pick one:
   - **(a)** Narrow one: its `Not for` names the other, and its body NOT-for says why.
   - **(b)** Merge them if the real scope is the same.
   - **(c)** Split by scope if they're different but overlap on the surface.

An unresolved ambiguity becomes a dice roll every time the user types the prompt.

## Workflow

1. **Locate the SKILL.md** under review. Expected path: `skills/<name>/SKILL.md`. Confirm case (`SKILL.md`, not `skill.md`).
2. **Classify the shape**: review / producer / decision / stack-tech. If it fits none, that's the primary finding.
3. **Frontmatter check**:
   - `name` kebab-case, matches directory, unique in the pool
   - `description` is one line of at most 400 characters, with a "Use when…" sentence
   - About 5 quoted triggers, Spanish first
   - `Not for` names the closest sibling in backticks; the body's NOT-for lists the rest
   - The name is in `hooks/skill-domains.json`, and in `hooks/skill-moments.json` when it settles a choice
4. **Body structure check** by shape (use the table above as a matrix).
5. **House-style check**: English body prose, English in code/tables, zero project-specific paths or values.
6. **Anti-pattern pass**: walk the table, mark the ones that appear in the file.
7. **Collision check**: compare the description against `Kata/skills/*/SKILL.md` — grep for shared keywords.
8. **Report by severity**: blockers (never fires / fires wrong / unresolved collision) → structural (missing workflow / missing NOT-for / misclassified shape) → style (tone / length / references).

## Expected output

```
## Skill design review — `skills/supabase-migration-review/SKILL.md`

### Shape
Classified as **Review skill**. Structurally consistent with
`supabase-rls-review` and `github-actions-review`. OK.

### Blockers
- `description` has no `Not for`. Without it, collides with
  `supabase-rls-review` on prompts like "audit this migration with RLS in
  mind". Name that sibling there.
- Triggers only in English. Missing the Spanish ones ("cómo migro esto
  sin downtime", "supabase db push me falló"). The user types in Spanish
  most of the time — without them, the skill never fires.
- `description` is 1,240 characters. Over the 400 cap: it costs other
  skills their descriptions once the listing overflows.

### Structural
- Missing `## Workflow`. Without numbered steps, the behavior when
  invoked is undefined. Add between "Anti-patterns" and "Expected
  output".
- Missing `## What this skill is NOT for`. Boundaries with
  `supabase-rls-review` stay implicit.

### Collision detected
- Overlap with `supabase-rls-review`: prompts "revisa esta migración"
  and "does this migration have RLS problems?" would fire both. Refine
  this description to exclude the policy review, which the sibling
  covers better.

### Style
- Intro in Spanish ("Esta skill te ayuda a..."). Migrate to English.
- 3 concrete paths from one project in the examples
  (`src/db/migrations/`). Explicit anti-pattern from
  `docs/skill-design.md`: project-specific knowledge does not belong in
  a global skill. Replace with a placeholder (`<migrations-dir>/`) or
  move the example to that project's `CLAUDE.md`.

### House pattern OK
- `name` kebab-case, matches directory.
- Tables before prose. Good skim rhythm.
- Length 210 lines, within range.

### Summary
3 blockers preventing the skill from firing (or firing well).
1 unresolved collision with `supabase-rls-review`. 2 structural, 2
style. Block the merge until the blockers and the collision are
closed.
```

## What this skill is NOT for

- **Writing a skill from scratch**. This skill audits already-written SKILL.md files. For authoring, ask the model to produce it first and then run this review on the result.
- **Reviewing normal Markdown**: READMEs, ADRs, runbooks, project docs. This rubric is for skills; `adr-write` produces ADRs and does not audit them.
- **Auditing skills from other agent frameworks**: Cursor Rules, GitHub Copilot custom instructions, Windsurf rules, VSCode snippets. Each framework has its own format and triggers; this review only applies to the Kata pattern.
- **Auditing plugin skills** in the `plugin:skill` namespace (`cowork-plugin-management:X`, `anthropic-skills:X`). Each plugin dictates its own convention; it is not the meta-repo Kata's job to force the house pattern on them.
- **Deciding whether something should be a skill vs command vs MCP tool**. That meta decision lives in another skill (`mcp-vs-skill-vs-command`); this review assumes the "this IS a skill" classification is already made.
