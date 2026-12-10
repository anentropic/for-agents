# for-agents

Claude Code plugins for AI-assisted development.

**Documentation:** https://anentropic.github.io/for-agents/

## Plugins

### doc-writer

Writes and reviews library documentation with a pipeline of agents: an Author drafts pages,
an Editor checks terminology, structure and prose, and a Persona tries to complete real tasks
using only the docs. Because the Persona never reads the source code, it catches the gaps that
builders don't see in their own docs.

### code-slop

Reviews code, tests included, for slop: code that is statistically likely but adds no value,
such as one-off abstractions, checks that restate what the code just did, tests that pin
implementation details, untyped side-channel dicts and hand-rolled parsing. It reports each
finding with a severity and a suggested treatment, and leaves the edits to you. The patterns
are described by what they do rather than by syntax, so the review works in any language.

```
/code-slop:review              # the current branch's changes
/code-slop:review src/foo/     # a file or directory
/code-slop:review main..HEAD   # a git range
```

The pattern catalogue is adapted from Ohad Ravid's
[The Big List of Slop](https://ohadravid.github.io/posts/2026-11-list-of-slop/), which names
the ten patterns and their treatments.

## Installation

Add this repository as a Claude Code plugin marketplace, then install the plugins you want from it.
In a Claude Code session:

```
/plugin marketplace add anentropic/for-agents
/plugin install doc-writer@anentropic-for-agents
/plugin install code-slop@anentropic-for-agents
```

Or from the terminal:

```bash
claude plugin marketplace add anentropic/for-agents
claude plugin install doc-writer@anentropic-for-agents
claude plugin install code-slop@anentropic-for-agents
```

Restart Claude Code afterwards so the plugin loads.

## Building the docs

```bash
uv sync --group docs
uv run mkdocs serve
```

## License

MIT
