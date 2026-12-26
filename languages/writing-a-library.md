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

Both are ready to use for Windows, Linux and macOS on [the releases page](https://github.com/weivel/standard/releases):
one file for each system, with both programs in it. They are a preview: the form of the text may still change.

**Look at the hash before you start them.** `SHA256SUMS` stands beside the files and shows that yours arrived whole. It
does not show who made it, since the programs are not signed yet. This prints the hash of a file:

```
sha256sum weivel-tools-linux-x64.tar.gz
shasum -a 256 weivel-tools-macos-arm64.tar.gz
Get-FileHash weivel-tools-windows-x64.zip
```

**If your system refuses to start them**, that is because a browser marks what it downloads and nobody has signed it. Once
the hash is right, take the mark off these two files alone, in the folder you unpacked. On Windows, in PowerShell:

```
Unblock-File weivel-library.exe, weivel-describe.exe
```

On macOS, in a terminal:

```
xattr -d com.apple.quarantine weivel-library weivel-describe
```

For another system they are built once from source, which needs Git, CMake and a C compiler; your library needs none of
the three. In a checkout of `weivel/standard`, with checkouts of what its `repo.json` names under `siblings`, at the
commits it names:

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
  by value are `unsized`, with 0. Structs may stand in any order, and enums come after all of them.
- **`count`** names the `size` parameter or member beside a list that counts it. **`release`** names the operation that
  frees an answer. A handle names its release wherever it stands, as an input too, and in the release itself:
  `operation shopping_table close nothing` takes `parameter list handle input none shopping_list - close`.
- **`borrows`** says a table handed in is not kept after the call, **`blocks`** that the operation may wait, and
  **`cancels`** that it ends a running call of another ([more](https://github.com/weivel/standard/tree/HEAD/docs/descriptions.md)).
- **Yes or no** has no kind of its own: take a `u32` with an enum of two entries.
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

Four lines the examples do not show: a struct handed in, an enum's value as an answer, a list of texts, and an enum:

```
  parameter entry pointer input struct shopping_item - -
  parameter unit u32 answer none shopping_unit - -
  member done texts none - done_count -
enum shopping_table shopping_unit
```

The standard's own structs for `value`, with their offsets, are
[a table](https://github.com/weivel/standard/tree/HEAD/docs/structs.md), and `weivel-library layout` prints them.
`weivel-library` names the line of every fault by its number in the file. For a fault in what the lines say together it
also names the place, counted from 0: `operations[1].parameters[1].release` is the release of the second parameter of the
second operation. Its advice there still speaks of a C struct: where it says NULL or NONE, write `-` or `none`.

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
  not be, a struct too small, an answer whose `storage` is not NULL), 3 refused (understood and declined),
  4 out of memory, 5 outcome unknown (whoever answers handed the work on and cannot say whether it was done). A library
  fills an answer on 0 alone and a refusal on 3 alone, and a refusal may be NULL. After 3 a
  caller may try again, since nothing was done; after 5 it first asks what became of it. A library that does its own
  work answers 5 only when that failed half way; one whose work is a call to somebody else answers what that call was
  told, 5 included, answers 5 when it cannot read what came back, and never turns a 5 into a 3. In C you return that
  status yourself. A Rust plugin's method passes it on with `?`, and one that panics is told as 5, as is a closure
  you hand in that panics. A TypeScript one passes it on by letting the error through, and throws an error of its own
  only when nothing was done, since that is told as 3.
- **`size`.** A struct that begins with its `size` belongs to the caller, who may have been built before your last
  member was added, or after the next one will be. Read and write only the bytes its `size` covers. Answer malformed
  only when it ends before the first shape; never compare it with your own struct's size. A member the caller does not
  have reads as empty, and a function past a table's `size` is not called. Writing your whole struct into a smaller one
  overwrites the caller's memory. Never change `size`. What a longer struct holds past yours you never filled, so it asks
  nothing of you.
- **Growing.** New members and operations are added at the end, the numbers for the first shape stay, and the revision
  rises by one, in the text and in `library.json`.
- **Whoever answers, frees.** What an answer points at is yours until the caller hands it to the release the text names.
  The release of a struct frees it, empties it, keeps its `size`, and does nothing for an empty one and for NULL.
- **What is handed in** is borrowed for the call: copy what you keep.
- **Threads.** One table serves every caller, so every operation may be called from any thread at any time. Hold no lock
  while calling a table that was handed in.
- **Nothing unwinds out.** A crash must not travel from the library into its caller.
- **Descriptions.** The contracts of a library are valid until its host closes the library, and nothing hands them out
  beyond that.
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

## A second text: a handle, a list and numbers

The greeting has no handle and no array. This service keeps a shopping list behind a handle, answers its items, and
counts a list that is handed in:

```
weivel-contracts 1
contract example.shopping 1
  answered-by shopping_table_of
definition shopping_table 6
operation shopping_table open status
  parameter context context input none - - -
  parameter list handle answer none shopping_list - close
operation shopping_table add status
  parameter context context input none - - -
  parameter list handle input none shopping_list - close
  parameter text text input none - - -
  parameter amount u32 input none - - -
operation shopping_table read status
  parameter context context input none - - -
  parameter list handle input none shopping_list - close
  parameter answer pointer answer struct shopping_items - release_items
operation shopping_table count status
  parameter context context input none - - -
  parameter items array input struct shopping_item item_count -
  parameter item_count size input none - - -
  parameter total u64 answer none - - -
operation shopping_table close nothing
  parameter context context input none - - -
  parameter list handle input none shopping_list - close
operation shopping_table release_items nothing
  parameter context context input none - - -
  parameter answer pointer answer struct shopping_items - -
struct shopping_table shopping_items sized 5
  member size u32 none - - -
  member total u64 none - - -
  member items array struct shopping_item item_count -
  member item_count size none - - -
  member storage storage none - - -
struct shopping_table shopping_item unsized 0
  member text text none - - -
  member amount u32 none - - -
struct shopping_table shopping_table sized 2
  member size u32 none - - -
  member context context none - - -
end 39
```

- **The handle** `list` names its type, which is a name of yours and described nowhere, and its release `close`, in every
  parameter it stands in, those of `close` included.
- **An array** says `struct` and the struct's name, and then the member or parameter that counts it. That one is a `size`
  and stands beside it, in the same struct or the same operation. The struct is `unsized`, since its size may never
  change.
- **An enum's value** would be `member unit u32 none shopping_unit - -`, with `enum shopping_table shopping_unit` and its
  entries after the structs.

In Rust these are the structs and the table. A handle goes in as `*mut List` and comes out through `*mut *mut List`; an
array goes in as a pointer and its count:

```rust
#[repr(C)]
struct Item {
    text: *const c_char,
    amount: u32,
}

#[repr(C)]
struct Items {
    size: u32,
    total: u64,
    items: *const Item,
    item_count: usize,
    storage: *mut c_void,
}

/// The handle. Only this library looks inside, so it needs no `#[repr(C)]` and no lines in the text.
struct List {
    entries: Mutex<Vec<(CString, u32)>>,
}

#[repr(C)]
struct Table {
    size: u32,
    context: *mut c_void,
    open: unsafe extern "C" fn(*mut c_void, *mut *mut List) -> Status,
    add: unsafe extern "C" fn(*mut c_void, *mut List, *const c_char, u32) -> Status,
    read: unsafe extern "C" fn(*mut c_void, *mut List, *mut Items) -> Status,
    count: unsafe extern "C" fn(*mut c_void, *const Item, usize, *mut u64) -> Status,
    close: unsafe extern "C" fn(*mut c_void, *mut List),
    release_items: unsafe extern "C" fn(*mut c_void, *mut Items),
}
```

`guarded` runs its work inside `catch_unwind`. The handle is one box, made by the operation that answers it and freed by
its release. It may be used from two threads at once, so what changes in it stands behind a lock:

```rust
unsafe extern "C" fn open(_: *mut c_void, list: *mut *mut List) -> Status {
    guarded(|| {
        if list.is_null() {
            return MALFORMED;
        }
        let made = Box::new(List { entries: Mutex::new(Vec::new()) });
        unsafe { list.write(Box::into_raw(made)) };
        OK
    })
}

unsafe extern "C" fn close(_: *mut c_void, list: *mut List) {
    let _ = catch_unwind(AssertUnwindSafe(|| {
        if !list.is_null() {
            drop(unsafe { Box::from_raw(list) });
        }
    }));
}
```

## In another language

| | embed the text | lay a struct out as C does | export |
|---|---|---|---|
| Zig | `const contracts: [:0]const u8 = @embedFile("greeting.contracts");` | `extern struct` | `export fn` |
| C | the bytes of the file, written into a source by the build | any struct | `__declspec(dllexport)` on Windows |

- **Zig**: a panic ends the program and cannot be caught, so build with safety on, answer every error as a status, and
  take every pointer as `?*`. `zig build-lib -dynamic -O ReleaseSafe --name greeting greeting.zig` makes the shared
  library. For the layout test, `std.meta.fieldNames`, `@offsetOf`, `@FieldType` and `@sizeOf` print the lines of a struct
  by themselves, and `zig test greeting.zig` compares them. A status is
  `enum(u32) { ok, none, malformed, refused, out_of_memory, outcome_unknown, _ }`, open for numbers to come.
- **C**: adding to the largest signed number is undefined, and so is reading a struct past the caller's `size`.
- **Go** builds a shared library only with a C compiler at hand, and brings a runtime of its own that cannot be unloaded.

## The three tests

**In Rust and Zig nothing checks your library until your tests do.** A misspelt function name builds without a word, and
only a host, or the first test below, finds it. So put the three into the tests your build runs. Only the CMake function
the standard gives to C, `weivel_test_contracts`, runs the first one in the build itself.

**`check` alone proves little**: it cannot see two members or two operations in each other's place, since a machine
cannot see from a finished library what its functions take. An author needs all three:

| test | what it finds |
|---|---|
| `weivel-library check library.json <library>` | the declaration and the text disagree, a function is not exported, a table has another size, a contract copied from the standard is not the standard's |
| your compiler's layout against `weivel-library layout` | a member forgotten, added, of another width, or in another's place |
| `weivel-library call library.json <library> <file of calls>` | a function in another's place, arguments in another order than the text says, a wrong answer, and a breach of the rules for `size` and releases |

A host does the first at every load. The other two are the author's alone, and only the third finds two functions of one
shape that were swapped.

**The layout.** `weivel-library layout greeting.contracts` prints a line for each contract, definition, struct, member,
entry of an enum and function:

```
contract <id>
definition <table>
struct <name> <size> <first shape>
member <struct> <name> <kind> <offset> <size>
entry <enum> <name> <number>
operation <table> <name> <offset>
```

Print the lines from `struct` on from your own structs, every struct of the text and the table, and compare both ways, so
one that is missing on either side is found. Compare the size of each member and the first shape too: a member made
smaller can leave every offset as it was, and no other test finds that or a wrong number after `sized`. At the end of `src/lib.rs`, run by
`weivel-library layout greeting.contracts > layout.txt` and then `cargo test` with `LAYOUT=layout.txt` in the
environment:

```rust
#[cfg(test)]
mod layout {
    use super::*;

    fn width<T, M>(_: fn(&T) -> &M) -> usize {
        size_of::<M>()
    }

    macro_rules! places {
        ($lines:ident, $type:ty, $name:literal, $first:expr, $($member:ident)* $(; $($operation:ident)*)?) => {
            $lines.push(format!("struct {} {} {}", $name, size_of::<$type>(), $first));
            $($lines.push(format!("member {} {} {} {}", $name, stringify!($member), offset_of!($type, $member),
                width(|whole: &$type| &whole.$member)));)*
            $($($lines.push(format!("operation {} {} {}", $name, stringify!($operation),
                offset_of!($type, $operation)));)*)?
        };
    }

    /// LAYOUT names a file `weivel-library layout greeting.contracts` wrote. A struct missing in the list below is found
    /// too, since the text has it.
    #[test]
    fn is_what_the_text_says() {
        let mut ours: Vec<String> = Vec::new();
        places!(ours, Answer, "greeting_answer", ANSWER_FIRST, size text storage);
        places!(ours, Refusal, "greeting_refusal", REFUSAL_FIRST, size detail fix storage);
        places!(ours, Table, "greeting_table", size_of::<Table>(), size context; greet release_answer release_refusal);
        let written = std::fs::read_to_string(std::env::var("LAYOUT").expect("LAYOUT names a file")).unwrap();
        let texts: Vec<String> = written
            .lines()
            .filter_map(|line| {
                let words: Vec<&str> = line.split(' ').collect();
                match words[..] {
                    ["contract", ..] | ["definition", ..] => None,
                    ["member", of, name, _, offset, size] => Some(format!("member {of} {name} {offset} {size}")),
                    _ => Some(line.to_owned()),
                }
            })
            .collect();
        let forgotten: Vec<&String> = texts.iter().filter(|line| !ours.contains(line)).collect();
        let otherwise: Vec<&String> = ours.iter().filter(|line| !texts.contains(line)).collect();
        let is_same = forgotten.is_empty() && otherwise.is_empty();
        assert!(is_same, "the text alone says {forgotten:#?}, this list alone {otherwise:#?}");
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
with `#` is a comment. The other status words are `none`, `out-of-memory` and `outcome-unknown`, and
`nothing` for a release. A file that says `outcome-unknown` begins with `weivel-calls 2`.

| to write | write |
|---|---|
| a number past 2^53 | a decimal text, `"18446744073709551615"`; for an `f64` also `"nan"`, `"inf"`, `"-inf"` |
| an enum's value | the entry's name, or a number for a value the enum does not have |
| a struct | `{"member": value}`, without `size`; a member not named is empty |
| `texts`, an `array`, `bytes` | `[...]`, bytes as numbers |
| a `value` | plain JSON, and `{"$none": true}` for none at all |
| a `handle` | `"$name"` as an answer keeps it, and as an input hands it in; a handle is never called |
| an answered table | `"$name"` as an answer keeps it, and `$name <operation> ...` calls it |
| a table handed in | the calls it must hear, in order: `[{"operation": {arguments}, "answers": "status"}]`, `ok` when left out |

The second text's calls show a handle and lists:

```
weivel-calls 1
example.shopping open {} ok {"list": "$list"}
example.shopping add {"list": "$list", "text": "milk", "amount": 2} ok
example.shopping add {"list": "$list", "text": "bread", "amount": 1} ok
example.shopping add {"list": null, "text": "milk", "amount": 2} malformed
example.shopping read {"list": "$list"} ok {"answer": {"total": 3, "items": [{"text": "milk", "amount": 2}, {"text": "bread", "amount": 1}]}}
example.shopping count {"items": [{"text": "milk", "amount": 2}, {"text": "tea", "amount": 5}]} ok {"total": 7}
```

The program releases every answer itself; a line releases a kept handle only to test what comes after. It runs the
library in a process of its own, and says which call ended the program or kept silent for ten seconds (`--wait` changes
that). The usual cause is a struct laid out otherwise than its text says, so run the layout test before this one.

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
