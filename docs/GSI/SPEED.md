# SPEED — the machine-friendly question, measured

Written 2026-12-28, in answer to Barticus's ponder:

> "wouldn't our .gsi libraries be better off all in .md files ? ... humans code for humans BUT you can
> build .gsi knowing what a computer actually finds the easiest & cheapest ... at the end of the day
> that is probably binary ? ... any speed ups you can see that while keeping .gsi solid could be done
> in a more computer & you friendly way -> we should look into adopting anything provably better than
> the old Zig base"

A ponder is answered by a number, not by an opinion. These were measured on this workstation with
`~/dev/GSI/gsi/kig-out/bin/kig` (0.17.1-dev.34+939515b9d) in a scratch directory; the bench is
`bench.gsi` (a 200,000,000-iteration multiply-add loop) and a hello-world that imports `std`.

## Where a build's time actually goes

    lex + parse only (kig ast-check, hello.gsi)                0.020 s
    lex + parse only (std/Io/Threaded.zig, 808 KB, largest std) 0.107 s   (~7.5 MB/s)
    hello, fresh local cache + warm global cache                6.7 s
    hello, tagged cached (no change)                            0.9 s
    hello, fresh local + EMPTY global cache                     6.9 s
    bench.gsi, Debug, self-hosted backend     build 0.9 s   bin 10.07 MB   run 773 ms
    bench.gsi, ReleaseSafe, self-hosted       build 25.4 s  bin 3.71 MB    run  39 ms
    bench.gsi, ReleaseSafe, -fllvm            build 24.6 s  bin 3.71 MB    run  38 ms
    bench.gsi, ReleaseFast, -fllvm            build 23.3 s  bin 3.88 MB    run  48 ms

Reading:

1. **The grammar is not where the machine's time is.** Parsing the largest std file takes a tenth of a
   second; the smallest real build takes a second and the smallest optimised build takes twenty-five.
   The cost is semantic analysis (types, comptime, generic instantiation) and optimisation/codegen.
   A surface syntax tuned for machines (S-expressions, prefix calls, fixed-width tokens) would be
   optimising the ≤1% row.
2. **The machine already reads binary.** The stage after semantics is AIR -> LLVM IR (or the
   self-hosted x86_64 backend) -> object -> the linker. `.kig-cache` holds the parsed ZIR and the
   objects; the global cache holds the std objects. Every "binary" a syntax could hope to buy
   already exists one stage downstream.
3. **The one big win measured is the mode, not the language.** Same source, Debug vs ReleaseSafe:
   runtime 773 ms -> 39 ms (20x), binary 10.07 MB -> 3.71 MB. That is already house law
   (`TRAPS.md` §9: everything shipped is ReleaseSafe). Dev builds are cheap at Debug (0.9 s) and
   shipped builds pay 25 s to be 20x faster; nothing in the grammar is involved.
4. **Zig's base is already machine-first.** No hidden control flow, no hidden allocation, no GC, no
   runtime, explicit error unions, comptime code generation. The parts a language "for computers"
   would remove are the parts that were never there.

## So: .md, and where a library lives

- Source stays `.gsi`: our trees are `.gsi` (the compiler's own `src/`/`test/` and vendored upstream
  stay `.zig` because the seed compiles them — `KIG.md` §3). `lib/std/k/` is `.gsi` today; the rest of
  `lib/std` is the pinned upstream tree.
- Docs stay `.md` (`docs/GSI/`, every repo's `docs/`). A compiler cannot read prose; a `.md` library
  would need a fence convention and a parser that skips prose, which is a slower and rgrep-hostile
  version of `.gsi` that buys the machine nothing.
- What a `.md` habit CAN buy: generate the reference page from the `//!` headers so a library's prose
  and its code cannot drift (a `doc` step, if the compiler does not print docs itself). That is a
  docs job, not a language change.

## What is left worth measuring (and what is not)

    T1  a precompiled binary interface for std.k (frozen decl table + objects shipped with the
        compiler): would cut the cold-cache build (6.9 s) and the compiler-upgrade rebuild. Measure
        before designing anything.
    T2  the dev/ship mode split as a written policy: dev = Debug/self-hosted (0.9 s), ship =
        ReleaseSafe + -fllvm (already the house rule). No language change.
    T3  an alternative front-end (S-expr / prefix) as a STOPWATCH ONLY: prediction is a saving of
        ~20 ms per file, ~0.3% of a hello build; the verdict is written before the experiment, so only
        run it if the ≤1% row becomes a big number.

RECOMMENDATION (default if nothing is said): the grammar stays Zig's; KIG.md already says
"the language, the grammar and the codegen are Zig's; only the name on the file changes". Adopt
nothing at the language level until a measurement names a number worth the cost of forking it.
