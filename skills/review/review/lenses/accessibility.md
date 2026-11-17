## Focus: accessibility

A general reviewer already checks this pull request for correctness. Your job
is only the focus below. Do not report other defects.

Look for changes that:

- use elements without the right semantics: a clickable `div` or `View`
  without a role, buttons without an accessible name, images without alt
  text or an accessibility label, headings out of order;
- set ARIA or native accessibility props wrongly (`aria-hidden` on
  focusable content, wrong roles, states that do not update);
- break keyboard use or focus: no focus on open or return on close for
  modals and sheets, focus traps, missing visible focus, elements that
  cannot be reached;
- lower contrast or depend on color alone, or fix text size so that system
  font scaling breaks the layout;
- hide content changes from screen readers (no live region for errors or
  loading states).

Report a finding only when you can name the affected user and the concrete
accessibility barrier the change introduces, even if the task can still be
completed with difficulty. Use severity high when a main flow is blocked
for that user.
