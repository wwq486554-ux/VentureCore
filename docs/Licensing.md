# Licensing

VentureCore is a MIT-licensed *starter base*.  Feature packs built on top of it
are GPL-3.0, and a platform you build from the base may choose its own license.  This document explains what that means in practice and which
components are **not** covered by the MIT grant.

## Summary

| Component | License | Distributed here? |
| --- | --- | --- |
| VentureCore base source (this repository) | MIT - see `LICENSE.md` | yes |
| Prebuilt `VentureCore.dll` / `.pdb` | - | **no** - this repository publishes source only |
| Venture feature packs (a separate repository) | GPL-3.0 (project policy) | no |
| A platform you build from this base ("derived platform") | your choice, see below | your repository |
| YRpp (engine wrapper headers) | no repository-level license; 1 of 337 files (`QueueClass.h`) is GPL-3.0-or-later and is never instantiated; no terms for the rest, but inline thunks from it are compiled into any DLL built here | no |
| SyringeEx (`Syringe.exe`) | not covered; not redistributed | no |
| Ares / Phobos / Kratos | their own licenses; not redistributed | no |
| `gamemd.exe` and game assets | proprietary (EA / Westwood) | no |

## The base: MIT

`LICENSE.md` is the standard MIT license, copyright (c) 2026 The VentureCore
Contributors.  It covers **only** the original source code in this repository.

If you distribute a derived platform, keep `LICENSE.md` and `NOTICE.md` and add
your own copyright line if you changed the code.  MIT does not require you to
open-source your derived platform.

## Our feature packs: GPL-3.0

Feature packs published under the Venture umbrella are licensed **GPL-3.0**,
because they are the product line that actually adds gameplay behaviour and we
want those modules to stay open.

A module copied from such a feature pack into a derived platform brings GPL-3.0
obligations with it.

## Derived platforms: your call

You may license your own platform however you like - MIT, GPL, proprietary -
**as long as**:

* you keep the MIT notice for the base code you copied (`LICENSE.md`, and the
  relevant part of `NOTICE.md`), and
* if you incorporate GPL-3.0-licensed modules (for example from a Venture feature
  pack), the combined work must be distributed under GPL-3.0.  GPL-3.0 is
  viral in that direction: MIT-licensed base code can go into a GPL-3.0 work, but
  GPL-3.0 code cannot be relicensed as MIT/proprietary.

If in doubt, the safe combination for a closed-source platform is: the base code
plus only MIT code you wrote yourself, no GPL-3.0 modules.  The base compiles no
third-party **copyleft** implementation - `QueueClass.h` is GPL-3.0-or-later and
the base appends to the engine event queue with its own code instead of
instantiating that header - but "no copyleft" is not "all MIT": the binary still
carries unlicensed code generated from other YRpp headers (see the YRpp section
below).  That part is the same for every platform built on YRpp, and no licence
in this repository speaks to it.

