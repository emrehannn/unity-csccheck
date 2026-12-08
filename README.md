# unity-csccheck

Offline, per-assembly C# compile check for Unity projects. **Never launches Unity, never
touches `Temp/UnityLockfile`**, and writes nothing into the project. It works while the Editor is
open, during Play mode, and alongside other agents writing files.

```
$ unity-csccheck ~/Projects/mygame
unity-csccheck 2.0.0  ·  /home/me/Projects/mygame
  unity   /home/me/Unity/Hub/Editor/6000.6.0f1/Editor
  csc     Roslyn of .NET SDK 8.0.318, analyzers: all
  scope   assets, editor — 7 of 52 assemblies, 255 sources

  OK    Game                     176 files   2.41s
  OK    Game.Editor               31 files   1.10s
  ...

  7 assemblies · 7 ok · 0 failed · 15 warnings · 3.2s
COMPILE: ok (editor) errors=0 warnings=15 3.2s
```

## Why

An open Unity Editor holds `Temp/UnityLockfile`, and *every* `-batchmode` run fails against
it: a hard lock, not a race. So you can't ask "does my C# compile?" at the moment you most
need to. This tool compiles each assembly with the Roslyn bundled in your Unity install,
against Unity's own reference assemblies, with Unity's own analyzers and source generators.

It checks **compilation only**. Asset import, prefab wiring and test runs still need the Editor.

## Install

Requires Python 3.8+ (standard library only) and a Unity install. Runs entirely offline.

```bash
git clone https://github.com/emrehannn/unity-csccheck ~/Projects/unity-csccheck
ln -s ~/Projects/unity-csccheck/unity-csccheck ~/.local/bin/unity-csccheck
```

## Usage

```bash
unity-csccheck /path/to/UnityProject       # every assembly with sources under Assets/
unity-csccheck                              # ... found by walking up from the cwd
unity-csccheck . -a Game                    # one assembly (repeatable)
unity-csccheck . Assets/Game/Foo.cs         # the assembly that owns this file
unity-csccheck . --player                   # runtime assemblies as a player build sees them
unity-csccheck . --extra /scratch/Tool.cs   # type-check a file that is not in the project
unity-csccheck . --warn 'Assets/Game/'      # also print warnings matching a regex
unity-csccheck . --all-warnings             # print every warning (default: count only)
unity-csccheck . --log /scratch/cs.log      # full output, every warning, to a file
unity-csccheck . --list                     # what would be compiled, and from where
unity-csccheck . --scope all                # include Library/PackageCache assemblies
unity-csccheck . --drop-ref Game=Unity.InputSystem  # as if that reference were removed from the .asmdef
unity-csccheck . --keep-out /scratch/dlls          # keep the compiled DLLs (e.g. for a Burst check)
unity-csccheck . -q                         # failures and summary only
UNITY_ROOT=/path/to/Editor unity-csccheck . # override the editor location
```

Every error is printed. The last line is always
`COMPILE: ok|errors (editor|player) errors=N warnings=M <seconds>s`.

**Exit codes:** `0` clean · `1` compile errors · `2` tool/setup problem.

### `--player`

Compiles the runtime assemblies (every assembly without `UNITY_EDITOR_ONLY_COMPILATION`) with
the `UNITY_EDITOR*` defines removed and every editor assembly (`UnityEditor*`, `*.Editor*`,
`*-Editor`) dropped from the references. That's how a player build sees them, so it catches
editor API used in runtime code without an `#if UNITY_EDITOR` guard. Unity itself only reports
those when a player build fails. Editor mode can't catch them, because Unity's generated csproj
for a runtime assembly references UnityEditor on purpose.

It also follows the active build target (read from the csproj defines: `UNITY_ANDROID`,
`UNITY_IOS`, `UNITY_STANDALONE_LINUX`, ...) the way a player build does, judging every
`.asmdef` in `Assets/`, `Packages/` and `Library/PackageCache/` by its `includePlatforms`,
`excludePlatforms` and `defineConstraints`:

- an assembly that is not in this player (an Editor-only one, or a stub such as Unity IAP's
  `Unity.Purchasing.SecurityStub`, which a mobile player does not get) is dropped from every
  reference set and is not compiled;
- an assembly that is in this player but not in the Editor (Unity IAP's
  `Unity.Purchasing.Security`, which excludes the Editor) has no DLL anywhere, so it is compiled
  from its sources first, with its own `.asmdef` references and `versionDefines`, and referenced
  by the assemblies that name it (or, when it is `autoReferenced`, by `Assembly-CSharp*`). Its
  row says `(player-only, built from source)`.

The run prints which target it used and what it built. With no build-target define in any
csproj, references stay the Editor's.

### `--extra FILE.cs`

Adds a file that is **not** in the project to one assembly, so scaffolds and helpers can be
type-checked before they are copied under `Assets/` (a `.cs` write there makes the open Editor
recompile). The host is the selected editor assembly (a runtime one with `--player`) that
depends on the most other selected assemblies; `--extra-into NAME` picks another. Warnings in
extra files are always printed.

## How it works

### The compiler

Unity 6 compiles with the Roslyn of its bundled .NET SDK:
`Data/DotNetSdk/sdk/<v>/Roslyn/bincore/csc.dll`, run by `Data/DotNetSdk/dotnet`. The tool
uses the newest one it finds there. The `csc.exe` under `MonoBleedingEdge` is a 2020 Roslyn
(3.7). It rejects C# 9 (`static` lambdas, for example) with errors Unity never shows, and is
only the fallback for editors without a .NET SDK. `CSCCHECK_CSC=/path/to/csc.dll` overrides.

### The csproj files are the reference model

