# GSI — the language B&B speak

**GSI is Zig's grammar and standard library wearing the house's own name.** Files are `*.gsi`, the
build graph is `build.gsi`, the library is the `std` that ships with the compiler, which adds a `std.k`
namespace for what we ship. The name is *God Speed Indeed* — the words we say to each other every session, not an acronym to
explain to a stranger.

One line, if you only read one: **`.gsi` is the door, `@hasDecl(std, "k")` is the lock, and `gsi build`
is the key** — bare, no flags; the house build is `safe`, checks on.

---

## Sixty seconds, from cold

    ls ~/dev/GSI/gsi/gsi-out/bin/gsi            # the compiler. pinned. ours.
    ~/dev/GSI/gsi/gsi-out/bin/gsi version       # 0.17.1-dev.47+9e1baccb5

    mkdir hello && cd hello && mkdir src
    # build.gsi and src/main.gsi exactly as in START-HERE.md
    ~/dev/GSI/gsi/gsi-out/bin/gsi build run     # GSI! hello from a .gsi file

Run that with the `zig` that is on PATH instead and it refuses twice: once because upstream cannot see
a `build.gsi` at all, and once — if you rename the file to fool it — because the build script's own
first line stops it. That is the whole design in one paragraph: the base cannot be swapped by accident.

---

## Read this when

| you want to                                  | read                                            |
|----------------------------------------------|-------------------------------------------------|
| build and run something, in ten minutes      | [START-HERE.md](START-HERE.md)                  |
| know why it is called GSI and not Zig, Kig   | [WHY.md](WHY.md)                                |
| write a `.gsi` program today                 | [LANGUAGE.md](LANGUAGE.md)                      |
| understand `build.gsi`, profiles, artefacts  | [BUILD.md](BUILD.md)                            |
| add an app or an organ to the fleet          | [BUILDING-ON-IT.md](BUILDING-ON-IT.md)          |
| fix a build that refuses, or trust a machine | [TRAPS.md](TRAPS.md)                            |
| decode a house word (ksm, organ, bill, seat) | [GLOSSARY.md](GLOSSARY.md)                      |
| find which repo does what, and where it runs | [MAP.md](MAP.md)                                |
| the ruling itself, in the owner's words      | `kidulgames/docs/law/GSI.md`                    |

The law is two files, both real: `kidulgames/docs/law/GSI.md` (one name — GSI; the manual is ours; Zig
named as the ancestor) and `kidulgames/docs/law/KIG.md` (kept as provenance; its operative rulings are
carried forward by reference). This folder is the front door to them, kept
short on purpose — a front door that takes an hour is a wall.

---

## The three words you must not confuse

    GSI   the language, its compiler and its manual. One name (law: GSI.md §1).
    gsi   the command. `gsi build` on a `build.gsi` tree; artefacts land in `gsi-out/`.
    ksm   the compositor. The house's desktop. Not a language and not a compiler.

---

## Honest state, 2026-12-28

**Done, in the trees:** every house source is `.gsi`; every house build graph that owns its build is
`build.gsi`; the compiler's own vocabulary is GSI (cut 2, landed 2026-12-28: `gsi` binary, `gsi-out/`,
`.gsi-cache/`, `std.Gsi`, `GSI_*`), proved on this tree with `gsi build --prefix gsi-out` and a fresh
`gsi init` + `gsi build` in a scratch tree.

**Still being swept:** the old spelling survives only in migration code and in prose that has not been
re-read yet (the law's docs pass, page by page, §6.4; the fleet's `build.gsi` guards still carry the old
panic wording). It is a sweep in progress, not a second name.

**Not ours, not touched:** vendored upstream stays `*.zig` byte-identical. `ktty` IS written in GSI —
704 `.gsi` sources — and what remains `.zig` inside it (498 files) is all vendored packages under
`zig-pkg/` plus the upstream `pkg/` arms we do not build. Saying otherwise would be a lie with a
filename.
