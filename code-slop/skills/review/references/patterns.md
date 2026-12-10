# Slop pattern catalogue

Ten patterns, adapted from Ohad Ravid's
[The Big List of Slop](https://ohadravid.github.io/posts/2026-11-list-of-slop/). The names and
the default severities follow the article; the descriptions and examples here are written for
review across languages. The short examples are invented and only illustrate a shape. Judge
the code in front of you by what it does, not by whether it looks like an example. Two more
kinds of slop that the article doesn't list are at the end, under "Beyond the catalogue".

Tests are code. Every pattern can appear in test code as well as production code; two of them
(Paranoia-Driven Tests, Insanity-Driven Tests) are about what a test chooses to assert.

---

## MacGyver Class

**Default severity:** high

**What it is.** A new type or module that bolts general building blocks together (a
connection and a lock, a cache and a thread, a queue and a retry counter) into a low-level
primitive with no clear purpose of its own. It sits between the standard pieces and the actual
problem, solves neither well, and invites reuse it can't support.

**How it shows up.** A struct or class whose fields are two or three generic resources and
whose name is just those resources joined (`LockedChannel`, `RetryingQueue`). A home-grown
pool, cache, scheduler or event bus inside a feature change. Concurrency or resource handling
reimplemented next to a library or framework that already provides it.

**Not slop when** the project's job is to build that primitive, it is tested and documented
as such, and nothing standard fits. Then it may still belong in its own change.

**Treatment.** Look for the design problem that made the primitive seem necessary and fix
that. Prefer the standard library, the framework or an existing project utility. If the
primitive really is needed, suggest moving it to its own change with its own tests.

---

## Validate, Don't Parse

**Default severity:** low

**What it is.** The reverse of "parse, don't validate". Code does work that correctness
depends on (sorting, deduplication, normalising, inserting) and then checks that the work
happened, instead of either trusting the step or carrying the guarantee in a type.

**How it shows up.** A sort followed by an "is sorted" assertion. An insert into a map followed
by a lookup to confirm it is there. A trim or pad followed by a length check. An append
followed by a non-empty check. A freshly constructed value checked for null or `None`.

**Not slop when** the check guards a boundary the code doesn't control (input from a file,
network, user or another team's API), or when it is a deliberate invariant check in a
codebase that uses them consistently (debug assertions in a data-structure library).

**Treatment.** Delete the re-check. Where the guarantee matters downstream and the language
can express it, carry it in a type: a newtype or smart constructor (`SortedVec`, a private
OCaml type with a checked `make`, a branded TypeScript type), so the function that needs the
guarantee asks for the type instead of re-checking.

---

## Load-bearing Façade

**Default severity:** low

**What it is.** A wrapper that strings together a few steps behind one call, kept alive after
the thing it served has changed, because the wrapper itself has become something other code
"needs". Tests call it, other helpers call it, and nobody asks whether the chain is still
needed.

**How it shows up.** A `make_x` or `get_x` helper whose result is no longer used by the thing it
was built for. A setup function that builds a dependency the code under test stopped taking.
A test whose only assertion is that the façade returns something non-null. A refactor that
changed a type's fields but left the helpers that built the old ones.

Test callers don't count as uses. A helper whose only callers are its own tests is dead code
with a test suite. Modules exposed only for testing (a `Private` submodule, an `internal`
export, a test-only re-export) are not public API. Warning suppression (blanket
`allow(dead_code)`, `-warn-error -A`, leading underscores to silence unused warnings) is a
common reason such code survives; mention it when it is.

**Not slop when** the façade is the real, documented public entry point and outside callers
depend on it as an API.

**Treatment.** Follow the chain: for each step the façade performs, check that something still
needs its result. Remove the steps, and then the façade, that only exist to support each
other. Delete tests that only check the façade exists or returns something.

---

## Paranoia-Driven Tests

**Default severity:** medium

**What it is.** Tests of things that don't happen, or that no plausible change would break.
They assert the absence of arbitrary values, inequality to arbitrary values, or rejection of
inputs the type system or the caller already rules out. They pass forever and protect
nothing; when they do fail, it is because of an unrelated change.

The same goes for weak positive checks on a function with a known answer: a range, a prefix,
a constructor shape, a type, or "is not null" where the exact value could be asserted. These
are the most harmful form, because they look like coverage. A range check on a deterministic
conversion will pass a wrong formula.

**How it shows up.** `assert result != <some literal>`. `assert "<arbitrary string>" not in
output`. A mock asserted as not called when nothing could have called it. A test that a function
rejects an input of the wrong type in a statically typed language. A sequence of assertions
that one valid result isn't each of several invalid ones. A check that the value lies in
0..255, starts with an escape prefix, or is the right variant, when the exact value is known.
A check that a function returns a function, or that a freshly built object is an instance of
its class. A negative assertion straight after an exact one that already implies it. A test
whose name promises a property ("no node is created", "the scopes don't clobber each other")
that its assertions never look at.

**Not slop when** the absence is the behaviour: a regression test for a bug that once leaked a
secret into output, a check that a filtered value really is filtered, a test that a
side-effecting call is skipped on a dry run, a check that an error message no longer names the
wrong cause. Ask what bug the test would catch. If the answer is concrete (often a comment or
docstring names it), keep it. A test that pins a third-party behaviour the code relies on, so
the suite notices if that behaviour changes, is also deliberate. So are invariant checks over
generated inputs (a property-based test asserting a range or a round-trip for every input),
and range checks that sit beside exact example assertions. The weak-check rule applies only
when the weak check is the *only* check on a function with a known answer.

**Treatment.** Delete the assertion, or the test if nothing is left. Where a negative or weak
check is standing in for a missing exact one, replace it with an exact assertion on the
expected value. Say so if the exact assertion would fail today: the weak check may be hiding
a real bug, which raises the finding's severity.

---

## Insanity-Driven Tests

**Default severity:** medium

**What it is.** Paranoia taken to the line level: tests that restate the implementation one
statement at a time. Every log call, metric, counter, intermediate call and argument is
asserted, so the test is a second copy of the code that fails on any change, whether the
behaviour changed or not. These are change-detector tests.

**How it shows up.** Asserting on log messages or log levels. Asserting a metric or timer was
recorded with a value above zero. Asserting the exact sequence of calls on several mocks.
Snapshotting internal structures that aren't part of any output. A test whose assertions read
like the function body in order. A test that computes the expected value with the code's own
logic (sorts with the implementation's sort key, then asserts the result equals that sort)
instead of stating the answer. Assertions on internal counters or private state.

**Not slop when** the log line, metric or call is the contract: an audit log required by
policy, a metric that alerts depend on, a protocol whose message order matters. Then test it
once, on purpose, with a name that says why.

**Treatment.** Delete the assertions that restate the implementation. Keep, or write, one
assertion on the observable result.

---

## Sneaky Dict Side Dish

**Default severity:** high

**What it is.** An untyped side channel bolted onto an otherwise typed API: an extra map,
dictionary, JSON blob, `**kwargs`, `Any`, `HashMap<String, Value>` or `extra` field used to pass
or return things too awkward to add properly. It hides the real interface, gets no type
checking, and once callers read keys from it, it can't be removed.

**How it shows up.** A function that returns its real result plus a dict of "stats" or
"metadata". A parameter named `extra`, `context`, `options` or `meta` that is a loose map in a
codebase that otherwise uses typed records. Stringly keyed lookups (`result["took_ms"]`) right
next to typed field access. A new optional `dict` field added to a typed model for one caller. Two typed relatives
count too: a module-level registry keyed by object identity (a weak map or set that records
a fact about a value outside its type), and a typed value built or patched through
string-keyed maps of its own field names, so a renamed field silently drops data. A port or
interface whose return type is a loose map, with each implementation filling different keys,
is the same pattern at an API boundary.

**Not slop when** the data really is open-ended (user-defined attributes, pass-through headers,
plugin configuration) and the code treats it as opaque.

**Treatment.** Decide whether the data matters. If it does, give it a typed home: a field,
a record, a variant, a separate return value with a name. If it doesn't, remove it. Flag this
one even when the rest of the change looks fine; it is the pattern most likely to become
permanent. Lower the severity when tests pin every key (a round-trip property test, say),
but still report it.

---

## Thesaurus-Oriented Naming

**Default severity:** medium

**What it is.** Names chosen to sound distinctive rather than to say what the thing is: a
`Conduit`, `Nexus` or `Orchestrator` where `Connection`, `Link` or `Runner` would do, or a
qualifier (`Smart`, `Enhanced`, `Unified`, `Mid`) that distinguishes the thing from nothing.
Readers have to learn a private vocabulary, and the code becomes easier for a model to edit
than for a person to read.

**How it shows up.** Several near-synonyms for one concept in the same change. A name with a
qualifier where no unqualified version exists. Metaphorical names for plain operations. A new
term for something the codebase or its domain already has a word for.

**Not slop when** the term is the domain's own (an "orchestrator" in a container scheduler, a
"conduit" in plumbing software) or the project's established vocabulary.

**Treatment.** Suggest the plainest name that is accurate, preferring a word the codebase
already uses for the concept. Drop a qualifier unless there is a second variant it
distinguishes from.

---

## Pinching Keystrokes

**Default severity:** low

**What it is.** Names shortened past the point of meaning: single letters and clipped words
outside tight scopes, and import aliases nobody else uses.

**How it shows up.** Module or package aliases that aren't the ecosystem's convention
(`import json as j`). Locals such as `d`, `dd`, `tmp2`, `res_p` that live longer than a few
lines. Abbreviated parameter names in public signatures. Several declarations crammed onto one
line.

**Not slop when** the abbreviation is a convention of the language or ecosystem (`np`, `pd`,
`ctx`, `i` in a loop, `x :: xs` in a pattern match, `Ok`/`Err`), a domain's standard notation
(math, physics), or confined to a scope of a few lines.

**Treatment.** Use the full name, or the ecosystem's standard alias.

---

## Parsing XML with Regexes

**Default severity:** medium (high on untrusted input)

**What it is.** Structured formats handled with regexes, `split`, `replace` or string slicing
instead of a parser or serialiser: pulling a field out of JSON with a regex, building a URL,
SQL, shell command, CSV line or quoted string by concatenation, escaping by chained `replace`
calls. It works for the cases tried and fails on the first value with a quote, newline,
delimiter or nesting in it.

**How it shows up.** A regex over JSON, XML, HTML, TOML, YAML or a URL. Chains of `replace` for
escaping. String-formatted SQL, shell commands or paths. Splitting CSV on commas. Hand-written
query-string building.

**Not slop when** the format is truly flat and fixed (a known log prefix, a version string with
a published grammar), when no parser is available and the code is honest about its limits, or
when this code *is* the serialiser: a query builder's one literal-escaping function, kept in one
place, documented with the format's rule and tested on hostile values, is the library the
treatment would point to. Test fixtures that build statements from the test's own literal
constants are also fine.

**Treatment.** Use the format's parser or serialiser, the query builder's parameters, the
URL library, the shell-quoting function. Also ask why the code is holding serialised text at
all: often it should have received the structured value instead, and fixing that removes the
parsing.

---

## Disposable Reusable Closure, Struct or Interface

**Default severity:** medium

**What it is.** An abstraction built for reuse and used once: a named closure or lambda called
in one place, a two-field struct or class used by one function, an interface or trait with one
method and one implementation, a helper module with one caller. Each adds a name and an
indirection a reader has to follow, with no second use to justify it.

**How it shows up.** A local function defined and then called once on the next line. A
config or parameter object passed to exactly one function. A protocol, trait or interface
with a single implementor, introduced in the same change. A "utils" function with one call
site. A wrapper type that only forwards.

**Not slop when** the abstraction earns its keep another way: it names a step that would
otherwise be unreadable, it is a seam tests use to substitute a dependency, it is the
language's idiom (an OCaml `let` helper, a Rust newtype for type safety, a Go interface defined
at the consumer), or a second use is already in the same change or clearly planned. Check
the call sites before reporting this one.

**Treatment.** Inline it. Keep the name only if it clarifies a step, as a comment or a plain
variable.

---

## Beyond the catalogue

Two kinds of slop are not in the article but turn up in almost every codebase that has had a
lot of generated code. Report them under their own names, at low or medium severity, after
the catalogue findings.

**Parallel implementation.** A second, often slightly different, copy of something the
codebase already has: a helper re-implemented in another file, a scanner or parser next to the
shared one, a test fixture copied into each test file, a value the serialiser already
produces written out again by hand. The copies drift apart, and the drift is where the bugs
are. Treatment: call the existing one, and say which copy is canonical if they already
disagree.

**Process residue in comments.** Comments and docstrings that record how the code came to be
rather than what it does: planning or review IDs, phase names, "until plan X lands", incident
history, or claims that were true when written and are now false ("not yet implemented",
"the only caller"). Stale comments are the worse case, because readers trust them. Treatment:
delete the history, fix or delete the stale claim, and keep only what a reader of the current
code needs. Leave a comment that explains a non-obvious *why*, even when it cites an issue.