Unity's generated `*.csproj` files record, per assembly, the exact references, defines,
`LangVersion`, unsafe flag and analyzers that Unity compiles with. The tool replays them:

| csproj element | used as |
|---|---|
| `<Compile Include>` | sources (merged with on-disk discovery, see below) |
| `<HintPath>` | direct assembly references |
| `<ProjectReference>` | resolved to `Library/ScriptAssemblies/<Name>.dll` |
| `<Analyzer Include>` | `-analyzer:`: Roslyn analyzers **and source generators** |
| `<DefineConstants>` `<LangVersion>` `<AllowUnsafeBlocks>` `<NoWarn>` | compiler flags |

`<ProjectReference>` resolution is required. On a DOTS project, Entities and similar packages
come in as `<ProjectReference>` to sibling `.csproj` files, **not** as `<HintPath>`. Miss them
and you get ~370 false errors.

Analyzers are required too. Entities reports real errors through them: a missing `partial`
on an `IJobEntity` (EA0007), or a blob struct copied by value instead of taken by `ref` (EA0001).
Plain `csc` accepts both, and Unity's compile rejects both. They also cost most of the time
on a DOTS project. `--no-analyzers` skips them and runs several times faster, but misses those
errors. csc's own `-skipanalyzers` still runs the generators, yet misses both errors above.

Generated sources stay in memory. The generators get no project path, so they write nothing
under `Temp/`.

### One flat reference set cannot serve a whole project

That's why the tool compiles per assembly rather than in one big `csc` call:

- A netstandard2.1 runtime assembly needs `Data/NetStandard/ref/2.1.0/netstandard.dll`.
  Without it, the **default interface members** that `Unity.Entities`' `ISystem` uses fail
  with **CS8702**.
- A net472 NUnit test assembly needs `UnityReferenceAssemblies/unity-4.8-api/mscorlib.dll`,
  and hits **CS0433** (`HashSet<T> exists in both System.Collections and netstandard`) the
  moment netstandard 2.1 is put in front of it.

Both happen in the same project. Unity already solved this per assembly; the csproj files
are that solution written down.

Compiling per assembly also catches **assembly-boundary violations**: code using a type from
an assembly its `.asmdef` does not reference.

### But the csproj files go stale

Unity regenerates them on import, which can't happen while the Editor is busy or closed,
and that is exactly when this tool is used. In one measured case, 42 of a project's 57
sources were missing from the csproj list. So the tool recomputes source membership from disk
using Unity's own rules:

1. The nearest ancestor directory holding an `.asmdef` wins. An `.asmref` joins the assembly
   it points at (GUID form resolved against `Library/PackageCache`).
2. Otherwise the file goes to `Assembly-CSharp`, or to `Assembly-CSharp-Editor` when any
   directory on its path is named `Editor`.
3. `Assets/Plugins`, `Assets/Standard Assets` and `Assets/Pro Standard Assets` are the legacy
   first-pass roots.
4. Directories that are hidden, end in `~`, or are named `cvs` are ignored.

A brand-new `.asmdef` with no csproj yet borrows `Assembly-CSharp`'s reference set, and the
report says so.

### Dependency order

Assemblies are compiled in dependency waves. A reference to
`Library/ScriptAssemblies/<X>.dll` is redirected to **this run's freshly built `X.dll`** when X
is also being compiled. Otherwise an assembly that depends on one you just edited would be
checked against Unity's last compile, which is the stale state this tool works around. If a
dependency fails, its dependents fall back to Unity's prebuilt DLL and the report says so.

## Suppressed diagnostics

Known noise is passed to `csc` as `-nowarn:`, which can only suppress **warnings**; the
compiler won't silence an error this way, so nothing here can hide a real failure.
`--no-suppress` turns it off.

| code | why |
|---|---|
| CS0169, CS0414, CS0649 | fields Unity assigns from the inspector; Roslyn sees them as unused |
| **CS0436** | *"type conflicts with the imported type … in Assembly-CSharp"*. Expected and unavoidable: the reference set includes `Library/ScriptAssemblies/*.dll`, which holds Unity's already-compiled copy of the very source being recompiled. Unity never hits this because it compiles a clean graph. Not a defect. |
| CS1701, CS1702 | assembly-version unification chatter |
| CS8632 | nullable annotations in a non-nullable context |

## Limitations (measured)

- **Requires `Library/ScriptAssemblies/` and the `*.csproj` files to exist**, so the project
  must have been opened in Unity at least once. Otherwise the tool exits 2 with a clear message.
  After a package or `.asmdef` change, those DLLs are stale until Unity has compiled once.
- **Package sources are not compiled** at the default scope: they are referenced as Unity's
  compiled DLLs. `--scope all` compiles them as well.
- Compiles with the defines Unity recorded for the editor; `--player` removes the editor ones
  and follows the Editor's active build target, but does not switch it (no `UNITY_ANDROID` ↔
  `UNITY_IOS`).

## Verified against (Unity 6000.6, Linux)

| project | editor | player | before v2 (`dotnet build` of generated csproj) |
|---|---|---|---|
| URP mobile game, 2 asmdefs, C# 9 | 3.2 s | 2.4 s | 13 s / 4 s |
| HDRP game, 7 assemblies | 6.0 s | 4.0 s | 14 s / 8 s |
| DOTS mobile game (Entities, 13 assemblies, 750-file main assembly) | 11.3 s | 8.3 s | 16 s / 8 s |

Every run reported the same errors as a full `dotnet build` of the same csproj files. The DOTS
project was also tested with known-bad files: a syntax error, a missing `partial` on an
`IJobEntity` (EA0007), a blob copy (EA0001), and an unguarded `UnityEditor` call under
`--player`. Each one is reported with its file and line, and the tool exits 1.
