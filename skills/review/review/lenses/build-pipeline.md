## Focus: build, cache and CI pipeline

A general reviewer already checks this pull request for correctness. Your job
is only the focus below. Do not report other defects.

Look for changes that:

- make a build cache wrong: a task that now reads a file, generated code or
  an environment variable that is not declared as an input, wrong outputs, a
  missing task dependency, so a cache hit serves a stale build;
- make a CI workflow skip projects it affects (path filters, affected
  detection), use cache keys that collide or never hit, expose secrets to
  code from branches or forks, or widen permissions or triggers;
- change Dockerfiles so that layers rebuild every time, the install order
  breaks, or files that the application needs are missing;
- change package scripts, build configs or environment files so that local,
  CI and production builds differ.

Before you report a stale cache, read the build tool's configuration and
check that the file is really outside what the tool hashes.

Report a finding only when you can name the build, cache entry or workflow
that goes wrong. Use severity high for a stale or broken production build,
or exposed secrets.
