# Architecture

cloud-init is an orchestration layer that connects cloud-provided instance data
to operating-system configuration.

At a high level, its runtime has four responsibilities:

1. **Discovery** — determine whether the machine is a supported cloud instance
   and identify the datasource.
2. **Collection** — retrieve metadata, user-data, vendor-data, and network
   configuration.
3. **Transformation** — merge configuration, classify input, and construct
   distro-aware runtime objects.
4. **Execution** — run ordered configuration modules and scripts while
   preserving state across runs.

## The main runtime path

A simplified execution path looks like this:

```text
system boot
  |
  v
ds-identify
  |
  v
cloud-init CLI / systemd stage
  |
  v
stages.Init
  |
  +--> read system configuration
  +--> initialize cloud-init paths
  +--> discover and fetch datasource
  +--> cache instance data
  +--> consume user-data and vendor-data
  +--> build merged module configuration
  |
  v
config.Modules
  |
  +--> select modules for the current stage
  +--> apply distro and activation rules
  +--> enforce execution frequency
  +--> run module handlers
  |
  v
operating-system side effects
```

The actual boot sequence is described in [[Boot Stages]]. The input-processing
sequence is described in [[Data Flow]].

## Major code boundaries

| Boundary | Primary location | Responsibility |
| --- | --- | --- |
| CLI and stage orchestration | `cloudinit/cmd/main.py` | Parse commands and invoke local, network, config, and final work. |
| Lifecycle coordinator | `cloudinit/stages.py` | Read configuration, initialize paths, fetch and activate a datasource, consume data, and apply network configuration. |
| Datasources | `cloudinit/sources/` | Implement cloud-specific detection and metadata access. |
| Distro abstraction | `cloudinit/distros/` | Encapsulate operating-system-specific users, packages, hostnames, services, and files. |
| User-data handlers | `cloudinit/handlers/`, `cloudinit/user_data.py` | Classify and process cloud-config, scripts, MIME parts, includes, and custom handlers. |
| Configuration modules | `cloudinit/config/` | Implement individual configuration behaviors such as users, SSH, packages, storage, and scripts. |
| Module runner | `cloudinit/config/modules.py` | Resolve `cc_*` names, filter modules, enforce frequency, and invoke `handle()`. |
| Persistence and paths | `cloudinit/helpers.py`, `cloudinit/persistence.py` | Define state locations, instance identity, semaphores, and cached objects. |
| Networking | `cloudinit/net/` and distro implementations | Select, render, and apply network configuration. |
| Reporting and logging | `cloudinit/reporting/`, `cloudinit/log/` | Record stage, module, timing, and error information. |

## `stages.Init` is the lifecycle coordinator

The `Init` object in `cloudinit/stages.py` is the central runtime object. It
provides access to:

- the effective system configuration;
- cloud-init filesystem paths;
- the selected distro implementation;
- the active datasource;
- instance identity;
- cached metadata and user-data;
- network configuration;
- reporting context.

The lifecycle is intentionally staged. For example, the datasource must be
available before cloud-provided metadata can affect the merged configuration,
and user-data must be consumed before the final `Modules` object can represent
the complete configuration.

## Datasources and distros solve different problems

A **datasource** answers:

> Where does this instance's metadata and initialization input come from?

A **distro implementation** answers:

> How should this operating system apply a requested change?

For example, an EC2 datasource may provide an instance hostname and network
metadata, while an Ubuntu or Rocky Linux distro implementation determines which
files and commands should configure that system.

When adding code, preserve this separation:

- cloud-specific behavior belongs in a datasource;
- operating-system behavior belongs in a distro implementation;
- generic behavior belongs in shared helpers or a configuration module.

## Configuration modules are the behavior layer

Most user-visible functionality is implemented as a `cc_*` module under
`cloudinit/config/`.

A module normally contains:

- metadata describing supported distributions and execution frequency;
- a `handle()` function;
- documentation and configuration schema;
- unit tests and, where necessary, integration tests.

The module list and order are configuration-driven. The default lists are
generated from [`config/cloud.cfg.tmpl`](https://github.com/canonical/cloud-init/blob/main/config/cloud.cfg.tmpl),
not hard-coded in the Python module runner.

See [[Module System]] for selection, ordering, frequency, and idempotence.

## Important execution boundaries

When tracing a behavior, identify these boundaries in order:

1. **Boot boundary** — which stage or systemd service invokes the work?
2. **Datasource boundary** — which platform supplied the input?
3. **Input boundary** — was the value from system config, metadata, vendor-data,
   or user-data?
4. **Module boundary** — which `cc_*` module consumed the value?
5. **Distro boundary** — which operating-system implementation applied it?
6. **State boundary** — was the work skipped because of a semaphore, instance ID,
   or cached result?
7. **External boundary** — did a subprocess, network service, package manager,
   or systemd unit accept the requested change?

This model helps separate cloud-init bugs from image, distribution, network, or
external-service problems.

## Best files to read first

For a first code-reading pass:

1. [`cloudinit/cmd/main.py`](https://github.com/canonical/cloud-init/blob/main/cloudinit/cmd/main.py)
2. [`cloudinit/stages.py`](https://github.com/canonical/cloud-init/blob/main/cloudinit/stages.py)
3. [`cloudinit/sources/__init__.py`](https://github.com/canonical/cloud-init/blob/main/cloudinit/sources/__init__.py)
4. [`cloudinit/config/modules.py`](https://github.com/canonical/cloud-init/blob/main/cloudinit/config/modules.py)
5. [`cloudinit/helpers.py`](https://github.com/canonical/cloud-init/blob/main/cloudinit/helpers.py)
6. The specific datasource, distro, module, and test involved in the behavior

Read the implementation together with its tests. The tests often define edge
cases around first boot, cache reuse, datasource absence, malformed metadata,
module frequency, and distro applicability more precisely than comments do.

## Architecture questions for contributors

Before changing code, ask:

- Which stage owns this behavior?
- Is the behavior generic, cloud-specific, or distro-specific?
- What happens when no datasource is found?
- What happens on a second run?
- Can cached state make the behavior appear different?
- Does the change affect network ordering or boot completion?
- Which distributions and datasources need coverage?
- Is the external side effect observable and testable?
