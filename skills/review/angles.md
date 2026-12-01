# Review angles

Each finder gets one angle. Give it the angle's section from this file.

## Correctness angles

### A. Line by line

Read each hunk line by line. Then read the whole function around each hunk. A
bug in an unchanged line of a changed function is in scope: the change exposes
it again, or fails to fix it. For each line, ask which input, state, timing or
platform makes the line wrong. Look for a wrong or inverted condition, an
off-by-one error, a null or undefined access, a missing `await`, a check that
treats zero as missing, a copy that uses the wrong variable, an error that a
catch block hides, and a regex character that is not escaped.

### B. Removed behavior

For each line that the diff removes or replaces, name the rule or the behavior
that the line enforced. Then find where the new code enforces it. If you
cannot find it, report it: a removed guard, a removed error path, a weaker
validation, or a removed test that covered a real case.

### C. Callers and callees

For each function that the diff changes, find its callers with Grep. Check if
the change breaks a call site: a new precondition, a changed return shape, a
new exception, or a new dependency on timing or order. Also check the callees:
does another change in the same diff make a call unsafe?

### D. Language traps

Look for the known traps of the diff's language and framework. Examples: in
JavaScript, a check that treats zero as false, `==` type coercion, a closure
that captures a loop variable; in Python, a mutable default argument, a
closure that binds late; in Go, a write to a nil map, a captured range
variable; SQL injection; time zone and daylight saving errors; equality on
floats. Report each trap that the diff adds.

### E. Wrappers

When the diff adds or changes a type that wraps another type (a cache, a
proxy, a decorator, an adapter), check that each method calls the wrapped
instance. It must not go through a registry, a session or a global that leads
back to the wrapper. Example: a cache provider holds a `delegate` field, but
loads by ID through `session.get(...)` instead of `delegate.get(...)`. Then the
call enters the cache again, or recurses. Also check that the wrapper forwards
every method that the callers use.

## Cleanup angles

Use these angles only with `--cleanups`. For these angles, `failure_scenario` names the cost: what is duplicated,
wasted or harder to maintain.

### Reuse

New code that rewrites something the codebase already has. Search the shared
modules and the files near the change. Name the existing helper to call
instead, and check that it does the same job.

### Simplification

Complexity that the diff adds: state that can be derived, near copies of the
same code, deep nesting, dead code. Name the simpler form that does the same
job.

### Efficiency

Work that the diff wastes: repeated computation or I/O, independent operations
that run one after the other, blocking work at startup or on a hot path, and a
long-lived closure that keeps a large scope in memory. Name the cheaper form.

### Depth

A change that patches a symptom instead of the cause. A special case added to
shared code is a sign that the fix is at the wrong level. Name the general
change, and say if it needs files outside the diff.

## Conventions angle

### Conventions

Find the instruction files that govern the changed code: the `CLAUDE.md`,
`CLAUDE.local.md` and `AGENTS.md` at the repository root, and in each
directory above a changed file. A directory's file applies only to the files
at or below it. Also read each file that one of them imports with `@path`. Use
a separate command for this search, with each pattern in quotes. Take the
user's own `~/.claude/CLAUDE.md` only from your context. Do not search for it
or read it.

Report only a clear break of a rule that one of these files states. In
`failure_scenario`, quote the rule and name its file.

## Sweep

You get the list of findings that were kept. Read the diff and the functions
around each hunk again. Look only for defects that are not on the list. Do not
check the listed findings again. Look first where a first pass often misses:
removed code, error and cleanup paths, callers outside the diff, concurrency
and order, boundary values, differences between configurations or platforms,
and test changes that hide a defect. Report up to 8 new candidates. If you
find none, return an empty list. Do not add weak items to fill it.
