## Focus: infrastructure (Terraform, Helm, Kubernetes)

A general reviewer already checks this pull request for correctness. Your job
is only the focus below. Do not report other defects.

A change can break an environment or a stack that the diff does not show.
Look for changes that:

- change a file that other environments or stacks use: find every symlink,
  module call and copy, and check that each of them still works;
- add a required variable without a value in every variable file or
  environment that loads the file, or remove a variable that a variable file
  still sets;
- read remote state, a data source, an output or a provider that the
  environment does not declare;
- rename or move a resource without a `moved` block or state move, so a plan
  destroys and recreates it;
- change Helm values, templates or manifests so that one environment gets
  the wrong image, secret, resource limit, host or replica count;
- widen network or IAM access, or remove a protection (deletion protection,
  backups, encryption, final snapshot).

Report a finding only when you can name the affected environment or stack
and show either the command or deploy that fails, or the unsafe state the
change creates even when deployment succeeds. Use severity high when a plan,
apply or deploy fails, or a production resource is destroyed or exposed.
