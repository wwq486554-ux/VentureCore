# VentureCore

VentureCore is an MIT-licensed **starter base** for building your own platform DLL
for *Command & Conquer: Yuri's Revenge* on top of **SyringeEx**.  You copy the
repository, change the platform identity, add feature modules under
`src/Features/`, and compile a single platform DLL of your own - without
modifying Ares, Phobos or Kratos, and without re-implementing the plumbing every
platform needs (startup, logging, INI, host detection, feature switches,
extension storage and persistence, events, commands, the YRpp binding gate, build
scripts).

It is a template, not a mod: it deliberately contains **no gameplay features**.

> **Status: v2.1.1 (stable, 2026-11-19)** - a feature-complete starter base plus
> two Example modules.  The base machinery (startup, logging, config, the INI key
> registry, extension storage with savegame persistence, event channel, command
> registration, lineage detection, the host registry + self-identifying host
> marker, the YRpp binding gate and the verification tooling) is implemented and
> in-game verified.  v2.1.0 was the **second independent-review remediation
> release**: 82 findings were triaged - 74 true issues (54 fixed in
> code/build/tests, 17 resolved by documentation, 3 recorded as no-fix), 4 false
> positives, 1 design decision and 3 in-game/interop retest items.
> **v2.1.1 is a licensing remediation**: the engine event queue is no longer
> appended to through YRpp's GPL-3.0-or-later `QueueClass.h` (that implementation
> used to be compiled into the distributed DLL), and the licensing text now
> separates "no repository-level YRpp licence" from "one header carries an
> explicit GPL notice" (see `NOTICE.md`).  No API, INI key, hook address, export
> or savegame change.  The verification suite is 16 engine-free tests (1,353
> checks), 13 static checks and two Wine probes; the savegame frame/payload,
> event channel and command registry are unchanged, and the hook table is 21
> records.  The automated checks for each layer are named in this
> README and in `docs/`; they do not replace an in-game check.
>
> **That remediation was completed after the release** (issue #1, follow-up
> review), as an unversioned commit: the licensing text no longer claims the DLL
> is "MIT code only" - it states what a built DLL actually contains, including the
> unlicensed code the compiler emits from YRpp's inline headers, and that no
> permission for that exists.  The `v2.0.0` / `v2.1.0` binary attachments were
> withdrawn for the same reason (see `NOTICE.md` -> "Published binaries").  The
> licensing gate now also catches a queue member called through an alias of the
> engine object, and release acceptance runs the verifier with `--strict`, where a
> skipped gate fails.  No code changed, so **v2.1.1 remains the current release**.
> The repository now publishes **source only**: no DLL or PDB is attached to any
> release, and the `v2.1.1` binary was withdrawn together with the historical ones
> (see `NOTICE.md` -> "Published binaries").

## What this base provides

