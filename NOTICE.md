# NOTICE

VentureCore is a MIT-licensed starter base for building a SyringeEx platform DLL
for *Command & Conquer: Yuri's Revenge*.  The MIT license in `LICENSE.md` applies
to the original source code in this repository only.  This file records the
third-party components the build and the runtime touch, and what is (and is not)
distributed here.

## Summary

| Component | Distributed here | License / terms | Notes |
| --- | --- | --- | --- |
| VentureCore base source | yes | MIT (`LICENSE.md`) | Copyright (c) 2026 The VentureCore Contributors |
| Prebuilt `VentureCore.dll` / `.pdb` | **no** | - | source-only: no binary is attached to any release; see "Published binaries" |
| `gamemd.exe` and game assets | no | proprietary (EA / Westwood) | the user must own a copy of Yuri's Revenge 1.001 |
| YRpp (engine wrapper headers) | no | no repository-level license; 1 of 337 files (`QueueClass.h`) is GPL-3.0-or-later and is never instantiated; no terms at all for the rest | external build dependency, fetched locally, pinned by commit; its inline thunks are compiled into the DLL |
| SyringeEx (`Syringe.exe`) | no | not covered; interface format only | used at run time; only the documented section format is used |
| Ares | no | per its own project | optional host, detected at run time only |
| Phobos | no | per its own project | optional host, detected at run time only |
| Kratos | no | per its own project | optional host, detected at run time only |

## YRpp

`external/YRpp/` is the YRpp engine wrapper that provides the C++ view of
`gamemd.exe`.  **Repository level: no license.**  YRpp ships no `LICENSE` /
`COPYING` file and its README states no terms; the community uses it in practice
without a formal grant.  **File level: not uniform.**  In the pinned revision
`QueueClass.h` carries an explicit **GPL-3.0-or-later** notice (the file comes
from TS++, credited there to CCHyper and ZivDero) and defines every queue member
function **inline in the header**, so any call to one of those members compiles a
GPL implementation into the calling binary.  An audit of the pinned tree
(`scripts/check_copyleft.py`) finds exactly that one file carrying a copyleft
notice among 337 source files; no other file states any terms.

This platform therefore **instantiates nothing from `QueueClass.h`**.  The one
place that needs the engine's event out queue - `EventClass::OutList`, in
`src/Engine/Hooks.Events.cpp` - appends to the queue with its own code, written
against the queue layout measured in `gamemd.exe` (`Count` at `0x00A802C8`,
timestamps at `0x00A83A54`, i.e. `+0x378C`); `QueueClass.h` is used only for its
declaration, as the type of the engine object.  The release gate fails when a
copyleft-marked YRpp header is used through one of its members (directly or
through an alias bound to the engine object), and when the set of copyleft-marked
files in the pinned tree changes (`scripts/check_copyleft.py`, wired into
`scripts/verify_build.py`).

### What a built DLL actually contains

**The MIT grant in `LICENSE.md` covers this repository's own source code.  It
does not, and cannot, cover the rest of what the compiler puts into the binary.**
Being precise about the difference is the point of this section:

* **VentureCore's own code** - everything under `src/`, `include/` and `tests/`
  - is MIT, and the DLL carries its compiled form.
* **Code generated from YRpp headers is also in the DLL.**  YRpp is not only
  declarations: `JMP_THIS` / `JMP` engine-call thunks, `DEFINE_REFERENCE`
  bindings and template helpers are written *inline in the headers*, so the
  compiler emits machine code from YRpp's own text wherever the platform calls
  one.  Examples present in the v2.1.1 image (confirmed from its `.pdb`):
  `INIClass::ReadBool` / `ReadString` / `ReadInteger` (`CCINIClass.h`)
  and `YRMemory::Allocate` / `AllocateChecked` (`Memory.h`).  YRpp states no terms
  for any of that, so those bytes are under **no grant at all** - not MIT, not
  GPL.  Every platform that compiles against YRpp - Phobos and its forks, this
  base, anything built from it - is in the same position.
