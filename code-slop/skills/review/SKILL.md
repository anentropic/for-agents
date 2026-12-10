---
name: code-slop:review
description: Review code, tests included, for slop (code that is statistically likely but adds no value), such as one-off abstractions, checks that restate what was just done, tests that pin implementation details, untyped side-channel dicts and hand-rolled parsing. Reports each finding with a severity and a suggested treatment, and edits nothing. Use when asked to review a diff, PR, file or directory for slop or AI-generated cruft.
allowed-tools: Read, Glob, Grep, Bash
argument-hint: "[path, git range or PR diff; defaults to the current branch's changes]"
---

# Code slop review

Slop is code that is statistically likely but adds no value. It reads like real code, often
passes review, and costs every later reader. This skill finds it by judgement, not by pattern
matching. The catalogue in [references/patterns.md](references/patterns.md) describes each
pattern by what it does, so it applies to any language: Python, Rust, OCaml, TypeScript, Go,
SQL or anything else.

**Report, don't edit.** The output is a list of findings. Never change files, even when a fix
looks obvious: most treatments are deletions, and deleting code is the author's call.

## 1. Settle the scope

Use `$ARGUMENTS` if given:

- **A path** (file or directory): review the code there.
- **A git range** (`main..HEAD`, a commit): review the lines that range adds or changes.
- **Nothing:** review the current branch's changes against its base. Find the base with
  `git merge-base HEAD origin/main` (or the repository's default branch), then
  `git diff <base>...HEAD`, plus uncommitted changes from `git diff HEAD`.

When reviewing a diff, judge the changed code, but read enough of the surrounding code to
judge it fairly. Several patterns are only visible in context: a "reusable" helper is
disposable only if nothing else calls it, and a façade is load-bearing only if what it
supports is still needed. Search the codebase before claiming something has one caller or
no purpose.

For a large scope (more than a few thousand lines), say so and review it in parts rather than
skimming the whole: one directory or a few related files at a time, most recently changed
first where git history is available. Parts means splitting the work, not reading less: read
each part fully.

## 2. Read the catalogue

Read [references/patterns.md](references/patterns.md) before reviewing. For each pattern it
gives what it is, how it shows up, when it is *not* slop, a default severity and the usual
treatment. The "not slop" notes matter as much as the descriptions: a review that flags every
small helper or every negative assertion is itself slop.

## 3. Review

Read the code as a maintainer who has to live with it. For each candidate, ask:

1. **What does this code buy?** Name the concrete behaviour, bug or reader it protects or
   helps. If you can name one, it is probably not slop.
2. **What would be lost if it were deleted or inlined?** If the honest answer is "nothing",
   or "a test would fail that only checks this code exists", it is slop.
3. **Does the project already do this differently?** Local conventions win. A codebase that
   uses short names for a reason, or a test suite that deliberately pins log output because
   logs are its contract, is not slop for doing so.

Also follow the language's idioms. An immediately-applied closure is ordinary in OCaml; a
newtype is cheap in Rust and heavy in Java; "parse, don't validate" means different things in
a language with a strong type system and one without. Recommend the treatment that fits the
language in front of you.

Only report what you would defend in review. Leave out style preferences that no pattern
covers. Report a correctness bug as a finding only when it comes from a slop pattern (the regex
that mis-parses a quoted string, the range-checked test that hides a wrong formula). Other bugs
you happen to see go in a short "Seen in passing" list at the end, one line each, so they are
not lost.

## 4. Report

Group findings by severity, highest first. For each:

```markdown
### <short title>

- **Pattern:** <pattern name from the catalogue>
- **Where:** `path/to/file.ext:LINE` (or a range)
- **Severity:** high | medium | low
- **Confidence:** high | medium | low

<Two to four sentences: what the code does, why it is slop here, and what it costs.>

**Treatment:** <the specific change: delete X, inline Y into Z, replace the regex with the
format's parser, make the extra dict a typed field or drop it, rename A to B.>
```

Severity is about cost if the code stays, not about how sloppy it looks. Code that only tests
run is usually one step lower than the same shape in production code, unless it hides a bug.

- **high:** will cause or hide bugs, or will spread because other code will build on it (a
  side-channel dict that callers start depending on, a hand-rolled parser on untrusted input,
  a half-general primitive others will reuse).
- **medium:** makes the code harder to understand or change, without being a likely bug
  (tests that pin incidental details, single-use abstractions, thesaurus names).
- **low:** noise that costs reading time and little else (a redundant re-check, a needless
  abbreviation).

Start from the catalogue's default severity and move it up or down for the case in front of
you. A weak test that hides a real bug is high whatever its pattern's default; a risky shape
that tests already pin down can drop a step. Use **confidence** for how sure you are it is slop at all; mark it low when the answer
depends on intent you can't see, and say what would settle it.

End the report with:

- A count of findings by severity and by pattern.
- **Possible design issues:** if several findings share a root cause (for example, a
  hand-rolled parser and a side-channel dict that both exist because a data type is missing a
  field), say so once. Fixing the root cause usually removes the symptoms.
- **Seen in passing:** correctness bugs outside the catalogue, one line each, if any.
- If you found nothing worth reporting, say so plainly. Don't pad the report.

Then stop. If the user asks you to apply treatments, do it as a separate step, one finding at
a time, and run the project's tests afterwards.