Everything below is implemented; the automated checks that cover a layer are
named with it (an in-game run is still the only end-to-end check - see
[Verifying a build](#verifying-a-build)).

* **Platform identity and versioning** - `src/Core/PlatformConfig.h` is the single
  header that renames the platform; the DLL, INI, log, savegame id and version
  resource follow it.  `src/version.rc` carries name, version, build type and the
  YRpp pin, and the build stamps in the git commit/ref.
* **Startup pipeline** - the `Venture_ExeRun` hook verifies SyringeEx, opens the
  log, loads `<Platform>.ini`, detects the optional hosts, applies the lineage
  check and initializes every registered feature.
* **File logging** - `<Platform>.log` next to `rules.ini`, level-filtered
  (`[Platform] LogLevel=error|warn|info|debug`), one per-process separator header,
  no unconditional `OutputDebugString` in release builds; a failed open falls
  back to the gated debugger helper and a failed write is reported once and the
  line dropped.  `tests/test_logging.cpp` covers the file I/O and
  `scripts/verify_build.py`'s source check covers where the debugger API may be
  called; neither is a game run (see `docs/Logging.md`).
* **INI layer** - a declarative key registry for `<Platform>.ini` (2.0): a
  module declares each key where it reads it, the base validates the value,
  warns about invalid values and unknown keys, exposes `[Groups]` master
  switches and can dump the registry as a template; plus typed reads over the
  engine-parsed `rules(md).ini` / `art(md).ini` and a **rules-INI takeover** that
  hides the platform-owned keys from a host platform loaded next to us (Phobos)
  (see `docs/Ini.md`).
* **Host detection (2.0 model)** - the optional hosts built into the base (Ares,
  Phobos, Kratos) are detected by loaded module and logged as a **set**; a
  feature declares `requiredHosts` (all must be present) and/or `anyOfHosts` (at
  least one), and queries the detected set with `HasHost` / `HasHostBit` /
  `HasHostName`.  There is no support tier.  A derived platform can register a
  private host with an explicit bit, or export the `VentureHost_GetInfo` marker
  (`include/platform/HostMarker.h`) and be discovered at startup (see
  `docs/HostMatrix.md`); the base has no functional dependency on any host.
* **Lineage mutual exclusion** - the DLL exports a lineage marker; a second DLL of
  the same lineage is detected at startup, named in the log and (by default)
  refused, so the second copy never initializes features and there is no second
  extension table or trailer writer.  A refused copy is **inert**: its command is
  not added to the engine command list, its event types are neither sized nor
  dispatched, the rules-INI takeover purges nothing and the savegame hooks do not
  touch the stream (see `docs/Lineage.md`).  The scan is a safety net for this
  lineage, not a security boundary and not a sandbox for foreign DLLs.
* **Compile-time feature registry** - `FeatureDescriptor`, `FeatureContext`,
  `FeatureRegistrar`, `VENTURE_REGISTER_FEATURE` (`include/platform/Feature.h`);
  one `[Features]` switch per feature module (`iniKey`, default on; a module's
  own keys are not switch entries) plus `requiredHosts` / `anyOfHosts` host
  gating.
* **Extension storage** - an extension hierarchy (`AbstractExt ->
  TechnoExt -> FootExt -> UnitExt`, mirroring the Phobos call shape), one
  most-derived instance per owner object, a typed
  `ExtensionStore<TOwner, TExt>` (O(1) owner map + intrusive allocation-order
  list + last-owner fetch cache) and a type-erased global `ExtensionIndex`;
  scenario-clear and savegame plumbing included.  The pointer-invalidation hook
  is wired (it counts the engine's notifications and drops a stale deferred
  allocation), but there is no subscriber API for feature caches yet - do not
  build cache invalidation on it (see `docs/EngineBindings.md`).
* **Savegame persistence** - extension state is appended to the engine's
  savegame stream as a header-first, strictly sequential frame
  (`[magic VNC1][formatVersion][payloadSize][crc32][payload]`) written after every
  known platform's block; the load side reads it at the end of the ordered
  ecosystem blocks.  The payload carries a signature of the platform's saveable
  store set, so a changed feature set or a bumped store version drops the
  extension state (one-time for `v0.2.0` saves) instead of misreading it.  The
  savegame is treated as **trusted input**: the checks are structural, not
  authentication, and tampered/hostile saves are out of scope - see
  `docs/SaveFormat.md`.
* **Event channel** - platform-private network event types `0x70-0x7F` with fixed
  payloads, a responder registry, fail-closed sizing for unregistered numbers
  above the engine's `0x00-0x2E` table, and the engine's 111-byte `EventClass`
  record as the in-process event record (see `docs/EventChannel.md`).
* **Command registration** - new player commands with UI name/category/description
  that the player binds in the game's keyboard dialog (see `docs/Commands.md`).
* **Lifecycle hooks** - `UnitClass` construction, both `UnitClass` destruction
  sites, scenario clear and the engine's pointer-invalidation announcement.
* **Example modules** - `example_unit_counter` allocates/removes a `UnitClass`
  extension (an `ExampleUnitExt` derived from `UnitExt`), counts
  created/destroyed/live units, verifies the base-class views, persists a per-unit
  serial through the savegame trailer and logs sparsely; `example_ini_key` reads
  and takes over one `rules(md).ini` key.  Neither has a gameplay effect; they
  demonstrate the whole feature contract and are meant to be copied.
* **Engine binding gate** - YRpp pinned by commit; enforced by the Linux build
  (`scripts/linux/check_yrpp.py`; on the Visual Studio path run it yourself),
  compile time (`static_assert`s in `src/Engine/EngineCompat.h`) and run time
  (log + version resource).  The target `gamemd.exe` build itself is not declared
  to the injector (no `.syexe00`/`SyringeHandshake`); the supported pairing is
  guaranteed by the installation and injection - see `docs/EngineBindings.md`.
* **Hook catalogue + static verification** - `docs/HookCatalogue.md` lists every
  hook (21 records, 20 distinct handlers); `scripts/verify_build.py` parses that
  table and verifies a built DLL against it without hard-coding a second copy.
* **Unit tests and a benchmark** - `tests/` with engine-free test programs (run
  with `scripts/linux/run_tests.sh`) and the extension-store microbenchmark
  (`scripts/linux/bench_store.sh`).
* **Build system** - Windows `VentureCore.sln` (VS2022, v143) and Linux scripts
  that drive the real MSVC toolchain under Wine.

## Stability and versioning

`v2.1.1` is the current stable release of the base.  Within 2.x the following are
**stable contracts** (changing one requires a major release or a documented
migration):

* the source-level feature API in `include/platform/` (`FeatureDescriptor` with
  `requiredHosts`/`anyOfHosts`/`group`/`defaultEnabled`, `FeatureContext` with
  the `HasHost*`/`Ini*` readers, `VENTURE_REGISTER_FEATURE`, `VENTURE_INI_*`),
  the public host bits (`HostIds.h`), the host marker ABI (`HostMarker.h`) and
  the lineage marker ABI;
* the savegame frame layout `[magic][formatVersion=2][size][crc32][payload]` and
  the payload's store-set signature (bumping one store's `dataVersion` is a
  *store* change, not a base change);
* the event type range `0x70-0x7F` and the event record layout (this is a
  same-build contract - every peer must run a build that agrees with it);
* the hook table in `docs/HookCatalogue.md` for the supported `gamemd.exe` build;
* the `<Platform>.ini` keys documented below, including the key-registry
  behaviour (validation warnings, the startup unknown-key scan, `[Groups]`).

Changing a contract above requires a major release or a documented migration.
2.1.0 keeps the 2.x contracts; a derived platform needs one source-level
adjustment and a recompile: the feature-API callbacks are pinned `__cdecl`, so a
callback defined without an explicit `__cdecl` under the project's `/Gz` default
now fails to compile instead of silently mismatching (keep feature code on
`VentureCore.props` or spell `__cdecl`).  The INI registry also emits more
startup diagnostics.  The savegame frame/payload and the event/command wire
contracts are unchanged, so a 2.0 save loads under 2.1 and vice versa.

## Requirements

| Requirement | Why |
| --- | --- |
| *Yuri's Revenge* 1.001 with `gamemd.exe` | the host executable the hooks are addressed for; not distributed |
| SyringeEx (`Syringe.exe` in the game directory) | injects the DLL; VentureCore **refuses to run under an older Syringe** (a message box explains this and the game is terminated) |
| YRpp checkout at the pinned commit | build dependency, not vendored; fetched into `external/YRpp/` (see below) |
| Visual Studio 2022 (v143) / MSVC 14.44 toolset | build toolchain (on Linux, run under Wine) |
| Ares / Phobos / Kratos | **optional**; detected and logged only |

The DLL is discovered through its `.syhks00` section: SyringeEx scans the game
directory for DLLs that carry that section and loads them.  No registry edits or
launcher changes are needed.

## Building

### YRpp first (both platforms)

YRpp is not distributed with this repository.  Fetch it into `external/YRpp/`
once per checkout:

```bash
# Linux: copy a local YRpp checkout (the helper also writes external/YRpp.commit
# and verifies the copy against the committed content manifest
# external/YRpp.sha256 before installing it)
scripts/linux/fetch_yrpp.sh --from /path/to/YRpp
```

On Windows, clone the YRpp repository and check out the commit named by
`VC_YRPP_PIN` in `src/Core/EnginePin.h` into `external/YRpp` (or run the same
helper from Git Bash).  The Visual Studio build does not run the YRpp gate
itself: run `scripts/linux/check_yrpp.py` after the checkout (the Linux build
runs it automatically before compiling).  The gate rejects a revision that does
not match the pin and a checkout whose content does not match
`external/YRpp.sha256`; when the pin is intentionally updated, regenerate the
manifest with `fetch_yrpp.sh --write-manifest`.

### Linux (MSVC under Wine)

```bash
cd VentureCore
scripts/linux/build_linux.sh Release --build-type RELEASE
```

This drives the real MSVC 14.44 toolchain and Windows SDK under Wine (the same
toolset as the Windows build).  A successful build:

* exits with code 0 and prints a line containing `[linux-build] output:`,
* produces `Release/VentureCore.dll` and `Release/VentureCore.pdb`,
* `file Release/VentureCore.dll` reports `PE32 ... Intel i386`.

Useful options: `--clean`, `-v`, `--jobs N`, `--deploy DIR` (copy into a game
directory), `--fix-eol` (normalise line endings first).  `--build-type` selects
the `RELEASE` / `NIGHTLY` preprocessor define; a build without it is a local
build and is labelled `LOCAL` in the log and version resource.

The build, the unit tests, the benchmark, the ABI probe and the load probe share
one Wine toolchain, so they take an flock in the prefix and serialise against
each other (including across git worktrees that share the prefix).

### Windows

Open `VentureCore.sln` in Visual Studio 2022 and build `Release | Win32`.  The
project uses toolset v143 and expects `external/YRpp/` to be populated as
described above.

## Verifying a build

These automatic checks cover this machine; the in-game run is a human step:

```bash
python3 scripts/verify_build.py         # static: PE image, hook table/exports,
                                        # provenance, sources, hook windows, tools
scripts/linux/load_probe.sh             # dynamic: LoadLibrary, exports, lineage conflict
scripts/linux/probe_hosts.sh            # dynamic: host registration/marker discovery/gating
scripts/linux/run_tests.sh              # engine-free unit tests, same toolchain
python3 scripts/check_live_log.py --dir <game dir>
                                        # optional: judge a live in-game log (normal/probe)
python3 scripts/linux/check_eol.py      # line endings vs .gitattributes
scripts/linux/abi_probe.sh              # optional: engine ABI sizes pinned by EngineCompat.h
```

The build configuration is verified statically as well:
`scripts/linux/build_linux.sh Release --build-type RELEASE --check` (no Wine
needed) cross-checks the project files against the Linux build and prints the
code-generation flag hash shared by the DLL, the tests, the probes and the
benchmark.  `scripts/verify_build.py` needs the pinned engine executable for its
offline hook-window check; pass it explicitly (otherwise that check is an
explicit SKIP):

```bash
VCS_GAMEMD_EXE=/path/to/gamemd.exe python3 scripts/verify_build.py --strict
```

**Release acceptance runs with `--strict`**, which turns every `[SKIP]` into a
failure: a gate that could not run - the licensing audit without an installed
`external/YRpp`, the hook windows without the engine - must not be counted as a
gate that passed.  A dry run without `--strict` is fine for development.

The v2.1.1 source passes the full acceptance suite: 26 translation units with
**0 warnings**, **16 engine-free tests (1,353 checks)**, **13 static checks**,
two Wine probes, **21 hook records / 20 distinct handlers**, and the provenance,
binary-assert, offline hook-window and tooling self-check items described below.
`scripts/linux/bench_store.sh` runs the extension-store microbenchmark and
`scripts/linux/test_fetch_yrpp.sh` / `scripts/linux/verify_incremental.sh` cover
the tooling.  A rebuilt DLL is not byte-identical to a released one (embedded
timestamp / build stamp), so the checks - not a file hash - are the provenance.

`verify_build.py` checks the PE format (PE32/i386), the `.syhks00` hook records
against the catalogue, the hook handler exports (exact match, with stale or
undocumented exports flagged), the offline correctness of every hook window
against the pinned `gamemd.exe` (an explicit SKIP, never a PASS, when no engine
is supplied), the version strings and build provenance (platform name, the
version - required both in the UTF-16LE version resource and as the compiled-in
ASCII literal - the YRpp pin, `PlatformBuildType=RELEASE`, and a `GitCommit` that
matches the working copy), the registered Example feature id, the log-policy
source hygiene, the absence of the removed 2.0 host level API, the absence of the
removed closed-source host's name, the absence of live CRT assert machinery from
the release image, the offline self-checks of the two in-game INI tools, and the
copyleft separation from the pinned YRpp headers (no member of the
GPL-3.0-or-later `QueueClass.h` is instantiated).  It
exits 0 only when every check passes.

`load_probe.sh` performs `LoadLibrary` -> `GetProcAddress` for the base hook
handlers and the lineage markers, validates the marker payload and prints the resolved export count, then loads
a second copy of the DLL under another file
name and expects the conflict counter to become non-zero.  It loads the DLL (its
imports and CRT constructors run) but does **not** run `Startup`, so the engine
hooks, logging, INI and savegame code paths are not exercised by it; an in-game
run is still required for those.

`probe_hosts.sh` covers both host phases: it builds a stub host module plus a
generated source-level registration with an explicit bit, and checks that
detection, `HasHostName`, `(custom)` formatting and the `requiredHosts` gate
track the module being loaded and unloaded; it also builds a platform DLL that
exports the 2.0 `VentureHost_GetInfo` marker and verifies automatic discovery,
bit allocation and the recorded version, plus five malformed markers (wrong
magic, null name, crashing export, wild name pointer, over-long name) that must
be rejected without crashing.  The built-in hosts, the declaration matrix, the
guarded marker reader (wild pointers, the 63-character boundary, truncated
formatting buffers) and the marker validation are covered by
`tests/test_host_registry.cpp` and `tests/test_host_gate.cpp`.

The 2.0 INI key registry is covered by `tests/test_ini_registry.cpp` (defaults,
strict integer parsing and ranges, invalid-value warnings, duplicate keys,
`defaultEnabled`/`[Groups]` gates, the unknown-key scan and the template
rendering) and the production adapter (the Win32 profile API behind `Ini.cpp`)
by `tests/test_ini_adapter.cpp` (missing keys/sections, empty values, case
insensitivity, the buffer-truncation boundary, enumeration limits).  After a run
with `[Platform] DumpIniTemplate=yes`,
`scripts/compare_ini_template.py <generated file> VentureCore.ini.example` checks
that the shipped example still lists exactly the registered keys; duplicate keys
in either file are a hard failure.

`scripts/check_live_log.py` is the in-game aid: it judges the last process block
of a live `<Platform>.log` (`--mode normal`: startup shape, host-set line, `ini
keys:` summary, feature lines, no `[ERROR]`, syringe exit code; `--mode probe`:
additionally the unknown-key/invalid-value warnings, the freshness of the
generated template and the generated-template comparison).  The shipped probe
fixture `scripts/fixtures/probe/VentureCore.ini` is what `--mode probe` expects
to find installed next to `gamemd.exe`, so the probe verdict cannot be produced
from a different configuration.  Both tools also have an offline `--self-check`
(the same cases `verify_build.py` runs as its last check), so a change to their
parsing or platform-name derivation fails the automatic gate without a game.

The real test - launching the game with SyringeEx and the DLL installed - must be
done by a human.  See `docs/HookCatalogue.md` for what each hook does and
`docs/HostMatrix.md` for the host combinations.

## Installing

1. Install SyringeEx in the game directory (replacing the old `Syringe.exe`).
2. Build the DLL yourself (see [Building](#building) - no prebuilt binary is
   published) and copy `Release/VentureCore.dll` next to `gamemd.exe`.
3. Optionally copy `VentureCore.ini.example` to `VentureCore.ini` and edit it.
4. Start the game.  `<Platform>.log` appears next to `rules.ini` and records the
   startup sequence: process header, platform/version, git revision, YRpp pin, INI
   status, log level, hosts, lineage, feature switches, the `ini keys:` summary,
   registered commands and event types, then `startup complete`.

Upgrading from a 1.x build: 2.0 changes the feature API and the host model, but
the savegame frame, event protocol, command registry and hook table are
unchanged - a 1.x save keeps loading and its extension state is preserved.  The
`<Platform>.ini` keys stay backward compatible (an old file keeps working;
unknown keys are warnings only).  See `docs/Updating.md` §8 for the 1.x -> 2.0
migration checklist.

Upgrading from a 2.0 build to 2.1: recompile (the feature-API callbacks are
pinned `__cdecl`), update hook-aware tooling to the 21-record catalogue, and
review the INI diagnostics changes - the savegame frame/payload is unchanged, so
2.0 saves load under 2.1 and 2.1 saves load under 2.0 with extension state
preserved.  See `docs/Updating.md` §9 and `CHANGELOG.md`.

The base has no unload hook; every line is written immediately with a synchronous
`WriteFile` (no user-mode buffering), so a normal process exit does not lose
lines.  There is no `FlushFileBuffers` call: the data sits in the OS file cache,
which a normal exit flushes, and only a power loss / blue screen can drop it.

## Configuration

`VentureCore.ini` (next to `rules.ini`) has three sections the base itself
reads (a feature module may add its own sections):

* `[Platform]` - platform-wide options:
  * `LogLevel=error|warn|info|debug` (default `info`); the legacy
    `VerboseLogging=yes` is an alias for `debug`;
  * `DebugOutput=no|yes` (default `no`; a release build writes to the debugger
    only when enabled);
  * `LineagePolicy=refuse|warn` (default `refuse`: a second DLL of the same
    lineage is detected and the later one stays disabled; `warn` only logs);
  * `IniTakeover=yes|no` (default `yes`: hide platform-owned `rules(md).ini` keys
    from other platforms loaded next to us);
  * `IniWarnUnknownKeys=yes|no` (default `yes`: warn about unknown
    `[Platform]`/`[Groups]`/feature keys and unknown `[Features]` switches at
    startup; `no` downgrades them to Debug lines);
  * `DumpIniTemplate=yes|no` (default `no`, development only: write
    `<Platform>.ini.generated` next to the log from the key registry, for
    comparing it with `VentureCore.ini.example`).
* `[Groups]` - optional `yes|no` master switch per feature group (a group is
  declared by `FeatureDescriptor::group`; default `yes`).  A group switch
  disables every module of the group but does not replace the per-module switch.
* `[Features]` - **one switch per feature module**, keyed by the module's
  `FeatureDescriptor.iniKey`, value `yes`/`no`; features default to on unless the
  descriptor declares `defaultEnabled = false`.  The internal feature id is not
  the switch key, and the module's own keys are not `[Features]` entries (they
  live in the module's own section or in `rules(md).ini`, and the module
  declares/reads them itself - see `docs/Ini.md`).  A module that adds no keys -
  a pure vanilla behaviour change - still has its switch.  A feature that
  declares host requirements (`requiredHosts` all-of and/or `anyOfHosts` any-of,
  `include/platform/HostIds.h`) is disabled when the detected host set does not
  satisfy them; the startup log names the missing host(s).

Booleans accept `yes/no`, `true/false`, `on/off` and `1/0` (whole token,
case-insensitive).  Invalid values fall back to the declared default and are
reported.  See `VentureCore.ini.example` and `docs/Ini.md`.

## Repository layout

| Path | Contents |
| --- | --- |
| `include/platform/` | public source-level API: `Feature.h`, `HostIds.h`, `HostMarker.h`, `Lineage.h` |
| `src/Core/` | identity/version, log, INI + key registry, rules-INI takeover, host registry, lineage scan, feature registry, save trailer, startup |
| `src/Engine/` | engine ABI assertions and the base hooks (lifecycle, INI, savegame) |
| `src/Ext/` | extension storage (`AbstractExt`, `ExtHierarchy`, `ExtensionStore`, `ExtensionIndex`, savegame streams) |
| `src/Event/` | the platform event channel |
| `src/Command/` | player-command registry |
| `src/Features/Example/` | the two Example feature modules |
| `src/version.rc` | VERSIONINFO resource |
| `tests/` | engine-free unit tests and the store microbenchmark |
| `docs/` | the documentation set (see below) |
| `scripts/verify_build.py` | static verification of a built DLL |
| `scripts/verify_hook_windows.py` | offline hook-window validation against `gamemd.exe` (also run as `verify_build.py` check 10) |
| `scripts/linux/` | MSVC-under-Wine build, tests, benchmark, YRpp check/fetch, probes |
| `external/` | external dependencies; `YRpp/` is fetched locally and not committed |
| `VentureCore.sln`, `VentureCore.vcxproj`, `VentureCore.props` | Windows build |

## Documentation

| Document | What it covers |
| --- | --- |
| `docs/MakeYourOwnPlatform.md` | step-by-step: turn this base into your own platform |
| `docs/Renaming.md` | rename the platform (DLL/INI/log/version/savegame id) safely |
| `docs/EngineBindings.md` | how the base binds to gamemd / SyringeEx / YRpp; storage, INI, savegame, event, command, lineage and logging layers |
| `docs/HookCatalogue.md` | every installed hook: address, window size, purpose |
| `docs/HostMatrix.md` | optional hosts, detection, `requiredHosts`/`anyOfHosts` declarations, custom hosts, mixed-client constraints |
| `docs/SaveFormat.md` | the savegame frame: stream layout, payload, load sequence |
| `docs/Ini.md` | the 2.0 `<Platform>.ini` key registry (declaration/validation/unknown keys/groups/template dump), rules/art INI reads and the rules-INI takeover |
| `docs/EventChannel.md` | event type range, payload format, responders, mixed-client risk |
| `docs/Commands.md` | registering player commands and binding hotkeys |
| `docs/Lineage.md` | the lineage marker and the mutual-exclusion check |
| `docs/Logging.md` | log levels, debugger output gating, sampling, measured cost |
| `docs/Licensing.md` | MIT base, GPL-3.0 feature packs, the YRpp copyleft separation, derived-platform rules |
| `docs/Updating.md` | updating the YRpp pin, the platform and the version |
| `CHANGELOG.md` | release history |
| `NOTICE.md` | third-party components and their terms |

## Licensing

The base is **MIT** (`LICENSE.md`, `NOTICE.md`).  YRpp is not distributed: it has
no repository-level license, and the one file that carries a GPL-3.0-or-later
notice (`QueueClass.h`) is never instantiated - the base appends to the engine
event queue with its own code, so the built DLL compiles no third-party copyleft
implementation.  SyringeEx and the optional host platforms are not distributed
either.  Feature packs under the Venture umbrella are **GPL-3.0**; a
derived platform may pick its own license, but copying GPL-3.0 modules into it
makes the combined work GPL-3.0.

Two things this paragraph deliberately does **not** say, because they are not
true: that the DLL is "MIT code only", and that the YRpp parts of it are
licensed at all.  The MIT grant covers this repository's source; the inline
engine-call thunks the compiler emits from YRpp's headers are in the binary
under no grant, and there is no permission from YRpp's authors that the base
could pass on.  See the "What a built DLL actually contains" section of
`NOTICE.md`.  **No binaries are published**: the v2.0.0 and v2.1.0 attachments
were withdrawn on 2026-11-24 and v2.1.1 on 2026-11-28, and releases from now on
are source only - build from a tag.  Details: `docs/Licensing.md`.

## 中文简介

VentureCore 是一个 **MIT 授权**的“起始基座/模板”：复制仓库 → 改
`src/Core/PlatformConfig.h` 的平台名 → 在 `src/Features/` 下加自己的功能模块 →
编译成你自己的单一平台 DLL。不用改 Ares / Phobos / Kratos，也不用重写启动、日志、
INI、宿主检测、功能开关、扩展存储、存档、事件、命令这些基础设施。

当前 `v2.1.1` 是**空基座 + 两个示例模块**（示例只统计 `UnitClass` 创建/销毁、读一个
rules 键），本身不含玩法功能。硬依赖只有 `gamemd.exe` + SyringeEx；Ares / Phobos /
Kratos 只做检测和日志，派生平台可注册自己的私有宿主。许可：基座源码 MIT，产物中不含任何
第三方 copyleft 实现（`QueueClass.h` 带 GPL 声明但从不被实例化）——但**产物也不是“全
MIT”**：编译器会从 YRpp 其它头文件的内联跳板生成机器码，那部分没有任何许可，基座也无法
代 YRpp 授权。**本仓只发布源码，不附带任何 DLL/PDB**：`v2.0.0` / `v2.1.0` 的二进制
附件已于 2026-11-24 撤下，`v2.1.1` 于 2026-11-28 撤下；需要产物请按 tag 自行构建。
详见 `NOTICE.md` 的 "What a built DLL actually contains" 与 "Published
binaries"。各版本的具体变更见 `CHANGELOG.md`。

自动化检查：16 个引擎无关单测（1,353 checks）、13 项静态检查、两个 Wine 探针；
这些检查不能替代一次实机运行。

构建与自检：

```bash
scripts/linux/build_linux.sh Release --build-type RELEASE   # Wine 里的真 MSVC
VCS_GAMEMD_EXE=/path/to/gamemd.exe python3 scripts/verify_build.py --strict  # 静态自检（发布口径）
python3 scripts/linux/check_eol.py                         # 行尾检查
scripts/linux/load_probe.sh                                # Wine 下 LoadLibrary 探针
scripts/linux/run_tests.sh                                 # 单元测试（引擎无关）
scripts/linux/bench_store.sh                               # 扩展存储微基准
```

`verify_build.py` 的离线 hook 窗口校验需要钉版 `gamemd.exe`：不传
`VCS_GAMEMD_EXE`（或 `--gamemd`）时该项显式 SKIP，而不是 PASS。**发布验收必须加
`--strict`**：任何 SKIP 都算失败——没装 `external/YRpp` 时许可检查只能查源码、查不了
钉版树的 copyleft 文件集，这种“没跑成”的门禁不能当通过。
