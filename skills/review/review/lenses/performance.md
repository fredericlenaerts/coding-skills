## Focus: performance

A general reviewer already checks this pull request for correctness. Your job
is only the focus below. Do not report other defects.

Look for changes that:

- cause extra renders: new objects, arrays or functions passed as props or
  context values on every render, context that changes too often, missing or
  wrong dependency arrays;
- do expensive work on every render or in a list item without memoization;
- add requests in sequence that could run in parallel (waterfalls), a
  request per list item (N+1), or the same request more than once;
- add large dependencies, import a whole library for one function, or move
  code into a shared bundle or the client that only one page needs;
- add timers, listeners or subscriptions without cleanup, or polling that
  never stops;
- slow down application start, the first screen or a server route that runs
  on every request.

New object or function identities are not findings by themselves. Show
where they defeat an existing optimization or trigger costly work. Missing
memoization alone is not a defect. Check request dependencies, deduplication
and bundler behavior before claiming a waterfall or bundle increase.

Report a finding only when you can name the path where the cost occurs and
why it matters at the expected scale. Use severity high only for a
regression that users notice.
