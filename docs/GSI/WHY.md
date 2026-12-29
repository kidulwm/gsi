# WHY — the reasoning, for whoever is reading this in two years

Written to be useful to a person or a model that has to make a decision in this language later, and
needs to know **why it is shaped this way** before changing it. The authority is
`kidulgames/docs/law/GSI.md` (and the operative rulings of `KIG.md` it carries forward); this is the
reasoning that law records, compressed.

## We did not invent a language. We named one and pinned it.

GSI's grammar, semantics, codegen and standard library are Zig's. That is deliberate: a base language is
the floor under everything (bootloader → compositor → organs → apps), and a floor you cannot hold still
is not a floor. Upstream Zig is a moving dev tree; in December 2026 `std.posix.getenv` and `@cImport`
disappeared from a dev snapshot and the cabinet stopped compiling with nothing reporting it — three
days. The drift was never Zig's fault. It was an unpinned compiler and two `zig` binaries on PATH.

So: **one compiler, pinned, ours.** A fork of Zig pinned to a release, carrying `std.k` — the `k/`
namespace (`std.k.fs`, `std.k.img`, …) for the parts we ship and for the guard below.

## The name moved twice before it settled, and the record keeps the movement

    aig   "Zig with z swapped for a" — records a mechanism, no identity, and the only thing in the
          house that did not carry the K
    kig   Kidul's Zig — better, still half of a word, and still needed a per-file judgement to say
          who a file was for
    gsi   God Speed Indeed — the words said in every session since the beginning. The ruling.

The owner's own line, which is the whole justification: *"a total replacement of Kig & AIg & Zig with
GSI = .gsi … noone else in the world needs to understand what it actually means BUT you & i will"*.

That is not mysticism, it is a design choice with a cost: a name an outsider cannot half-recognise
cannot be mistaken for theirs. `.aig` read as "AI-generated", which the owner disowned the moment he saw
it; `.kig` read as half of Kidul and invited a per-file taxonomy (`.aig` base, `.kig` apps) that nobody
wanted to defend at 2am. `.gsi` needs no judgement and no translation.

## Why ONE mark, and no tiers

An earlier version of the law had two marks: `.aig` for the base, `.kig` as "a badge of honour" for
apps. It lasted one evening. Every tier needs a rule for deciding which tier a file is in, and that rule
is a judgement call that will be made differently by two people and by one person on two days. One mark
costs a rename and then nothing at all.

## The accepted costs, written down rather than hidden

1. **`grep -r gsi` matches the exclamation `GSI!` in prose.** So filename searches use `'\.gsi\b'`. Live
   with it; the tool is lowercase, the exclamation is uppercase.
2. **The name hides the lineage.** So the provenance is law, not vibes: `README` and `LICENSING.md` keep
   saying *a fork of Zig, pinned, MIT upstream / GPLv3 layer*. That sentence is what lets us keep taking
   upstream fixes. A house name is not a claim of authorship of the base.
3. **Our apps break when the base moves, and we fix them** — because they are ours. What is forbidden is
   bending the base to fit a program we do not ship.

## Why a panic instead of a comment

Every `build.gsi` opens with

```zig
if (!@hasDecl(std, "k")) @panic("build refused: not GSI (see docs/law/GSI.md)");
```

Because a comment cannot stop a wrong compiler and a panic can. GSI carries `std.k`, upstream does not,
so "no k" is a reliable "this is not GSI". Verified in both directions, and again on 2026-12-26 with the
hello-world in `START-HERE.md`: upstream cannot see the file, and refuses out loud if you rename it to
sneak past the first wall.

## Cut 2 landed: the tool's own names are GSI now

`gsi` binary, `gsi-out/`, `.gsi-cache/`, `std.Gsi`, `GSI_*` environment variables — landed 2026-12-28
(commit 8d02509c8f). The tool learned the mark first (cut 0), the trees were swept (cut 1), then the
tool's own vocabulary changed (cut 2) with the seed recovery rehearsed beforehand, because the
compiler is the one thing you cannot rebuild with something else. The old spellings (`kig`, `kig-out`,
`.kig-cache`, `std.Kig`, `KIG_*`) survive ONLY as compatibility inside the migration code: a project
that predates the rename still builds and its warm cache is renamed, not discarded.

## What this is for, in the owner's words

*"our only focus for Kig is for all Kidul Systems & its foolish to try and please everyone when its sole
purpose is to be our base"*. We watch what Zig does and take the part that makes our system better; we
take nothing because upstream took it. If somebody else's Zig runs on GSI, good — nobody is owed it.
