# Writing a library

A library that offers services to plugins may be written in any language that compiles to machine code and can export a
C function. No list says which: nothing in weivel asks what a library was written in, and none of it needs C or a C
compiler. This page is what an author does, with C, Rust and Zig as examples; the same small library stands complete in
each of the three in [the conformance kit](https://github.com/weivel/conformance/tree/HEAD/docs/proof.md).

## What a library is

Three things, handed to a user as two files, the shared library and its `library.json`:

1. **A table for each service**: a struct that begins with its `size` and a context, then one function pointer for each
   operation. A caller calls through it directly.
2. **A text** that says what each table holds, carried inside the library and answered by one exported function. Its form
   is [the standard's](https://github.com/weivel/standard/tree/HEAD/docs/contracts.md). It names no offset and no size.
3. **A declaration**, [`library.json`](https://github.com/weivel/standard/tree/HEAD/docs/library.md), which can be read
   without running the library: its name, its version, the function answering the text, and each contract with its
   revision.

Write the text by hand, or let `weivel-describe --text` make it from a C header, if you have one.

## Carrying the text

One file, embedded when the library is built, ended by a NUL:

| language | the line |
|---|---|
| C | the bytes of the file, written into a source by the build |
| Rust | `const CONTRACTS: &str = concat!(include_str!("words.contracts"), "\0");` |
| Zig | `const contracts: [:0]const u8 = @embedFile("words.contracts");` |

Then export a function that answers its address, and one for each table. The structs are laid out as C does: `#[repr(C)]`
in Rust, `extern struct` in Zig. The few structs of the standard's own, with their offsets and the numbers of a status,
are in [a table](https://github.com/weivel/standard/tree/HEAD/docs/structs.md).

## The three tests

A machine cannot see from a finished library what its functions take, so an author needs all three:

| test | what it finds |
|---|---|
| `weivel-library check library.json` | the declaration and the text disagree, a function is not exported, a table has another size, a contract copied from the standard is not the standard's |
| the layout test: print every offset your compiler chose and compare the list with `weivel-library layout` | a member forgotten, added, of another width, or in another's place |
| a program that calls every operation through the description and compares each answer | a function in another's place, a table under the wrong contract, arguments in another order than the text says |

A host does the first at every load. The last two are the author's alone, and the third is the only thing that finds two
functions of one shape that were swapped.

## Nothing may unwind out

A crash must not travel from the library into its caller. Each function catches its own and answers a refusal, or the
program ends.

- **Rust**: a panic that reaches the edge of an `extern "C"` function ends the program. Run what each function does
  inside `catch_unwind` and answer a refusal, as the kit's example does.
- **Zig**: a panic ends the program and cannot be caught. Answer errors as a status, and check what the caller hands in.

## Limits known

- **Rust on Linux and macOS** links through `cc` unless told otherwise. It compiles no C with it.
- **Go** builds a shared library only with a C compiler at hand, and brings a runtime of its own that cannot be unloaded.
