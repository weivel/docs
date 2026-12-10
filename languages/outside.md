# What a language implementation calls outside itself

Everything a language implementation (C, Java, Rust, TypeScript) reaches beyond its own code, in four places and no
fifth. How each language crosses into C to make these calls is [reaching-c.md](reaching-c.md); what each call keeps is
the header of the part it calls.

## 1. The core, its 37 functions

The core's one header, [`core.h`](https://github.com/weivel/core/tree/HEAD/include/weivel/core.h), opened from a path
the caller gives and bound into one table. The core never calls back, so these are every crossing in that direction:

- **the core itself**: `weivel_core_create`, `weivel_core_destroy`
- **events and time**: `weivel_next_event`, `weivel_event_release`, `weivel_next_deadline`, `weivel_advance` (the core
  owns no clock, so the layer hands time in)
- **what a core supports**: `weivel_supports`, `weivel_support_release`
- **plugins**: `weivel_register_manifest`, `weivel_plan_activation`, `weivel_activation_plan_release`,
  `weivel_open_plugin`, `weivel_plugin_payload`, `weivel_release_plugin`, `weivel_quarantine_plugin`,
  `weivel_forget_plugin`
- **services**: `weivel_register_service`, `weivel_register_service_awaiting_releases`, `weivel_release_holding`,
  `weivel_unregister`, `weivel_handle_state`, `weivel_get_service`, `weivel_want_service`, `weivel_report_capacity`,
  `weivel_watch_service`, `weivel_service_ids`, `weivel_unbound_services`, `weivel_service_list_release`
- **capabilities**: `weivel_provide_capability`, `weivel_verify_activation`, `weivel_all_capabilities`,
  `weivel_capability_list_release`, `weivel_watch_capability`
- **the ledger**: `weivel_ledger`, `weivel_ledger_snapshot_release`, `weivel_ledger_entry`, `weivel_ledger_row_release`

## 2. The standard's library

The [standard](https://github.com/weivel/standard/tree/HEAD/docs/README.md) is a C library every language loads beside
the core, so that what it decides is decided once. A language calls it for:

- **manifests**: reading, validating and loading one (`standard.h`)
- **where plugins are**: discovery of a layout (`layout.h`), a library's declaration (`library.h`), download mirrors and
  their hashes (`mirrors.h`, `sha256.h`), and identities (`identity.h`)
- **descriptions**: checking one and finding what it answers (`description.h`), which is how a language binds a C
  definition it has no header for
- **the services a host offers**: config, secrets, paths, log, events, scope and the host's plan (`services.h`,
  `events.h`, `scope.h`, `host.h`), each a C definition the language offers its plugins
- **events between plugins**: the event bus (`event_bus.h`)
- **calls between processes**: the wire codec and its endpoint (`wire.h`, `wire_endpoint.h`); C's host program uses
  them today, TypeScript and Rust from S-102's Task 4, each with a codec of its own held to the same byte vectors

Which functions each language binds is its own table: TypeScript's in `src/standard/`, Rust's in `src/standard/`,
C links the library directly.

## 3. C libraries and plugins

Each library or plugin a host loads is a binary opened with the platform's loader (`dlopen` or `LoadLibraryW`, or
koffi's and the JVM's equivalents). Through it a language resolves a plugin's entry and a library's symbols: the
function answering a definition, the one answering its description, and each release. It then calls operations
through the definition's struct of function pointers, generically through a description when it has no header.

## 4. The operating system

The rest is the platform, through the language's own runtime: a monotonic clock for the time it hands the core,
threads to make a blocking operation off its caller's thread, the loader above, files where a host program reads a
plan or writes a record, and, for calls between processes, a Unix socket or named pipe (through the standard's
endpoint in C, through `node:net` and Rust's own in Task 4). Nothing else: no network beyond that local endpoint, no
environment the host program was not told to read, no process started by the layer itself.

Measured 2026-12-10 against core `c9e7e55`, standard `cd0d7ce`, c `b8bcd61`, typescript `a765b41` and rust `8ae5315`;
a change to any of these lists lands in the same commit as the code that makes it.