* **`StaticInits.cpp` is compiled but its code is not linked.**  That file is
  the one substantial piece of YRpp *authorship* the build pulls in; every
  function it defines is unreferenced by this platform, and
  `FunctionLevelLinking` (/Gy, see `VentureCore.props`) plus the linker's
  `/OPT:REF` drop them from the image.  The image contains **no code** for them
  and the v2.1.1 `.pdb` has **no procedure or public symbol** for them
  (`SlaveManagerClass::ZeroOutSlaves`, `HouseClass::CountOwnedNow`,
  `TechnoClass::GetIonCannonValue`, ...).  Its *type stream* does still list those
  members, because the class declarations come from headers that are compiled - a
  declaration is not an implementation, which is the distinction this whole
  section is about.  **The no-code result holds only as long as nothing calls
  them**: calling one puts that function, and only that function, back into the
  binary.

### No additional permission exists

There is no written permission, exception or waiver from YRpp's authors covering
this use, and this project does not claim one.  It makes **no grant of any kind
on YRpp's behalf**, and a derived platform cannot obtain such a grant from it
either.  The honest summary of a DLL built from this base is therefore:
*MIT for VentureCore's code, and no licensing claim whatsoever about the
YRpp-derived portions*.  A derived platform should describe its own artefacts the
same way rather than repeating this base's MIT notice as if it covered
everything in the image.

The rest of the dependency is handled as before:

* this repository does **not** redistribute YRpp - `external/YRpp/` and
  `external/YRpp.commit` are excluded by `.gitignore`.  The one committed file
  in that directory, `external/YRpp.sha256`, is a manifest of file hashes (no
  YRpp source) used to verify the local checkout, so it is not a redistribution
  of YRpp either;
* the local checkout is fetched with `scripts/linux/fetch_yrpp.sh` and pinned by
  commit in `src/Core/EnginePin.h` (`VC_YRPP_PIN`).  The build refuses to run
  against a different revision (`scripts/linux/check_yrpp.py`, plus
  `static_assert`s in `src/Engine/EngineCompat.h`);
* only public headers and `StaticInits.cpp` from that external checkout are
  compiled - no YRpp source is copied into this repository.

A derived platform must make the same separation, must not vendor YRpp, and must
not instantiate the copyleft-marked header either; run `scripts/check_copyleft.py`
after a pin update or before adding a new engine call.

## Published binaries

**This repository publishes no binaries.**  No DLL or PDB is attached to any
release, and none will be: a release is a tag (the source tree) plus notes.  The
source archives GitHub attaches to a tag carry this repository's MIT source only
- YRpp is an external checkout fetched with `scripts/linux/fetch_yrpp.sh` and is
not vendored - so nothing compiled from YRpp headers is distributed from here.

A binary that you build yourself is a different matter.  It carries the code the
compiler emits from YRpp's inline headers, described above in "What a built DLL
actually contains", and those bytes are under no grant.  What may be done with
such a binary is a question for YRpp's authors; a licence on your own code does
not settle it, and this base neither claims nor can supply a grant for it.

### Withdrawn binaries (v2.0.0, v2.1.0, v2.1.1)

Prebuilt DLL/PDB attachments were offered until 2026-11-28.  They were withdrawn
because each image redistributed third-party code without a basis this repository
could provide:

* `v2.0.0` and `v2.1.0` (withdrawn 2026-11-24) also compiled YRpp's
  GPL-3.0-or-later `QueueClass::Add` implementation inline.  Those images were
  combined works distributed without the corresponding GPL notice and
  corresponding-source arrangement.
* `v2.1.1` (withdrawn 2026-11-28) no longer instantiated `QueueClass`, but still
  carried the unlicensed code the compiler emits from other YRpp inline headers -
  the same condition as any binary built from this base, and the reason no binary
  is offered at all from now on.

