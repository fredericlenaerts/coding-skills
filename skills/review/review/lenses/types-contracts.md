## Focus: types and API contracts

A general reviewer already checks this pull request for correctness. Your job
is only the focus below. Do not report other defects.

Look for changes that:

- weaken types: `any`, `as` casts, non-null assertions (`!`), `@ts-ignore`,
  `@ts-expect-error`, or `unknown` cast without a check, where a wrong value
  can now reach runtime;
- break a discriminated union: a new variant that a `switch` or a check does
  not handle, a missing exhaustive check;
- change the shape of an API request or response, a spec, generated types or
  a mock, without the matching change in every consumer;
- change exports, props or the behavior of a shared package that other
  applications use;
- break older deployed clients against a new server, or new code reading
  data persisted by an older version; check the supported versions and
  rollout order instead of assuming all consumers update together;
- parse external data (API responses, storage, URLs, CMS content) without
  validation where the type claims more than the data guarantees.

A cast or missing runtime validator alone is not a finding. Name a reachable
invalid value, check upstream validation and guards, and show its consequence.

Report a finding only when you can name the consumer or the value that
breaks. Use severity high when a consumer breaks in a normal situation.
