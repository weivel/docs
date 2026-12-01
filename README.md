weivel is a plugin platform: a host loads plugins, and weivel decides whether each one is compatible, the order they activate in, what each may reach and which provider answers it, how a wait for a service settles, and what is revoked when a plugin stops. Those decisions are made once, in a core written in C, so a plugin in any language meets the same ones. Around the core stand a replaceable C library of defaults, the standard, which reads the JSON manifest, finds plugins on disk and defines the services a host offers; one language implementation each for C, Java, Rust and TypeScript, which carries out the core's answers in its language and decides nothing; and a conformance kit, which holds every one of them to one body of vectors and checks. This tree is the top of weivel's docs: how the repositories relate and talk, what weivel never forces on its users, and what every language implementation holds. Anything about one repository lives in that repository's own `docs/`, which the docs here link down into.

- [architecture/](architecture/) - how weivel fits together: what each part owns, every path by which the parts talk, and what weivel never forces
- [languages/](languages/) - what every language implementation holds, how a new one is added, and how each language reaches C

<!-- generated: org-repos -->
- [weivel/c](https://github.com/weivel/c) - The C language implementation of weivel, for a host written in C that runs plugins written in C.
- [weivel/conformance](https://github.com/weivel/conformance) - The conformance kit is weivel's exam: the one place that says what every weivel engine must do, and the checks that hold every weivel repository to its rules.
- [weivel/core](https://github.com/weivel/core) - The core is weivel's plugin engine, written in C: the one place the plugin platform's decisions are made, so every language implementation that wraps it sees the same decisions.
- [weivel/java](https://github.com/weivel/java) - The Java language implementation of weivel, for a host written in Java that runs plugins written in Java.
- [weivel/rust](https://github.com/weivel/rust) - The Rust language implementation of weivel, for a host written in Rust that runs plugins written in Rust.
- [weivel/standard](https://github.com/weivel/standard) - The weivel standard is the default layer weivel ships beside its core: one C library that a host may link or ignore, holding everything the core deliberately does not know.
- [weivel/typescript](https://github.com/weivel/typescript) - The TypeScript language implementation of weivel: a package that binds the C core and the C standard through koffi, a native addon that calls C from JavaScript, so that a plugin written in TypeScript or JavaScript can be hosted.
<!-- end generated -->
