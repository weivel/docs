# Writing a library

A library that offers services to plugins may be written in any language that compiles to machine code and can export a
C function. No list says which: nothing in weivel asks what a library was written in, and none of it needs C or a C
compiler. This page takes an author from nothing to a tested library, with one whole example in Rust. A larger one that
uses every kind of argument stands complete in C, Rust and Zig in
[the conformance kit](https://github.com/weivel/conformance/tree/HEAD/docs/proof.md).

## What a library is

Three things, handed to a user as two files, the shared library and its `library.json`:

1. **A table for each service**: a struct that begins with its `size` and a context, then one function pointer for each
   operation. A caller calls through it directly.
2. **A text** that says what each table holds, carried inside the library and answered by one exported function,
   `const char *f(void)` in C's words. It names no offset and no size.
3. **A declaration**, `library.json`, which can be read without running the library: its name, its version, the function
   answering the text, and each contract with its revision
   ([all it may say](https://github.com/weivel/standard/tree/HEAD/docs/library.md)).

## The tools

Two programs of [weivel/standard](https://github.com/weivel/standard) serve every language: `weivel-library` checks,
lays out and calls a library, and `weivel-describe` writes a text from a C header, if you have one.

<!-- tools: the only paragraph that changes once there is a download -->
There is no download yet, so they are built once from source, which needs Git, CMake and a C compiler. Your library
needs none of the three. In a checkout of `weivel/standard`, with a checkout of `weivel/core` at `siblings/core` at the
commit `repo.json` names:

```
cmake -S . -B build
cmake --build build --config Release --target weivel-library weivel-describe
```

They land in `build/bin`, or `build/bin/Release` on Windows.

## The text

This is the whole text of the example below, a service with one operation that greets a name:

```
weivel-contracts 1
contract example.greeting 1
  answered-by greeting_table_of
definition greeting_table 3
operation greeting_table greet status
  parameter context context input none - - -
  parameter name text input none - - -
  parameter answer pointer answer struct greeting_answer - release_answer
  parameter refusal pointer refusal struct greeting_refusal - release_refusal
operation greeting_table release_answer nothing
  parameter context context input none - - -
  parameter answer pointer answer struct greeting_answer - -
operation greeting_table release_refusal nothing
  parameter context context input none - - -
  parameter refusal pointer refusal struct greeting_refusal - -
struct greeting_table greeting_answer sized 3
  member size u32 none - - -
  member text text none - - -
  member storage storage none - - -
struct greeting_table greeting_refusal sized 4
  member size u32 none - - -
  member detail text none - - -
  member fix text none - - -
  member storage storage none - - -
struct greeting_table greeting_table sized 2
  member size u32 none - - -
  member context context none - - -
end 27
```

One item a line, each level indented by two spaces, the parts of a line one space apart, `-` where there is nothing to
name. UTF-8, no empty line and no comment.

```
weivel-contracts 1
contract <id> <revision>
  answered-by <function> | provided-by-plugins | made-at-run-time
definition <table> <operations in its first shape>
  of <id> <revision>
operation <table> <name> status|nothing
  parameter <name> <kind> <role> <element> <type> <count> <release>
  borrows
  blocks
  cancels <operation>
    copy <to> <from>
struct <table> <name> sized|unsized <members in its first shape>
  member <name> <kind> <element> <type> <count> <release>
enum <table> <name>
  entry <name> <number>
end <number of lines before this one>
```

- **A contract** has an id of lowercase words joined by dots or hyphens, a revision from 1, the exported function that
  answers its table, and then its definition.
- **An operation** takes the context first and returns a `status`; a release returns `nothing`. Operations stand in the
  order of the table's functions, which come after its data members.
- **A role** is `input`, `answer` or `refusal`. An input is passed by value, a struct, a text or an array as its
  pointer. An answer is a pointer to an empty place of the caller's. A refusal comes last.
- **A struct** lists its members in order, the table's own struct its data members alone. `sized` begins with `size`, a
  `u32`, and may grow; its number counts the members it was first published with. Elements of an array and structs held
  by value are `unsized`, with 0.
- **`count`** names the `size` parameter or member beside a list that counts it. **`release`** names the operation that
  frees an answer. A handle names its release wherever it stands, as an input too, and in the release itself:
  `operation shop close nothing` takes `parameter order handle input none shop_order - close`.
- **`borrows`** says a table handed in is not kept after the call, **`blocks`** that the operation may wait, and
  **`cancels`** that it ends a running call of another ([more](https://github.com/weivel/standard/tree/HEAD/docs/descriptions.md)).
- **A nested table**, one that is handed in or answered, has its own `definition` after the contract's; `of` says which
  contract it was copied from.

| kind | in C | passed as an answer | further columns |
|---|---|---|---|
| `u32` | `uint32_t` | `uint32_t *` | type: the enum it is a value of |
| `u64` `i64` `f64` `size` | `uint64_t` `int64_t` `double` `size_t` | a pointer to it | |
| `text` | `const char *`, UTF-8 with a NUL, or NULL | `const char **` | |
| `texts` `bytes` | `const char *const *`, `const uint8_t *` | in a struct | count |
| `array` | `const T *` | in a struct | element: a number, `struct` or `value`; type; count |
| `pointer` | `const T *`, or NULL | `T *`, the caller's struct | element `struct` or `value`; type; release |
| `struct` | the struct held by value | in a struct | type |
| `value` | a value node, any data whose shape is not yours | the answer tree | release |
| `handle` | an opaque `T *` | `T **` | type: its name; release |
| `definition` | `const T *`, a table | `const T **` | type: its definition |
| `context` `storage` | `void *` | | |

The standard's own structs for `value`, with their offsets, are
[a table](https://github.com/weivel/standard/tree/HEAD/docs/structs.md), and `weivel-library layout` prints them.
Whatever the text gets wrong, `weivel-library` names by its line, with what to do.

The text has no place for what an operation means, what a number stands for, or on which thread a table is called back.
Write that for people, in the library's own documentation, one entry for each operation.

Two more files stand beside it. `library.json`, whose `importName` is lowercase words joined by single hyphens or dots,
as an id is, whatever the library's file is called:

```
{
  "importName": "greeting",
  "version": "1.0.0",
  "describedBy": "greeting_contracts",
  "services": [{ "id": "example.greeting", "revision": 1, "kind": "definition" }]
}
```

and, in Rust, `Cargo.toml`:

```
[package]
name = "greeting"
version = "1.0.0"
edition = "2024"

[lib]
crate-type = ["cdylib"]
```

## Rules at the border

The text says what is passed; these say how, and no tool finds every breach of them:

- **Status.** A `u32`: 0 ok, 1 none (there is no such thing), 2 malformed (the caller broke the call: a NULL that must
  not be, a struct too small, an answer still full), 3 refused (understood and declined), 4 out of memory. A library
  fills an answer on 0 alone and a refusal on 3 alone, and a refusal may be NULL.
- **`size`.** A struct that begins with its `size` belongs to the caller, who may have been built before your last
  member was added, or after the next one will be. Read and write only the bytes its `size` covers. Answer malformed
  only when it ends before the first shape; never compare it with your own struct's size. A member the caller does not
  have reads as empty, and a function past a table's `size` is not called. Writing your whole struct into a smaller one
  overwrites the caller's memory. Never change `size`.
- **Growing.** New members and operations are added at the end, the numbers for the first shape stay, and the revision
  rises by one, in the text and in `library.json`.
- **Whoever answers, frees.** What an answer points at is yours until the caller hands it to the release the text names.
  The release of a struct frees it, empties it, keeps its `size`, and does nothing for an empty one and for NULL.
- **What is handed in** is borrowed for the call: copy what you keep.
- **Threads.** One table serves every caller, so every operation may be called from any thread at any time. Hold no lock
  while calling a table that was handed in.
- **Nothing unwinds out.** A crash must not travel from the library into its caller.
- **Unloading.** A program may unload a library it no longer uses, and code that then still runs, a thread or a signal
  handler of yours or of something you depend on, ends the program. End your threads in the last release, and keep the
  library loaded when you cannot: `GetModuleHandleExW` with `GET_MODULE_HANDLE_EX_FLAG_PIN` on Windows, a second `dlopen`
  of itself with `RTLD_NODELETE` elsewhere.

## The example, in Rust

`src/lib.rs`, beside the three files above:

```rust
use std::ffi::{CStr, CString, c_char, c_void};
use std::mem::{MaybeUninit, offset_of, size_of};
use std::panic::{AssertUnwindSafe, catch_unwind};
use std::ptr::{copy_nonoverlapping, null, null_mut, write_bytes};

type Status = u32;
const OK: Status = 0;
const MALFORMED: Status = 2;
const REFUSED: Status = 3;

const CONTRACTS: &str = concat!(include_str!("../greeting.contracts"), "\0");

#[repr(C)]
struct Answer {
    size: u32,
    text: *const c_char,
    storage: *mut c_void,
}

#[repr(C)]
struct Refusal {
    size: u32,
    detail: *const c_char,
    fix: *const c_char,
    storage: *mut c_void,
}

#[repr(C)]
struct Table {
    size: u32,
    context: *mut c_void,
    greet: unsafe extern "C" fn(*mut c_void, *const c_char, *mut Answer, *mut Refusal) -> Status,
    release_answer: unsafe extern "C" fn(*mut c_void, *mut Answer),
    release_refusal: unsafe extern "C" fn(*mut c_void, *mut Refusal),
}

// The table holds a null context and functions, all of which any thread may call.
unsafe impl Sync for Table {}

/// The bytes of a struct's first shape, up to the end of the last member the text counts in it.
const ANSWER_FIRST: usize = offset_of!(Answer, storage) + size_of::<*mut c_void>();
const REFUSAL_FIRST: usize = offset_of!(Refusal, storage) + size_of::<*mut c_void>();

/// The caller's struct as ours, zero where the caller has nothing; None for NULL or one below its first shape.
/// Every T here is valid when it is all zero.
unsafe fn read_sized<T>(callers: *const T, first_shape: usize) -> Option<T> {
    if callers.is_null() {
        return None;
    }
    unsafe {
        let held = callers.cast::<u32>().read() as usize;
        if held < first_shape {
            return None;
        }
        let mut own = MaybeUninit::<T>::zeroed();
        copy_nonoverlapping(callers.cast::<u8>(), own.as_mut_ptr().cast::<u8>(), held.min(size_of::<T>()));
        Some(own.assume_init())
    }
}

/// Fills what the caller has of a struct read_sized has read. The caller's `size` stays as it is.
unsafe fn write_sized<T>(callers: *mut T, own: &T) {
    unsafe {
        let held = callers.cast::<u32>().read() as usize;
        let shared = held.min(size_of::<T>());
        let own = (own as *const T).cast::<u8>();
        copy_nonoverlapping(own.add(4), callers.cast::<u8>().add(4), shared - 4);
        write_bytes(callers.cast::<u8>().add(shared), 0, held - shared);
    }
}

unsafe fn refuse(refusal: *mut Refusal, detail: &'static CStr, fix: &'static CStr) -> Status {
    if refusal.is_null() {
        return REFUSED;
    }
    match unsafe { read_sized(refusal, REFUSAL_FIRST) } {
        Some(own) if own.detail.is_null() => {
            unsafe { write_sized(refusal, &Refusal { detail: detail.as_ptr(), fix: fix.as_ptr(), ..own }) };
            REFUSED
        }
        _ => MALFORMED,
    }
}

unsafe fn greet_or_panic(name: *const c_char, answer: *mut Answer, refusal: *mut Refusal) -> Status {
    let own = match unsafe { read_sized(answer, ANSWER_FIRST) } {
        Some(own) if own.storage.is_null() && !name.is_null() => own,
        _ => return MALFORMED,
    };
    let name = unsafe { CStr::from_ptr(name) }.to_string_lossy();
    if name.is_empty() {
        return unsafe { refuse(refusal, c"the name is empty", c"hand in a name") };
    }
    let text = CString::new(format!("Hello, {name}!")).expect("a C text holds no NUL").into_raw();
    unsafe { write_sized(answer, &Answer { text, storage: text.cast(), ..own }) };
    OK
}

unsafe extern "C" fn greet(_: *mut c_void, name: *const c_char, answer: *mut Answer, refusal: *mut Refusal) -> Status {
    catch_unwind(|| unsafe { greet_or_panic(name, answer, refusal) })
        .unwrap_or_else(|_| unsafe { refuse(refusal, c"the library met a fault of its own", c"report it") })
}

unsafe extern "C" fn release_answer(_: *mut c_void, answer: *mut Answer) {
    let _ = catch_unwind(AssertUnwindSafe(|| unsafe {
        let Some(own) = read_sized(answer, ANSWER_FIRST) else { return };
        if !own.storage.is_null() {
            drop(CString::from_raw(own.storage.cast()));
        }
        write_sized(answer, &Answer { size: 0, text: null(), storage: null_mut() });
    }));
}

unsafe extern "C" fn release_refusal(_: *mut c_void, refusal: *mut Refusal) {
    let _ = catch_unwind(AssertUnwindSafe(|| unsafe {
        if read_sized(refusal, REFUSAL_FIRST).is_some() {
            write_sized(refusal, &Refusal { size: 0, detail: null(), fix: null(), storage: null_mut() });
        }
    }));
}

static TABLE: Table =
    Table { size: size_of::<Table>() as u32, context: null_mut(), greet, release_answer, release_refusal };

#[unsafe(no_mangle)]
extern "C" fn greeting_contracts() -> *const c_char {
    CONTRACTS.as_ptr().cast()
}

#[unsafe(no_mangle)]
extern "C" fn greeting_table_of() -> *const c_void {
    (&raw const TABLE).cast()
}
```

The text becomes part of the library through `include_str!`, with a NUL after it, and the layout is C's through
`#[repr(C)]`. `cargo build --release` makes the shared library. What Rust asks for:

- **Never make a reference to a caller's struct.** `&mut *answer` is undefined behaviour when the caller's is smaller
  than yours, even before it is used. Go through raw pointers, as `read_sized` and `write_sized` do.
- **Run every exported function inside `catch_unwind`** and answer a refusal. A panic that reaches the edge of an
  `extern "C"` function ends the program.
- **Never set `panic = "abort"`** in a profile: it switches `catch_unwind` off, and any panic ends the caller's program.
  `#[cfg(panic = "abort")] compile_error!("a panic must be caught");` holds that when it is built.
- Cargo tells a test nothing of where the shared library lies, so build it first, with a `cargo build` of its own, and
  hand its path to the tests below.
- A panic still prints a line to the program's error stream, and running out of memory still ends the program.
- `rustc` links through `cc` on Linux and macOS, and on Windows through Visual Studio's linker, unless told otherwise. It
  compiles no C with them.

## In another language

| | embed the text | lay a struct out as C does | export |
|---|---|---|---|
| Zig | `const contracts: [:0]const u8 = @embedFile("greeting.contracts");` | `extern struct` | `export fn` |
| C | the bytes of the file, written into a source by the build | any struct | `__declspec(dllexport)` on Windows |

- **Zig**: a panic ends the program and cannot be caught, so build with safety on, answer every error as a status, and
  take every pointer as `?*`. A status is `enum(u32) { ok, none, malformed, refused, out_of_memory, _ }`, open for
  numbers to come.
- **C**: adding to the largest signed number is undefined, and so is reading a struct past the caller's `size`.
- **Go** builds a shared library only with a C compiler at hand, and brings a runtime of its own that cannot be unloaded.

## The three tests

A machine cannot see from a finished library what its functions take, so an author needs all three:

| test | what it finds |
|---|---|
| `weivel-library check library.json <library>` | the declaration and the text disagree, a function is not exported, a table has another size, a contract copied from the standard is not the standard's |
| your compiler's layout against `weivel-library layout` | a member forgotten, added, of another width, or in another's place |
| `weivel-library call library.json <library> <file of calls>` | a function in another's place, arguments in another order than the text says, a wrong answer, and a breach of the rules for `size` and releases |

A host does the first at every load. The other two are the author's alone, and only the third finds two functions of one
shape that were swapped.

**The layout.** `weivel-library layout greeting.contracts` prints a line for each struct, member and function:

```
struct <name> <size> <first shape>
member <struct> <name> <kind> <offset> <size>
operation <table> <name> <offset>
```

Print the same from your own structs and compare. At the end of `src/lib.rs`, run by
`weivel-library layout greeting.contracts > layout.txt` and then `cargo test` with `LAYOUT=layout.txt` in the
environment:

```rust
#[cfg(test)]
mod layout {
    use super::*;

    macro_rules! places {
        ($lines:ident, $type:ty, $name:literal, $($word:literal $member:ident)*) => {
            $lines.push(format!("struct {} {}", $name, size_of::<$type>()));
            $($lines.push(format!("{} {} {} {}", $word, $name, stringify!($member), offset_of!($type, $member)));)*
        };
    }

    /// LAYOUT names a file `weivel-library layout greeting.contracts` wrote.
    #[test]
    fn is_what_the_text_says() {
        let mut ours: Vec<String> = Vec::new();
        places!(ours, Answer, "greeting_answer", "member" size "member" text "member" storage);
        places!(ours, Refusal, "greeting_refusal", "member" size "member" detail "member" fix "member" storage);
        places!(ours, Table, "greeting_table", "member" size "member" context
            "operation" greet "operation" release_answer "operation" release_refusal);
        let written = std::fs::read_to_string(std::env::var("LAYOUT").expect("LAYOUT names a file")).unwrap();
        let mut texts: Vec<String> = written
            .lines()
            .filter_map(|line| {
                let words: Vec<&str> = line.split(' ').collect();
                match words[..] {
                    ["struct", name, size, ..] => Some(format!("struct {name} {size}")),
                    ["member", of, name, _, offset, _] => Some(format!("member {of} {name} {offset}")),
                    ["operation", of, name, offset, ..] => Some(format!("operation {of} {name} {offset}")),
                    _ => None,
                }
            })
            .collect();
        ours.sort();
        texts.sort();
        assert_eq!(ours, texts);
    }
}
```

**The calls.** `greeting.calls`, one call a line: the contract, the operation, its inputs, the status, and what to
compare ([every form](https://github.com/weivel/standard/tree/HEAD/docs/calls.md)):

```
weivel-calls 1
example.greeting greet {"name": "Ada"} ok {"answer": {"text": "Hello, Ada!"}}
example.greeting greet {"name": ""} refused {"refusal": {"detail": "the name is empty", "fix": "hand in a name"}}
example.greeting greet {"name": null} malformed
```

Inputs and answers are JSON by the names in the text: every input is given, `null` for NULL, and a count is filled by
itself. Answers stand after `ok` and a refusal after `refused`, and only what is named is compared. A line that begins
with `#` is a comment. The other status words are `none` and `out-of-memory`, and `nothing` for a release.

| to write | write |
|---|---|
| a number past 2^53 | a decimal text, `"18446744073709551615"`; for an `f64` also `"nan"`, `"inf"`, `"-inf"` |
| an enum's value | the entry's name |
| a struct | `{"member": value}`, without `size`; a member not named is empty |
| `texts`, an `array`, `bytes` | `[...]`, bytes as numbers |
| a `value` | plain JSON, and `{"$none": true}` for none at all |
| a `handle` or an answered table | `"$name"` as an answer keeps it and as an input hands it in; `$name <operation> ...` calls the table |
| a table handed in | the calls it must hear, in order: `[{"operation": {arguments}, "answers": "status"}]`, `ok` when left out |

The program releases every answer itself; a line releases a kept handle only to test what comes after.

Run it three times, so callers older and newer than your library are tested too:

```
weivel-library call library.json <library> greeting.calls
weivel-library call --caller older library.json <library> greeting.calls
weivel-library call --caller newer library.json <library> greeting.calls
```

Until something in your text has grown past its first shape, the older run proves nothing, and says so. The mistake it
finds, a whole struct written into a smaller one, is invisible until then, so look at each place that writes an answer.

An operation no line calls is a fault, or a line `uncalled <contract> <operation> "<why>"` says why. A run leaves with
0 when all agrees. None of the three finds memory that is never freed.
