# How the parts talk

Every path by which one part of a running weivel reaches another, what crosses it, and why it has that shape. The
rules each path keeps in full are in the docs it links to.

## Plugin to host

A plugin reaches the host, the core and every other plugin through its context and nothing else. The host builds the
context no later than it opens the plugin, hands it to the plugin's entry when it calls the entry's activate, and calls the
entry's optional deactivate when it releases the plugin. What the core reports about the plugin (a service revoked, a
refusal of reach, a want settled degraded) arrives as events the host dispatches to the plugin's listeners. A host
offers services of its own under `WEIVEL_HOST`, which a plugin resolves like any other service; the ones a host
commonly offers (config, secrets, paths and log, and a per-plugin scope of them) are defined by
[the standard's services](https://github.com/weivel/standard/tree/HEAD/docs/services.md). The context's rules
are [the contract's `context`](https://github.com/weivel/core/tree/HEAD/docs/contract/context.md), and the host's
[the contract's `host`](https://github.com/weivel/core/tree/HEAD/docs/contract/host.md).

## Plugin to plugin

Plugins never call each other except through a service or a capability. A plugin's manifest names the services and
capabilities it provides and consumes; the core decides what it may reach and which provider answers, and the plugin gets, wants or
watches a service, or lists a capability's implementations, through its context. What it receives is the provider's
own object, with no proxy, copy or wrapper, so calling it is a native call in the language that crosses nothing and
takes no lock. That is how weivel adds no cost to a call between plugins once it is resolved, and the benchmarks
hold it ([the cross-cutting rules](https://github.com/weivel/core/tree/HEAD/docs/contract/cross-cutting.md)). When the
provider stops, the core revokes the service and the consumer hears it as an event, so it stops calling; a want that
has not settled keeps waiting for another provider ([the contract's `context`](https://github.com/weivel/core/tree/HEAD/docs/contract/context.md),
under services and events).

## Language to core

A language implementation reaches the core through the core's one C header, and only through one wrapper of its own.
Structures go in and come back out; every structure starts with its size and only grows, so a layer built against an
older header keeps working against a newer core. The core never calls back: every change it makes lands in an event
queue, which the wrapper drains after each call and dispatches in the core's order, outside the core. Time is handed in
as a number, since the core owns no clock, opens no file, reads no environment and parses no format, and every plugin
object is an integer handle the layer maps to its own. Why the core never calls out is the core's
[docs](https://github.com/weivel/core/tree/HEAD/docs/README.md), and
[the conventions of the ABI](https://github.com/weivel/core/tree/HEAD/docs/abi.md) state what every call keeps. How
each language crosses into C is [languages/reaching-c.md](../languages/reaching-c.md).

## Language to a C library

A C library offers plugins its functions as services, and a host loads it as host services. The library declares
itself in a library declaration, which names its services and, for each function, one of two kinds: a bytes function,
which takes and answers opaque bytes, or a definition, a static struct of function pointers whose layout is the
library's own ([the library declaration](https://github.com/weivel/standard/tree/HEAD/docs/library.md)). A
definition is registered as the very pointer the library answered, so a plugin's call through it is a plain native
call into the library. A language that cannot read the library's C header binds the definition from its description,
data the library answers that lists every struct, member offset and operation, after the standard's check has
accepted it ([descriptions](https://github.com/weivel/standard/tree/HEAD/docs/descriptions.md)). No JSON crosses a C
boundary: data crosses as structures, bytes or the standard's value tree, and JSON enters C only through the
standard's readers ([manifests](https://github.com/weivel/standard/tree/HEAD/docs/manifests.md)). How each language binds a definition is [languages/reaching-c.md](../languages/reaching-c.md).

## A program to its provider

A host program asks a C library what to run through the standard's `weivel.host` service: the library's `start`
answers a plan (which libraries to load, which plugins to activate in which order, and whether to serve or run one
action), the program carries it out and tells the library what happened, and the library's `stop` answers the exit
code. The program decides nothing of its own and passes the clock in through `tick`
([the host service](https://github.com/weivel/standard/tree/HEAD/docs/services.md)). C, TypeScript and Rust are the languages
that ship a host program ([C's](https://github.com/weivel/c/tree/HEAD/docs/program.md), [TypeScript's `program` module](https://github.com/weivel/typescript/tree/HEAD/docs/modules/program.md),
[Rust's](https://github.com/weivel/rust/tree/HEAD/docs/program.md)).

## Plugin to plugin, by event

A plugin tells others something without knowing who listens through `weivel.events`, the standard's event service: its
manifest declares the topics it publishes and subscribes to, which is the whole grant, and the host delivers each event
at most once, in order per publisher, on its own thread at fixed points ([the standard's
services](https://github.com/weivel/standard/tree/HEAD/docs/services.md), under events).

## Process to process

A host program may serve, on a Unix socket or a named pipe only its user can reach, the capabilities its plugins
provide, and another host program may import them: each imported provider stands in the importer's core as a mirror
plugin, so a consumer calls it like any provider and is told, as a revocation, when its process ends. A call
that left and whose answer never came back is answered "outcome unknown", never "refused". Calls are
encoded by walking the contract's description, never as JSON; the frame and its payloads are
[the standard's wire](https://github.com/weivel/standard/tree/HEAD/docs/wire.md). Built in C's host program; TypeScript
and Rust follow (S-102), and every describable kind but a context and an answer's storage will cross (rev 25). Beyond
that, what crosses between processes is how a host program is told to end and the exit code its provider's `stop`
decides.

## What each path costs

Medians on CI runners and one workstation, from the kit's benchmarks unless named. A ratio is the path's time over the
same work done without weivel, the highest any runner measured
([the budgets](https://github.com/weivel/conformance/tree/HEAD/docs/benchmarks.md)).

| path | what it costs | measured |
|---|---|---|
| plugin to plugin, once resolved | nothing added: the provider's own object, a native call | by construction, held by the library-call definition row |
| resolving a service or capability (a call into the core) | 63 to 144 ns; through a language's wrapper 1.2 to 1.7 times the bare call | core control call, 2026-11-12; `control-call` rows |
| a plugin calling a C library's definition | 1.0 to 3.3 times the same call made directly from that language | `library-call` rows |
| a definition bound from its description (no header) | TypeScript 1.07 to 1.14, Java 1.3 to 3.1, Rust 3.1 to 4.8 times a hand-written binding | `described-call` rows |
| a blocking call from TypeScript, moved off its thread | 32 to 43 times a direct call: 99 to 146 us for koffi's worker hop | `blocking-call` rows; S-102 Task 1 |
| an event, publisher to subscriber | until the host's next delivery point, which a publish wakes; not yet measured | none |
| process to process, 64 bytes there and back | median 23 us, p99 37 to 40 us on Windows; 49 us and 92 to 98 us on Linux in Docker; 5 to 13 us with both pinned to one core | `weivel-benchmark-cross-process`, 2026-12-10 locally; CI budgets pending |
| process to process, 1 MiB | 0.43 to 0.48 ms on Windows, 0.31 ms on Linux in Docker | the same |

Most of a cross-process round trip is the operating system waking an idle core, which is why pinning cuts it fivefold.

## What is not built

- A service, with its constrained wants, does not cross between processes; only capabilities do (W-12).
- TypeScript and Rust neither serve nor import between processes yet (S-102 Task 4).