Withdrawal stops **further** distribution from these pages.  It does not
retroactively complete the notice and corresponding-source obligations of
distributions already made, and it does not revoke rights a recipient has already
obtained.  For a copy that is already out there, the corresponding source is the
tag tree, and the build inputs are on record:

| Withdrawn binary | Corresponding source | Tag commit | YRpp pin | Build command |
| --- | --- | --- | --- | --- |
| `v2.0.0` | the `v2.0.0` tag tree | `db2bce1` | `c6c522f7` | `scripts/linux/build_linux.sh Release --build-type RELEASE` (or `VentureCore.sln`, `Release\|Win32`) |
| `v2.1.0` | the `v2.1.0` tag tree | `0123ec3` | `c6c522f7` | same |
| `v2.1.1` | the `v2.1.1` tag tree | `ec85436` | `c6c522f7` | same |

Those tag trees are MIT for this repository's own source (`LICENSE.md`).  The
third-party portions of a rebuilt image are as described earlier in this file: the
`QueueClass.h` part is GPL-3.0-or-later - GPL-3.0 terms apply to it, including
licence/copyright notice and complete corresponding source - while the rest of
YRpp states no terms, so redistributing a build needs a grant that does not exist
and that this repository cannot give.  A rebuild is not byte-identical to a
withdrawn file (the embedded build stamp differs); the `GitCommit` and
`YrppCommit` strings in a copy's version resource identify which tag and pin it
came from.

The tags and their source trees are unchanged and remain available.  See issue #1
for the report and the handling.

### Errata in the v2.1.1 release text

**The `v2.1.1` tag still carries the sentence "The distributed DLL is
consequently built from MIT-licensed code only"**, introduced by that release and
removed here.  A published tag is not rewritten - its SHA is what readers and
reviewers verify against - so the correction lives on `main` plus an errata note
on the v2.1.1 release page.  The v2.1.1 binary has since been withdrawn as well;
the release page records both the errata and the withdrawal.

## SyringeEx

VentureCore is loaded by SyringeEx (the Syringe fork that scans the two sections
below) through `.syhks00` for hooks and `.syexe00` for host declarations.  The
section layout is used as a documented interface fact:

* no SyringeEx headers are copied into this repository;
* the `DEFINE_HOOK` / `DEFINE_HOOK_AGAIN` / `REGISTERS` macros and the
  `SyringeFeatures` flags come from the external YRpp `Syringe.h`, i.e. from the
  external build dependency, not from a vendored SyringeEx source tree;
* the platform refuses to start when it detects an older Syringe (the
  `SyringeFeatures` flags are false) instead of risking a corrupted process.

## Ares, Phobos, Kratos

These are optional host platforms.  VentureCore detects whether their modules
are loaded in the game process and logs the detected set (see
`docs/HostMatrix.md`).  A derived platform can register its own private hosts
the same way (source-level, explicit bit; no code is copied from a host).  The
base has:

* no code copied or vendored from any of them;
* no link dependency on any of them;
* no functional dependency - they can be absent, present, or in any combination,
  and the base still runs.

The extension-storage layer deliberately does **not** use the engine's unused
`AbstractClass` extension slot, because DLLs in the Phobos lineage own that slot.
Features that interoperate with a host platform would have to be opt-in and are
not part of the base.

## No Phobos code

All source code in this repository was written for VentureCore.  The base
contains no Phobos source code and does not call Phobos extensions.

## Game and trademarks

`gamemd.exe`, Yuri's Revenge, Command & Conquer and related names and assets are
the property of their respective rights holders (Electronic Arts / Westwood
Studios).  Nothing in this repository grants any rights to them.  VentureCore
requires a legitimate installation of the game and does not distribute or
reproduce any game data.

## Derived platforms

If you publish a platform built from this base, keep this NOTICE (and
`LICENSE.md`) with your distribution and add your own third-party notices.  If
you copy GPL-3.0-licensed feature modules into your platform, the combined work
must be GPL-3.0 - see `docs/Licensing.md`.
