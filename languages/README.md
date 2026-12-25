What the language implementations of weivel have in common and where they differ: the modules every one holds, the checks that keep them alike, how a new language is added, and the one place each language is its own, the seam through which it reaches C. What a module must do is the core's contract and how one language does it is that language's own docs, both linked from here.

- [structure.md](structure.md) - the modules every implementation holds, how they stand on one another, which each language holds, and how a new language is added
- [outside.md](outside.md) - everything a language implementation calls outside itself: the core's 37 functions, the standard's library, C binaries, and the operating system
- [reaching-c.md](reaching-c.md) - one row per language: the seam through which it reaches the core and a C library's definitions, linked down
- [writing-a-library.md](writing-a-library.md) - what the author of a library does, in any language that compiles to machine code: the table, the text it carries, and the three tests
