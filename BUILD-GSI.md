# Building GSI

GSI is the Kidul base language, and the **GSI** compiler builds it: Zig with Z swapped for G. The
compiler reports itself as `gsi`, takes `.gsi` sources (and still `.kig`, `.aig` and `.zig` —
legacy marks, accepted so an unswept tree still builds), installs to `gsi-out/`, and exposes the
house namespace as `std.k`. The std root file is `std.gsi`.

This document is the whole story of getting a working `gsi` out of this tree on a machine that has
never seen it. Every command below was run in this tree; results are quoted where they matter.

## What is HOST and what is OURS

This document is about the **build machine**. It is not KSD code, and none of the build steps below
is deployed to the drive or lives in any Kidul repository:

- the **seed** compiler is an upstream Zig 0.17.0 release binary downloaded from ziglang.org. It is
  a host tool, used exactly once, and lives wherever that machine keeps it (on this host,
  `~/dev/tools/zig-0.17.0/zig` — a host path, never a path in this tree and never on KSD);
- **LLVM 22**, `cmake` and the C/C++ toolchain are host system software (the distro's job), not
  KSD's;
- `build-llvm/` is a host build directory (a CMake build of `zigcpp`), not source;
- `~/.cache/zig-seed` is a host cache directory.

What IS ours is everything built from this tree: `gsi-out/bin/gsi`, its shipped std
(`gsi-out/lib/gsi/std/`, with `std.gsi` and `Gsi.zig` at its root and the `k` namespace beside it) and the
applications built with it. KSD carries **only the built binaries** — never the seed, never LLVM,
never a build tree.

## Why it is worth building on GSI

GSI is not a fork for the sake of forking. It is a fork because **the more eyes on the software, the
safer it becomes** — the reason we choose open source over closed, applied one level down, to the
compiler itself.

Zig is young and may carry faults nobody has found yet. A fault in a compiler lands in every binary
built with it, so the eyes that would catch it should be more than the ones upstream happens to have.
When we find one of those faults — and the point is never that we want one in Zig — the day we find it
before Zig itself does is the day our workflow is validated everywhere: the fork stops being "a copy
of a compiler" and becomes a second pair of eyes on the language that the whole system stands on.

Compare the alternative. When a vulnerability lands in a closed system, only the team that can read
the source can fix it, and everyone else waits. Our team is everyone: anyone with skill and a working
brain can read this tree and help find the fix. And once the maintainers have decided on the fix, the
path from decision to patched binary is measured in seconds — every character of the code is known,
the reasoning is the only slow part, and the change is built, pushed and recorded. That cycle is the
product.

So the offer to anyone building on GSI is the same one we make for the system it builds: the code is
yours to read, the flaws are yours to find, and a fix is not a ticket in someone else's queue.
Long-term security is not a feature we ship; it is how many people can see the thing at once.

## Prerequisites

- a C/C++ toolchain, `cmake`, `git`
- **zig 0.17.0 release**, sha-verified, for the first bootstrap only — this is the **seed**. Get it
  from ziglang.org/download and check the hash. The seed is used exactly once.
- **LLVM 22** (`llvm-config` on `PATH`) for the LLVM backend and C compilation. 0.17 requires
  LLVM 22; older LLVM will not link.
- disk: the source history is large (`.git` ≈ 533 MB) and a ReleaseSafe build tree adds several GB.

The seed **must itself have LLVM extensions compiled in** if you pass `-Denable-llvm`. A seed built
ARO-only (including one produced by this tree without LLVM) dies at
`unable to build libunwind: ZigCompilerNotBuiltWithLLVMExtensions`, twenty minutes into the link.
The official release binary has them. That is the most expensive mistake available here, so it is
stated first.

Give GSI its own cache so the seed and the fork do not fight over `~/.cache/zig` — the tell is a
`builtin.zig had the wrong size ... overwriting` warning on every other build:

    export ZIG_GLOBAL_CACHE_DIR=$HOME/.cache/zig-seed

($ZIG below is the seed binary for the first build, then `gsi-out/bin/gsi` for every build after.)

## Quick build

    ./patches/apply.sh                 # the GSI layer, idempotent
    $ZIG build --prefix gsi-out        # artefact: gsi-out/bin/gsi

This builds the compiler with the default backend and is enough for pure-GSI work.

## Full build, with LLVM (the one that ships)

    ./patches/apply.sh                 # GSI layer on (idempotent)

    mkdir -p build-llvm && cd build-llvm && cmake .. \
      -DCMAKE_BUILD_TYPE=Release \
      -DZIG_USE_LLVM_CONFIG=ON \
      -DZIG_SHARED_LLVM=ON -DZIG_STATIC=OFF
    cmake --build . --target zigcpp -j$(nproc)

    cd .. && $ZIG build -Denable-llvm -Dconfig_h=$PWD/build-llvm/config.h \
      -Doptimize=ReleaseSafe -Dno-langref=true --prefix gsi-out -j$(nproc)

About twenty minutes on 16 cores, almost all of it one long link. Output: **`gsi-out/bin/gsi`**.

When `-Denable-llvm` is passed the build prints a reminder of the seed requirement. It fires on every
LLVM build, including a healthy one, because build.zig cannot see inside its seed — read it as a
requirement, not a prediction. If the build dies at `libunwind`, the seed is the cause, not the tree.

Once GSI builds once, **GSI builds GSI** — point `PATH` at `gsi-out/bin` and rebuild. The seed is
needed exactly once per machine.

### One artefact, no debris

`gsi-out/` is the only compiler that lives in this tree. `zig-out/` and `aig-out/` are pre-rename
leftovers, not part of the build; their presence means something stale was restored, never that the
build is healthy.

Editing `build.zig` alone does not cost a relink — a text change there recompiles the build runner
only: measured at **4.5 s**, compiler byte-identical afterwards.

## Verify it works

    gsi-out/bin/gsi version                    # 0.17.1-dev.<n>+<sha>
    ldd gsi-out/bin/gsi | grep -c libLLVM      # 6 LLVM/clang/lld libs on a full build
    gsi-out/bin/gsi build-exe -fllvm --cache-dir ./.cache-probe \
      -femit-bin=./hello hello.gsi && ./hello  # llvm-ok

`-fllvm` failing while `version` succeeds means you built without LLVM. Check `ldd`, not the version
string: the version string is the same either way.

And the `k/` namespace must be live:

    const std = @import("std");
    pub fn main() void {
        const k = std.k;      // k/ rides inside std (k/k.gsi, beside std.gsi)
        _ = k;
    }

A Kidul repository refuses to build unless it can see that namespace; the guard is
`!@hasDecl(std, "k")` → "build refused: not GSI (see docs/law/GSI.md)". If you see "module 'k' not found", the install step
or the `lib/std/k` symlink has regressed.

## Mark (naming) — the language is GSI

`kidulgames/docs/law/GSI.md` (LOCKED) is the naming authority: one name (GSI), and the mark is
`.gsi`. In this tree that means, in particular:

- the std root is **`lib/std/std.gsi`** (no `std.zig` twin — a twin is a copy the compiler would
  compile beside the real one); every std file imports `"std.gsi"`;
- the house namespace is **`k/k.gsi`**, re-exporting `fs.gsi` and `img.gsi` (and `raster.gsi` when it
  lands) — no `.kig` names anywhere in `k/`;
- the compiler still READS the legacy marks (`.kig`, `.aig`, `.zig` sources; `build.kig`,
  `build.aig`, `build.zig` build scripts; the manifest is `build.zig.zag`) so unswept trees build;
- the manifest `build.zig.zag` is the one surviving `zig` in our code base — the tribute to Zig for
  the base code.

## Pin

- **Pinned base**: Zig 0.17.0 RELEASE source (git tag `0.17.0`, commit
  `afee4225358129f909e01dfaed265dca0977befe` = "Release 0.17.0"). Never a moving branch.
- **Bootstrap compiler**: a sha-verified 0.17.0 release binary. The release source is exactly what
  the binary claims to be, so seed → fork is a congruent one-hop bootstrap.
- **Version**: 0.17.1 — Zig refuses to build a fork whose version is not greater than the tagged
  ancestor, so the guard bumps BOTH `CMakeLists.txt` (`ZIG_VERSION_PATCH` → 1) and `build.zig`
  (`zig_version` → 0.17.1). The binary reports `0.17.1-dev.<n>+<sha>`.

## Why not master

First attempt (0.16.0 era) pinned master@738d2be9 assuming it == 0.16.0. Wrong: master had already
rolled into 0.17.0-dev and its build.zig required a stdlib newer than the seed compiler (`.Ignore`
StdIo, 3-arg `openDir(io,…)`). That bootstrap drift is precisely the failure mode GSI exists to kill —
so the fork pins the RELEASE tag, never a moving branch.

## Patch series

`./patches/SERIES`, applied in order by `apply.sh`. The patches describe the pinned 0.17.0 base plus
the GSI layer as it was first minted; the tree's HEAD carries the same layer under the current marks
(`.gsi`, `std.gsi`, `k/k.gsi`), so `apply.sh` skips what is already applied:

- **ACTIVE (0.17.0)**:
  - `0001-std-expose-a-namespace.patch` — `lib/std/std.zig`: `pub const a = @import("a/a.zig");`
    **superseded by 0005**, kept because 0005 applies on top of it.
  - `0005-kig.patch` — the namespace layer: `a/` → `k/`, the k re-export, the extension gates,
    artefact named `kig` at the time (the compiler is `gsi` now), install to `gsi-out/`, with the
    legacy marks still accepted.
- **OBSOLETE (0.16.0-only — archived, NOT applied)**:
  - `0002-default-lld-x86_64-glibc-sframe.patch` — 0.17's rewritten linker links glibc >= 2.39
    `.sframe` clean (verified glibc 2.44, `build-exe -lc` exit 0).
  - `0003` / `0004`-kidulwm-sema-*.patch — the 0.16-only `Sema.elemPtrArray` panic. The fix lived in
    the application that tripped it (array-decay on `readdir` `d_name`), never in the compiler.
    0.17 does not have the assert.

## Build status

**Works today**: pure-Zig AND C compilation with the LLVM backend (LLVM 22.x), verified by a
from-scratch build in an empty tree — no `gsi-out`, no `aig-out`, one official seed — producing
`gsi-out/bin/gsi` that links `libLLVM.so.22.1` and compiles a `-fllvm` probe. Drop-in verified against
real Kidul applications: a window-manager tree and a file browser both build clean.

The `k/` namespace is young: `k.fs` is a wrapper over `std.Io.Dir` (io-explicit, plus a `*Here`
convenience layer), `k.img` is still a placeholder stub, and `k.raster` (the house rasteriser's flat
path) is the first real pixel module. It grows as the applications need it, and it never changes
name when upstream moves.

## Dogfood gate (before a GSI binary ships anywhere)

1. `gsi-out/bin/gsi version` reports `0.17.1-dev.*`
2. `ldd gsi-out/bin/gsi | grep libLLVM` is non-empty, and a `-fllvm` probe runs
3. The applications it serves build with the produced binary, not just the seed
4. `.gsi` sources are accepted, and `.kig`/`.aig` still are, so old trees are not stranded

## Laws

- The seed compiler is used exactly once. After that, GSI builds GSI. If the seed is ever needed
  again it is an official sha-verified release binary — never a random dev tarball off a branch.
- The seed must have LLVM extensions when `-Denable-llvm` is passed. That is a property of the
  binary you feed in, not of this tree.
- One artefact per tree: `gsi-out/`. Stale `zig-out/` and `aig-out/` are debris.
- Upstream pulls are deliberate, manual, and rare. `git fetch` of ziglang/zig into this repo is
  archaeology, not a merge invitation.
- Local work is signed and recorded. Nothing about the workflow depends on a forge being reachable;
  the forge is a publishing surface, not the source of truth.
