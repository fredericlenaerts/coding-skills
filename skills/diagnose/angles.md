# Hunt angles

Each hunter gets one angle. Give it the angle's section from this file.

### History

The bug started at some point. Find what changed. Use the bad ref and the
good ref from the blackboard. Read `git log <good ref>..<bad ref>`, then the
diffs of the commits that touch the stack trace's files, their callers, or
the data they read. If the good ref is unknown, read
`git log --since=<date> <bad ref> -- <paths>` from a few weeks before the
bug started. Use `git log -S<text> <bad ref>` and
`git blame <bad ref> -- <path>` on the lines of the stack trace. If the bad
ref is the working tree, use the base branch as the remote has it, such as
`origin/main`, as the ref for history. Also look for a dependency version
change in the lockfile and a configuration change in the same range. A change that only moved code can
still change the order of calls or the time when a value is read. To tie a
change to the start of the bug, your check can be a Sentry question: the
event count per release, or the first release with the error. The main agent
gets the answer through its reader.

### Data

Follow the value that is wrong, or that causes the crash, back to where it
comes from: an API response, storage, a route parameter, a form, a cache, a
default. At each step, ask which input makes it wrong: a null or undefined
value, an empty string or list, zero treated as missing, an unknown enum
value, a different date or number format, a field that the API contract marks
as optional, a shape from an older app version still in storage. Compare the
code's types with the API contract or the schema, not with what the code
expects.

### State and timing

Look at the order of events. Ask which order makes the bug happen: a request
that returns after the screen closed, two requests that race, a missing
`await`, an effect that runs with a stale value, a cache that returns old
data, a retry that runs twice, a listener that is added twice or never
removed, a value read before it is set at startup, a session that expires
during a request, an app that comes back from the background. Find the code
that sets the order and the code that assumes it.

### Environment

Look at what differs between the sessions with the bug and the sessions
without it. Use the facts: the platform, the OS version, the app or browser
version, the device, the language, the time zone, the network, a feature
flag, an experiment group, a build setting, an environment variable. For each
difference that the facts show, find the code that behaves differently
because of it. Check platform-specific files and the configuration that the
build reads.

You cannot read Sentry. Your check can be a Sentry question: a tag to
compare between the events with the bug and the events without it, a count
split by release or browser, or a breadcrumb to look for just before the
error. Write the exact question, the issue or the query with the project and
the period, and both results. The main agent gets the answer from Sentry
through its reader.

### Error path

The symptom can be wrong. Check how the error is caught, wrapped, logged and
reported. Ask whether the stack trace shows where the error started, or only
where a wrapper threw it again. Ask whether a catch block hides the first
error and a later one is reported instead, whether a log or a Sentry event
reports a normal case as an error, and whether the reported count includes
retries or duplicates. Find the first place where the real error happens.
