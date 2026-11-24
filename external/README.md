# external/ - build dependencies, not vendored

Nothing in this directory is committed, except `YRpp.sha256` - the content
manifest of the pinned YRpp tree (sha256 hashes only, no YRpp content).  It
holds the engine bindings the platform compiles against.

## YRpp

`external/YRpp/` is the YRpp engine wrapper (headers + `StaticInits.cpp`) that
provides the C++ view of `gamemd.exe`. It is pinned by commit in
[`../src/Core/EnginePin.h`](../src/Core/EnginePin.h) (`VC_YRPP_PIN`).

**Licensing: two different statements, do not merge them.**  At the repository
level YRpp carries **no license file and no stated terms**, so it is **not**
redistributed with this repository - it is an external build dependency
(`NOTICE.md`).  At the file level it is **not uniform**: `QueueClass.h` carries an
explicit GPL-3.0-or-later notice and defines its members inline, so this platform
never instantiates it (`scripts/check_copyleft.py`, enforced in the release gate;
run that gate with `--strict` for acceptance, where a missing checkout fails
instead of skipping).  The remaining headers state nothing, which is not the same
as being MIT: the inline engine-call thunks the compiler emits from them are in
every DLL built here and are under no grant - see the "What a built DLL actually
contains" section of `NOTICE.md`.

Fetch it with a local checkout:

```bash
scripts/linux/fetch_yrpp.sh                 # finds a checkout on this machine
scripts/linux/fetch_yrpp.sh --from /path/to/YRpp
```

The script copies the headers into `external/YRpp/`, drops the upstream `.git`,
writes `external/YRpp.commit` and verifies the copy against
`external/YRpp.sha256` before swapping it in. `scripts/linux/check_yrpp.py`
(run by the build script) checks both the commit and the content manifest, and
refuses a dirty checkout.  When the pin changes, regenerate the manifest with
`fetch_yrpp.sh --write-manifest` and commit it; a non-git source tree is only
accepted when its content matches that manifest.
