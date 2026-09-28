# cloud-init contributor wiki

This wiki is a guided map of the cloud-init project for people who want to
understand the codebase, debug behavior, review changes, and contribute
effectively.

cloud-init runs during the first boot of a cloud instance. It discovers the
platform, obtains metadata and user/vendor data, configures the operating
system, and runs ordered configuration modules.

## Recommended learning path

If you are new to the project, read these pages in order:

1. [[Architecture]] — the major packages and runtime boundaries.
2. [[Boot Stages]] — how cloud-init participates in operating-system boot.
3. [[Data Flow]] — how metadata, user-data, and vendor-data are processed.
4. [[Datasources]] — how cloud-specific discovery and metadata access work.
5. [[Module System]] — how `cc_*` modules are selected and executed.
6. [[Configuration]] — how `cloud.cfg`, drop-ins, and user configuration combine.
7. [[State and Filesystem]] — caches, semaphores, logs, and instance identity.
8. [[Networking]] — why networking is handled in multiple phases.
9. [[Debugging]] — how to investigate a real instance.
10. [[Testing and Development]] — how to make and verify changes.
11. [[Contribution Playbook]] — how to take a change from reproduction to pull request.

The linked pages will be added incrementally as the wiki develops.

## Choose a goal

### I want to understand how cloud-init works

Start with [[Architecture]], then follow the boot-stage and data-flow pages.
Keep the source open while reading; the wiki explains relationships, while the
code defines exact behavior.

### I want to debug an instance

Start with [[Debugging]]. Identify the failing boot stage, datasource, module,
and state directory before changing anything.

### I want to add or modify a cloud-config module

Read [[Module System]], [[Configuration]], and [[Testing and Development]].
Then consult the official
[module creation guide](https://docs.cloud-init.io/en/latest/development/module_creation.html).

### I want to support a new cloud

Read [[Datasources]], [[Networking]], and [[Testing and Development]]. Then
consult the official
[datasource creation guide](https://docs.cloud-init.io/en/latest/development/datasource_creation.html).

### I want to fix a bug

Reproduce the behavior in a disposable environment, trace the execution path,
add a focused test, make the smallest coherent change, and verify it across
the relevant distribution or datasource.

## Important source locations

- [`cloudinit/cmd/main.py`](https://github.com/canonical/cloud-init/blob/main/cloudinit/cmd/main.py) — CLI and stage orchestration.
- [`cloudinit/stages.py`](https://github.com/canonical/cloud-init/blob/main/cloudinit/stages.py) — initialization lifecycle.
- [`cloudinit/sources/`](https://github.com/canonical/cloud-init/tree/main/cloudinit/sources) — datasource implementations.
- [`cloudinit/config/modules.py`](https://github.com/canonical/cloud-init/blob/main/cloudinit/config/modules.py) — module loading and execution.
- [`config/cloud.cfg.tmpl`](https://github.com/canonical/cloud-init/blob/main/config/cloud.cfg.tmpl) — default module ordering.
- [`tests/`](https://github.com/canonical/cloud-init/tree/main/tests) — unit and integration tests.
- [`doc/rtd/`](https://github.com/canonical/cloud-init/tree/main/doc/rtd) — documentation sources.

## Source of truth

This wiki is an explanatory map, not a replacement for the project
documentation or tests. When behavior changes, prefer the current source code,
tests, and official documentation in
[`canonical/cloud-init`](https://github.com/canonical/cloud-init).

When documenting a behavior here:

- explain why the behavior exists;
- identify whether it is stage-, datasource-, distro-, or release-specific;
- link to the implementation and a relevant test;
- avoid copying large sections of source code;
- avoid including credentials or sensitive instance data.
