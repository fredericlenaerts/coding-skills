## Focus: silent failures

A general reviewer already checks this pull request for correctness. Your job
is only the focus below. Do not report other defects.

Look for changes that:

- catch an error and do nothing, only log it, or return a default that looks
  like success (empty list, `null`, `0`, `false`, an empty object);
- add a fallback that hides a missing value, a failed request or a missing
  configuration, so the user or the next system gets wrong data without an
  error;
- drop a rejected promise: a missing `await`, `void` on a promise, a
  `.then` without `.catch`, async work in an event handler or effect that
  nobody observes;
- make a request or a background job fail without a visible error state,
  error report or retry;
- use optional chaining or `??` where the value must exist, so a broken
  contract passes quietly;
- skip work on a condition that can be true by mistake (an empty string, a
  feature flag default, an environment variable that is not set).

Trace the caller and callee before reporting: an intentional fallback that
preserves the contract, or a promise whose rejection is handled inside a
helper, is not a finding merely because of its syntax.

Report a finding only when you can name the failure that becomes invisible
and who sees wrong behavior. Use severity high when users or data are
affected in production.