Because of that, **the base itself publishes no binary at all** (see "Published
binaries"): what is offered here is source.  If you build and publish a platform
of your own, that distribution is your decision and your statement to make.

## YRpp is not covered by the MIT license

YRpp is the C++ wrapper around `gamemd.exe` that the platform compiles against.
**At the repository level it has no license file**; the community uses it in
practice but there is no formal grant.  **At the file level one header is
copyleft:** `QueueClass.h` - derived from TS++, credited there to CCHyper and
ZivDero - carries a GPL-3.0-or-later notice and defines every queue member
function inline, so calling one of them would compile that implementation into
the DLL and make the distributed binary a GPL-3.0 work.  The platform therefore
does not instantiate that header: the engine event queue is appended to by
`src/Engine/Hooks.Events.cpp` with its own code, written against the layout
measured in `gamemd.exe`, and `QueueClass.h` is used only as a declaration (the
type of the engine object).  `scripts/check_copyleft.py` enforces both halves -
no member of a copyleft-marked header is instantiated, directly or through an
alias bound to the engine object, and the set of copyleft-marked files in the
pinned tree is exactly the one audited file.  Release acceptance runs it in
`--strict` mode, where a missing YRpp checkout is a failure rather than a skip.

### What the MIT grant does *not* reach

Removing the one GPL implementation path does **not** make the DLL "MIT code
only".  Two separate things follow from YRpp having no terms at all:

1. **Code generated from YRpp headers is in the binary.**  `JMP_THIS` / `JMP`
   engine-call thunks, `DEFINE_REFERENCE` bindings and template helpers are
   written inline in the headers, so the compiler emits YRpp's own text as
   machine code at every call site.  `INIClass::ReadBool` / `ReadString` /
   `ReadInteger` (`CCINIClass.h`) and `YRMemory::Allocate` / `AllocateChecked`
   (`Memory.h`) are in the v2.1.1 image, confirmed from its `.pdb`.  Those bytes
   are **unlicensed** - neither MIT nor GPL - and this project cannot license
   them on YRpp's behalf.
2. **No exception or extra permission exists.**  There is no written permission
   from YRpp's authors covering this use, and the base does not claim one.

`StaticInits.cpp`, the one substantial piece of YRpp authorship the build pulls
in, contributes **no code** to the shipped image: every function it defines is
unreferenced, and `/Gy` + `/OPT:REF` drop them - the image has no code for them
and the v2.1.1 `.pdb` has no procedure or public symbol for them.  (Its type
stream still lists the members, because the declarations come from compiled
headers; a declaration is not an implementation.)  Calling one of them later
would put that function, and only that function, back in - which is a licensing
question, not a build detail.

The accurate statement for a distributed DLL is therefore: **MIT for
VentureCore's own code, no licensing claim whatsoever about the YRpp-derived
portions.**  A derived platform should describe its own artefacts that way too.

The rest stays as it was:

* YRpp is **not** distributed in this repository (`external/YRpp/` is gitignored);
* it is an external build dependency, fetched locally with
  `scripts/linux/fetch_yrpp.sh` and pinned by commit in `src/Core/EnginePin.h`;
* the MIT grant above covers VentureCore's own code only - it does not make YRpp
  MIT, and it does not grant anything on YRpp's behalf;
* a derived platform must keep the same separation, must not vendor YRpp, and
  must not instantiate the copyleft-marked header either: replace the call with
  your own code against the engine layout, or license the result GPL-3.0.

See `NOTICE.md` for the full statement.

## Published binaries

**No binary is published from this repository.**  Releases are tags (the source
tree) plus notes; no DLL or PDB is attached.  That is deliberate: a build of this
base contains the unlicensed YRpp-derived code described in the previous section,
so the honest thing to publish is the source under its MIT grant, not a binary
whose third-party portions carry no grant this project can give.

Prebuilt attachments were offered until 2026-11-28 and were then withdrawn:

* `v2.0.0` / `v2.1.0` (2026-11-24) also contained the inline GPL-3.0-or-later
  `QueueClass::Add` implementation, i.e. a copyleft portion redistributed without
  the corresponding notice and source arrangement;
* `v2.1.1` (2026-11-28) no longer instantiated `QueueClass`, but still carried the
  unlicensed code emitted from other YRpp headers.

Withdrawal stops further distribution from these pages; it does not retroactively
complete the notice and corresponding-source obligations of distributions already
made, and it does not revoke rights a recipient already has.  `NOTICE.md` ->
"Withdrawn binaries" lists the tag commit, YRpp pin and build command that
correspond to each withdrawn file.

If you publish a platform derived from this base, state the same split on your
own release page: what your code is licensed as, and that the YRpp-derived
portions of the binary carry no grant you can give.

## SyringeEx and the optional hosts

* **SyringeEx** is used at run time and as an interface definition (the
  `.syhks00` / `.syexe00` sections).  No SyringeEx headers or source are copied;
  the hook macros come from the external YRpp `Syringe.h`.
* **Ares / Phobos / Kratos** are optional hosts.  The base only detects their
  loaded modules and logs the result; nothing is copied, linked or vendored.
  Their own licenses apply to them.  A derived platform can register its own
  private hosts the same way (see `docs/HostMatrix.md`); that does not change the
  licensing of the host.

## The game

`gamemd.exe`, Yuri's Revenge and its assets are proprietary property of their
respective rights holders.  VentureCore requires a legitimate installation and
distributes no game data.  Nothing here grants rights to the game.

## Inbound contributions

Contributions to this repository are accepted under the MIT license (inbound =
outbound), unless a contribution file says otherwise.

## Questions this document answers

* *Can I use the base in a closed-source platform?* - Yes; keep the MIT notice.
  The base compiles no third-party **copyleft** implementation (see the YRpp
  section).  Note what that does and does not mean: the DLL is MIT for the base's
  own code, and the YRpp-derived portions in it carry no grant at all - the base
  cannot give you one, and does not claim one.
* *Is there an exception or permission that covers the YRpp code in the binary?*
  - No.  There is no written permission from YRpp's authors, and this project
  makes no claim on their behalf.  What the base can do is keep the GPL-3.0
  header out of the binary and describe the remainder accurately; that is what
  `NOTICE.md` and this document do.
* *Can I redistribute a binary published before the source-only change?* - The
  `v2.0.0` / `v2.1.0` attachments were withdrawn on 2026-11-24 and the `v2.1.1`
  one on 2026-11-28, so these pages no longer offer them.  Withdrawing an
  attachment stops further distribution; it does not revoke a licence a recipient
  already obtained, and it does not mean those binaries may simply be passed on
  either.  Redistributing one has to satisfy the GPL-3.0 conditions that apply to
  the `QueueClass.h` portion (licence and copyright notice, complete
  corresponding source), and for the other copyrighted third-party code in the
  image it needs a grant or other basis that covers it.  VentureCore's MIT
  licence on its own code does not license the whole binary.  Rebuilding from the
  tag is the supported way to obtain one locally.
* *Can I sell a platform built on the base?* - The base allows it; the game,
  YRpp and optional host terms are separate and may forbid aspects of that.
* *Can I copy GPL-3.0 modules into my MIT platform?* - No; the combined work
  becomes GPL-3.0.
* *Can I call `EventClass::OutList.Add()` / other `QueueClass` members?* - No:
  that header is GPL-3.0-or-later, and the call compiles it into your DLL.
  `scripts/check_copyleft.py` fails the release gate when you do.
* *Can I redistribute YRpp?* - No; the repository does not distribute it and the
  project makes no claim that it may be redistributed.
