---
title: "Inside JavaScriptCore: a JIT's-eye view"
date: 2026-11-20 22:13:00
categories: [WebKit]
tags: [webkit, safari, ios, macos, javascriptcore, jit, webassembly,
      garbage-collection, browser-security]
description: >-
    WebKit, Inside Out: how JavaScriptCore turns JavaScript and
    WebAssembly into machine code, how it lays out objects and manages
    memory and how to watch it happen with the jsc shell.
series: "WebKit, Inside Out"
part: F6
---

JavaScriptCore (JSC) is WebKit's JavaScript and WebAssembly engine and home
to many of WebKit's renderer bugs. Everything here runs inside the
WebContent process, the renderer that a web page attacks first. In this
post we tour how JSC turns source code into machine code, then watch it
happen with the `jsc` shell.

Everything in this post comes from the macOS Safari 18.5 WebKit release tag
[`WebKit-7621.2.5.11.8`](https://github.com/WebKit/WebKit/tree/WebKit-7621.2.5.11.8),
and every WebKit file named here can be read at that tag. Paths are
relative to `Source/JavaScriptCore/` unless they start with `Source/`.

## From source to machine code

JSC doesn't compile JavaScript once. The parser (`parser/`) and the
bytecode compiler (`bytecompiler/`) first turn the source into bytecode.
From there JSC starts cheap and spends more effort only on code that runs a
lot, a process called "tiering up" [1][2]:

| Tier | Directory | What it does |
|---|---|---|
| **LLInt** (Low Level Interpreter) | `llint/` | Interprets bytecode and profiles the types it sees |
| **Baseline JIT** | `jit/` | One machine-code snippet per bytecode, still profiling |
| **DFG** (Data Flow Graph) | `dfg/` | **Speculates** from the profiles, with **OSR exits** for when it's wrong |
| **FTL** (Faster Than Light) | `ftl/`, `b3/` | Lowers to **B3** and **Air** for heavy optimization [3][4] |

While the LLInt and the Baseline JIT run a function, they also record the
kinds of values that reach each instruction, such as the arguments of a
call or the operands of a `+`. These records are called the function's
"profiles" (`bytecode/ValueProfile.h`, `bytecode/ArithProfile.h`). The DFG
and the FTL read them to decide what to speculate [1].

The bytecode lives in `UnlinkedCodeBlock`s and per-function `CodeBlock`s
(`bytecode/`). The LLInt is written in a portable assembly dialect
(`LowLevelInterpreter*.asm`) that `offlineasm/` translates for each CPU.

The DFG's analysis can often show that a check will always pass, for
example because the same value was already checked earlier and then it
leaves that check out.

The FTL translates the program two more times before it writes machine
code. First into B3, an intermediate form that doesn't depend on the CPU
and where most optimizations happen. Then into Air (`b3/air/`), a form
close to the CPU's own instructions, where the compiler decides which
values to keep in which registers.

JSC decides when a function deserves a faster tier based on an *execution
counter* that goes up every time the function is called and every time one
of its loops goes round. When the counter passes a threshold, JSC compiles
the function again with the next tier and later calls use the faster code.

Sometimes waiting for the next call isn't good enough. A function might be
called only once but spend seconds inside one long loop. For that case, JSC
can switch to the optimized code while the function is still running, in
the middle of the loop. That switch is called "OSR entry", where OSR stands
for "on-stack replacement". The function's running state on the stack is
moved over to the new code.

The same concept also works the other way around. Optimized code relies on
guesses, such as "this value is always an integer". If a guess turns out
wrong while the code runs, JSC moves the running function back to a slower,
safer tier on the spot and continues from there. That's called an OSR exit.

Compiling takes time, so JSC doesn't make the page wait for it. The DFG and
FTL compile in the background, on separate threads, while the page keeps
running in the slower tier. When the optimized code is ready, JSC switches
to it. This behaviour is an engine option, `useConcurrentJIT`, defined with
all the other options in `runtime/OptionsList.h` and on by default.

## WebAssembly pipeline

WebAssembly (Wasm) is the second language that browsers run, next to
JavaScript. It is a low-level binary format, designed as a compilation
target, so programs written in languages such as C, C++ or Rust can be
compiled to it and run on the web [5]. It became a W3C standard in December
2019, as "a safe, portable, low-level format designed for efficient
execution" [6] and WebKit has had a full implementation since 2017 [7].

A page uses it through JavaScript. It fetches a `.wasm` module and the
browser compiles and instantiates it. JavaScript then calls the functions
the module exports and the module can call JavaScript functions it imports.
Its data lives in a linear memory, a plain array of bytes that both sides
can read and write [5]. Wasm suits code that has to be fast and already
exists as native code, such as audio/video codecs, graphics and games [6].
Figma's design editor, for example, is compiled to WebAssembly and
switching to it cut the editor's load time by more than three times [8].
Adobe also brought Photoshop to the web by compiling its C++ code to
WebAssembly [9].

For JSC, a Wasm module is one more input that a page fully controls. Its
bytes go through their own parser and tiers, in `wasm/` [7], which reuse
parts of the JavaScript machinery such as the B3 back end and come out as
machine code in the WebContent process. The tiers are:

- a **Wasm interpreter**, which at the 18.5 tag is the Wasm LLInt
  (`useWasmLLInt=true`). **IPInt**, an in-place interpreter, also exists
  but is off by default (`useWasmIPInt=false`);
- **BBQ** ("Build Bytecode Quickly"), a fast single-pass baseline JIT with
  its own simple register allocator;
- **OMG** ("Optimized Machine-code Generator"), the optimizing tier, which
  reuses B3.

## Objects, structures and inline caches

A JavaScript object can gain and lose properties at any time, so a naive
engine would have to look up every property by name, as in a dictionary.
JSC avoids that with "Structures" (`runtime/Structure.h`). A "Structure"
describes an object's layout, which properties it has and at which offset
each one is stored. Objects built the same way, for example every `{x, y}`
that the same code creates, share one Structure and every object points to
its own through a structure ID in its header (`runtime/JSCell.h`). Adding a
property moves the object to another Structure, which JSC calls a
"transition".

An object stores its first few properties inside itself. The rest and the
elements of an array, live in a separate allocation that JSC calls the
"butterfly" (`runtime/Butterfly.h`). The object points into the middle of
it. Named properties lie to the left of that pointer, behind a small header
with the array's length and the indexed elements lie to the right, so the
two halves spread out like a butterfly's wings.

Structures make property access fast through inline caches. The first time
an access like `point.x` runs, JSC looks `x` up the slow way and remembers
the Structure of the object and the offset where `x` was. It then generates
a fast path for that access. If the next object has the same Structure, it
loads the value at that offset directly, so a comparison of structure IDs
replaces the whole lookup. When other Structures show up, the cache grows a
case for each one and with too many JSC falls back to a generic path. Every
property access in the code, such as the `point.x` above, has its own
inline cache. JSC keeps the cache's state in a small record of type
`StructureStubInfo` (`bytecode/StructureStubInfo.h` or as renamed in newer
WebKit, `PropertyInlineCache`). It holds what kind of access it is, the
Structures the cache has seen there and the fast-path code JSC generated
for each of them [1].

The JITs build on these caches and trust what they remember. If a cache or
the code generated from it outlives the Structure it relies on or isn't
thrown away when that Structure changes, the code reads the wrong data or
freed memory. That makes the lifetime and invalidation of caches a
potential source of bugs.

## The garbage collector and the allocator

JavaScript programs never free memory themselves. They create objects and
when nothing refers to an object any more, the **garbage collector** (GC)
finds it and takes its memory back. JSC's GC lives in `heap/` and is called
`Riptide` [10]. It works in two steps. First it marks. Starting from the
roots, like the variables of the running functions and the global objects,
it follows every pointer and marks each reachable object as alive. Then it
reclaims the memory of every object it didn't mark. Anything that looks
like a pointer on the stack or in a register is treated as a root and the
GC never moves objects around in memory [11].

`Riptide` is built in such a way that the page doesn't freeze while it
runs. It is concurrent, so most of the marking happens in the background,
while JavaScript keeps running (`useConcurrentGC`) [10]. It is also
generational. Most objects die young, so the GC often scans only the
recently created ones, in what it calls an `eden` collection [11].

Both ideas need help from the code that runs. While the GC marks in the
background, JavaScript keeps changing which object points to which. If it
stores a pointer into an object that the GC has already scanned, the GC
could miss the object that the pointer leads to and free it while it is
still in use. Eden collections have the same problem when an old object
starts pointing to a young one. So when a pointer is stored into an object,
a short piece of "write barrier" code runs and tells the GC to look at
that object again [11]. Barriers cost time, so the DFG and FTL try to prove
which ones are unnecessary and leave those out.

The GC's memory is split into "subspaces" (`heap/Subspace.h`). Most objects
come from a `CompleteSubspace`, which handles small objects of up to about
8 KB and larger ones get an allocation of their own [11]. Some types of
objects get an `IsoSubspace` instead, whose memory is reserved for that one
type. When such an object is freed, its memory can only be reused for an
object of the same type, so an attacker can't put an object of a different
type in its place. WebKit calls this "a security hardening feature that
makes use-after-free-based attacks harder" [11].

When the GC needs memory from the operating system, it doesn't take it one
object at a time. It asks for whole blocks of 16 KB, which JSC calls
`MarkedBlocks` (`heap/MarkedBlock.h`) and arranges the objects inside each
block itself. On 64-bit Apple platforms those blocks come from `libpas`
(`Source/bmalloc/libpas/`), the allocator that serves the rest of WebKit
too [12]. `libpas` replaced `bmalloc`, WebKit's older allocator, including
the `fastMalloc` API that the engine and WTF use, the Gigacage and
`IsoHeap<>`. `libpas` also manages the memory that holds JIT-compiled code
(`Source/bmalloc/libpas/Documentation.md`).

The Gigacage and `IsoHeap<>` are both hardening measures. The `Gigacage` is
a large reserved region of address space for data that JavaScript indexes
into directly, like `ArrayBuffer` contents (`runtime/ArrayBuffer.cpp`). The
region is followed by a 32 GB "runway", enough for any 32-bit index into
elements of up to 8 bytes, so an out-of-bounds index into caged data stays
within the cage and its runway instead of reaching other memory [13].
`IsoHeap<>` was used to give chosen C++ types their own heap, the C++
counterpart of `IsoSubspace`. By the 18.5 tag WebKit had replaced it with
"TZone" heaps (`WTF_MAKE_TZONE_ALLOCATED`, used in WebCore, WebKit and
JSC). Instead of one heap per type, TZone sorts types of the same size into
a few buckets and picks each type's bucket from a seed based on the boot
and the process, so which types share memory changes from one boot to the
next (`Source/bmalloc/bmalloc/TZoneHeapManager.cpp`).

## Playing with the `jsc` shell

Building JSC on its own gives us `jsc`, a command-line shell with no
browser around it. It's the fastest way to run JSC tests and experiment
with engine options, which are passed as flags. For example,
`--useFTLJIT=false` stops JSC at the DFG and `jsc --options` lists every
option with its current value.

## Watching a function climb the tiers

Everything above can be seen directly with `jsc`. The shell has built-in
helpers for exactly this, `noInline`, `numberOfDFGCompiles` and `describe`,
and engine options that report what the JITs are doing.

### Getting jsc and the examples

macOS ships a `jsc` of its own, at
`/System/Library/Frameworks/JavaScriptCore.framework/Versions/A/Helpers/jsc`.
It runs the examples below, but it is the Release build of the JSC that
comes with the installed macOS, so its output differs in the details. The
output in this post comes from a Debug `jsc` built from the Safari 18.5
tag. The README in `webkit_playground/jsc_examples/` [14] explains how to
build it. The build puts the shell at `WebKitBuild/Debug/jsc` inside the
WebKit checkout, next to the `JavaScriptCore.framework` it was built with.
It has to load that framework rather than the one in macOS and
`DYLD_FRAMEWORK_PATH` tells the dynamic loader where to look.

Having our source checked out in `~/WebKit`, we set up `jsc` once per
terminal with an alias that sets `DYLD_FRAMEWORK_PATH` only for `jsc`:

```sh
export DYLD_FRAMEWORK_PATH=~/WebKit/WebKitBuild/Debug
alias jsc=~/WebKit/WebKitBuild/Debug/jsc
jsc -e 'print("hello from jsc")'
```

The commands below are run from `~/webkit_playground`.

### Tiering up

JSC calls code "hot" when it runs often. Every function has a counter that
goes up by 15 each time the function is called and by 1 each time one of
its loops goes round again (`executionCounterIncrementForEntry` and
`executionCounterIncrementForLoop` in `runtime/OptionsList.h`). When the
counter passes a threshold, the function moves up a tier. A "hot loop" is a
loop that runs many times, so the code inside it and the functions it calls
get hot quickly.

In the first example we use this to push one small `add()` function through
all the tiers and then break the guess the optimizing tiers made about it.
Initially a loop calls `add` 200,000 times with integers only, far more
than the thresholds. This makes `add` climb from the LLInt to the Baseline
JIT, the DFG and the FTL. The profiles have only ever seen integers, so the
DFG and the FTL compile `a + b` as an integer addition, guarded by a check
that both arguments really are integers. Then we make one call with strings
on purpose, `add("web", "kit")`, which causes that check to fail. This is
the OSR exit we mentioned earlier. Execution leaves the optimized code and
finishes that call in a lower tier, but the integer-only code stays in
place. Finally a second loop calls `add` with a string and an integer,
which the `+` joins into a string. Each of these calls enters the
integer-only code and exits again. After 100 such exits (the
`osrExitCountForReoptimization` option) JSC throws that code away
(`dfg/DFGOperations.cpp`). `add` runs back in its Baseline code until it is
hot again and JSC optimizes it a second time. The new code isn't a version
for strings only. Profiles add what they see, so they still hold the
integers of the first loop next to the strings and the new code handles all
of these cases.

Two helpers of the `jsc` shell make this visible. `noInline(add)` stops JSC
from copying the body of `add` into the loop that calls it, so it's
compiled as a function of its own and we can watch it alone.
`numberOfDFGCompiles(add)` counts how often `add` has been optimized. It
gives 1 once DFG or FTL code exists for `add`, plus one each time JSC had
to optimize it again (`runtime/TestRunnerUtils.cpp`,
`bytecode/CodeBlock.cpp`). The `| 0` keeps `sum` a 32-bit integer.

**`jsc_examples/tiers.js`**:
```javascript
function add(a, b) {
    return a + b;
}

noInline(add);                          // keep `add` separate to watch it alone

let sum = 0;

for (let i = 0; i < 200000; i++) {      // hot loop, integers only
    sum = add(sum, 1) | 0;
}

print("[+] after the 'int' loop: DFG compiles =", numberOfDFGCompiles(add));

add("web", "kit");                      // a string: the int guess fails, OSR exit

for (let i = 0; i < 200000; i++) {      // recompile with the new types
    add("a", i);
}

print("[+] after the mixed types: DFG compiles =", numberOfDFGCompiles(add));
```

We run it with two `jsc` options:
- `--reportCompileTimes=true` logs a line when a tier compiles a function.
- `--useConcurrentJIT=false` makes the compiles happen on the main thread.

```text
$ jsc --useConcurrentJIT=false --reportCompileTimes=true jsc_examples/tiers.js
Optimized add#DxkD3Z:[..., LLIntFunctionCall, 9 (NeverInline)] using Baseline with Baseline into 704 bytes in 4.064918 ms.
Optimized add#DxkD3Z:[..., NoneFunctionCall, 9 (NeverInline)] using DFG with DFG into 1248 bytes in 15.728543 ms.
Optimized add#DxkD3Z:[..., NoneFunctionCall, 9 (NeverInline) (DidTryToEnterInLoop)] using FTL with FTL into 548 bytes in 20.833166 ms (DFG: 10.899417, B3: 9.933749).
[+] after the 'int' loop: DFG compiles = 1
Optimized add#DxkD3Z:[..., NoneFunctionCall, 9 (NeverInline) (DidTryToEnterInLoop)] using DFG with DFG into 1488 bytes in 1.251457 ms.
Optimized add#DxkD3Z:[..., NoneFunctionCall, 9 (NeverInline) (DidTryToEnterInLoop)] using FTL with FTL into 764 bytes in 4.017834 ms (DFG: 2.324209, B3: 1.693625).
[+] after the mixed types: DFG compiles = 2
```

We left out the lines about `<global>`, the file's top-level code, which
holds the loops and climbs the tiers too. Each `Optimized` line above means
that one of the JITs has just turned `add` into machine code.

Taking the first line apart:

```text
Optimized add#DxkD3Z:[..., LLIntFunctionCall, 9 (NeverInline)] using Baseline with Baseline into 704 bytes in 4.064918 ms.
```

- `add#DxkD3Z` is the function's name followed by a hash of its source
  code, which tells apart functions with the same name. The hash changes
  whenever the code of `add` changes, even its spacing.
- `[...]` stands for memory addresses of JSC's internal records for the
  function. We cut them out because they change on every run.
- `LLIntFunctionCall` is the tier the function was running in, `LLInt`, and
  the kind of code, a `FunctionCall`. In the DFG and FTL lines the tier is
  `None`, because those compilers build a fresh copy of the function that
  hasn't run yet.
- `9` is the size of the function's bytecode in bytes.
- `(NeverInline)` is the flag that `noInline(add)` set.
- `using Baseline with Baseline` names the compiler that did the work.
- `into 704 bytes in 4.064918 ms` is the size of the machine code it
  produced and how long the compile took.

The FTL lines end with two more numbers, such as `(DFG: 10.899417, B3:
9.933749)`. The FTL reuses the DFG's front end to analyse and optimize the
function, then hands the result to its own back end, B3 and Air, which
produces the machine code. The two numbers split the compile time between
these halves, in milliseconds. Here about 10.9 ms went to the DFG part and
9.9 ms to B3 (`jit/JITPlan.cpp`). The times change from run to run, but the
order of the lines and the code sizes don't.

Read from top to bottom, the output tells the story of the example:

1. The first three lines are `add` climbing the tiers while the integer
   loop runs, Baseline first, then the DFG, then the FTL. Each step happens
   when the counter described above passes the next threshold. The
   thresholds are engine options, `thresholdForJITAfterWarmUp=500`,
   `thresholdForOptimizeAfterWarmUp=1000` and
   `thresholdForFTLOptimizeAfterWarmUp=60000`, which `jsc --options` lists.
2. `DFG compiles = 1` confirms that optimized code exists for `add` when
   the integer loop ends.
3. The last two lines are the second round. After the strings broke the
   integer-only code and JSC threw it away, `add` got hot again and the DFG
   and the FTL compiled it once more. There is no new Baseline line because
   the Baseline code was never thrown away. It is what `add` ran in
   between. `DFG compiles = 2` counts this second round.
4. The new code is bigger, 1,488 bytes against 1,248 for the DFG, because
   its `a + b` now has to handle strings as well as integers.

### Watching the speculation fail

Using the `--printEachOSRExit` flag we can see the OSR exit:

```text
$ jsc --useConcurrentJIT=false --printEachOSRExit=true jsc_examples/tiers.js
...
[+] after the 'int' loop: DFG compiles = 1
Speculation failure in add#DxkD3Z:[..., FTLFunctionCall, 9 (NeverInline) (DidTryToEnterInLoop)] @ exit #1 (bc#0, BadType) with executeCounter = 0.000000/1020.000000,
    GPRs at time of exit: ...
```

The FTL code for `add` had speculated that both arguments were integers.
The first string broke that assumption at bytecode 0 (`bc#0`) with reason
`BadType`. Execution left the optimized code, the interpreter state was
rebuilt from the exit's stackmap and that call finished in a lower tier.
The same FTL code then exited 100 more times in the second loop (`exit #2`,
not shown above). Counting the exit reports, which `jsc` prints to stderr,
shows all of them:

```text
$ jsc --useConcurrentJIT=false --printEachOSRExit=true jsc_examples/tiers.js 2>&1 | grep -c 'Speculation failure in add'
101
```

Only after the last of them did JSC throw the integer-only code away. Once
`add` was hot again, it was recompiled.

This is the mechanism behind a whole class of JIT bugs. If the compiler
gets an exit's stackmap or its speculation checks wrong, the lower tier
resumes with the wrong values in the wrong places [1].

### Structures

The `describe()` helper function prints an object's internals, including
its **Structure**. Here we build three small objects:

**`jsc_examples/shapes.js`**:
```javascript
let a = { x: 1, y: 2 };
let b = { x: 3, y: 4 };
let c = { y: 5, x: 6 };       // other order: a different Structure

print(describe(a));
print(describe(b));
print(describe(c));
```

```text
$ jsc jsc_examples/shapes.js
Object: 0x10611c140 with butterfly 0x0(...) (Structure 0x300009ec0:[0x9ec0/40640, Object, (2/2, 0/0){x:0, y:1}, NonArray, PropertyAddition, ...
Object: 0x10611c160 with butterfly 0x0(...) (Structure 0x300009ec0:[0x9ec0/40640, Object, (2/2, 0/0){x:0, y:1}, NonArray, PropertyAddition, ...
Object: 0x10611c180 with butterfly 0x0(...) (Structure 0x300009fa0:[0x9fa0/40864, Object, (2/2, 0/0){y:0, x:1}, NonArray, PropertyAddition, ...
```

`a` and `b` share **one Structure** (`0x300009ec0`), with `x` at offset 0
and `y` at offset 1. `c` has the same properties added in the other order,
so it gets a different Structure (`0x300009fa0`) with the offsets swapped.
Inline caches rely on exactly this. If an access like `obj.x` has only ever
seen objects with the Structure of `a`, its cache knows that `x` is at
offset 0. It checks that the next object has that same Structure and then
loads `x` from offset 0 directly, without looking the property up. That's
why code that builds its objects the same way runs fast. `butterfly 0x0`
shows that none of these small objects needed out-of-line storage.

### Other options worth knowing

| Option | What it shows |
|---|---|
| `--reportBaselineCompileTimes=true` | Baseline compiles only |
| `--reportDFGCompileTimes=true` | DFG compiles only |
| `--reportFTLCompileTimes=true` | FTL compiles only |
| `--verboseOSR=true` | Every OSR entry and exit decision |
| `--useFTLJIT=false` | Stops at the DFG (`--useDFGJIT`, `--useJIT` go lower) |
| `--useDollarVM=true` | Adds `$vm`, helpers for debugging the engine |
| `--options` | Every option, its value and a description |

## References

- [[1] F. Pizlo, "Speculation in JavaScriptCore", WebKit blog](https://webkit.org/blog/10308/speculation-in-javascriptcore/)
- [[2] WebKit documentation, JavaScriptCore](https://docs.webkit.org/Deep%20Dive/JSC/JavaScriptCore.html)
- [[3] F. Pizlo, "Introducing the WebKit FTL JIT", WebKit blog](https://webkit.org/blog/3362/introducing-the-webkit-ftl-jit/)
- [[4] F. Pizlo, "Introducing the B3 JIT Compiler", WebKit blog](https://webkit.org/blog/5852/introducing-the-b3-jit-compiler/)
- [[5] MDN Web Docs, WebAssembly](https://developer.mozilla.org/en-US/docs/WebAssembly)
- [[6] W3C, "World Wide Web Consortium (W3C) brings a new language to the Web as WebAssembly becomes a W3C Recommendation", 5 December 2019](https://www.w3.org/press-releases/2019/wasm)
- [[7] JF Bastien et al., "Assembling WebAssembly", WebKit blog](https://webkit.org/blog/7691/webassembly/)
- [[8] E. Wallace, "WebAssembly cut Figma's load time by 3x", Figma blog, 2017](https://www.figma.com/blog/webassembly-cut-figmas-load-time-by-3x/)
- [[9] "Photoshop's journey to the web", web.dev](https://web.dev/articles/ps-on-the-web)
- [[10] F. Pizlo, "Introducing Riptide: WebKit's Retreating Wavefront Concurrent Garbage Collector", WebKit blog](https://webkit.org/blog/7122/introducing-riptide-webkits-retreating-wavefront-concurrent-garbage-collector/)
- [[11] H. Xu, "Understanding Garbage Collection in JavaScriptCore From Scratch", WebKit blog, 2022](https://webkit.org/blog/12967/understanding-gc-in-jsc-from-scratch/)
- [[12] WebKit documentation, Libpas](https://docs.webkit.org/Deep%20Dive/Libpas/Libpas.html)
- [[13] S. Barati, WebKit changeset r224811, the 32 GB Gigacage runway, November 2017](https://trac.webkit.org/r224811)
- [[14] webkit_playground, `jsc_examples/` (`tiers.js`, `shapes.js`)](https://github.com/b00rito/webkit_playground/tree/main/jsc_examples)

EOF
