---
title: code-slop
description: A Claude Code plugin that reviews code and tests for slop patterns and suggests treatments
---

# code-slop

code-slop is a Claude Code plugin that reviews code for slop: code that is statistically likely
but adds no value. It reads tests and production code alike, reports each finding with a
severity and a suggested treatment, and leaves the edits to you.

The ten patterns it looks for, and their treatments, are adapted from Ohad Ravid's
[The Big List of Slop](https://ohadravid.github.io/posts/2026-11-list-of-slop/).

## Run a review

```text
/code-slop:review              # the current branch's changes against its base
/code-slop:review src/foo/     # a file or directory
/code-slop:review main...HEAD  # a git range
```

Claude can also start the review itself when you ask it to check a change for slop.

## How it decides

There is no grep or lint pass. Each pattern is described by what the code does, not by what it
looks like, so the same catalogue works for Python, Rust, OCaml, TypeScript or anything else.
For each candidate the review asks what the code buys, what would be lost if it were deleted
or inlined, and whether the project already does it differently. Each pattern also lists when
it is *not* slop, such as a negative assertion that pins a real regression, or an abbreviation
that is the ecosystem's convention, to keep false positives down.

Findings that touch more than one call site (a single-use helper, a façade nobody needs) are
checked against the rest of the codebase before they are reported.

## The patterns

| Pattern | Default severity | In short |
| --- | --- | --- |
| MacGyver Class | high | A half-general primitive cobbled from generic parts |
| Validate, Don't Parse | low | Re-checking what the code just guaranteed, instead of typing it |
| Load-bearing Façade | low | A wrapper kept alive only by what it wraps and its own tests |
| Paranoia-Driven Tests | medium | Asserting things that can't happen, or less than is known |
| Insanity-Driven Tests | medium | Asserting every log line, metric and call |
| Sneaky Dict Side Dish | high | An untyped map smuggled into a typed API |
| Thesaurus-Oriented Naming | medium | Distinctive names where plain ones fit |
| Pinching Keystrokes | low | Names and aliases shortened past meaning |
| Parsing XML with Regexes | medium | Regexes and string surgery on structured formats |
| Disposable Reusable Closure, Struct or Interface | medium | Abstractions built for reuse and used once |

It also reports two kinds of slop the article doesn't list: **parallel implementations** (a
second, drifting copy of a helper, scanner or fixture the codebase already has) and **process
residue in comments** (planning IDs, history and stale claims). These come after the catalogue
findings.

The full descriptions are in the plugin's
[pattern catalogue](https://github.com/anentropic/for-agents/blob/main/code-slop/skills/review/references/patterns.md).

## The report

Findings are grouped by severity. Each one names the pattern, the location, a severity (the
cost if the code stays) and a confidence (how sure the review is that it is slop at all),
followed by a short explanation and a specific treatment. The report ends with counts and,
where several findings share a root cause, a note on the design issue behind them. Correctness
bugs outside the catalogue that the review notices along the way are listed briefly at the end.

The review never edits files. Most treatments are deletions, and that call stays with you. Ask
Claude to apply a finding afterwards if you agree with it.
