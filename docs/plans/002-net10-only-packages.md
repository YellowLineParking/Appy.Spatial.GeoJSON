# net10.0 Only Packages

- **Status:** Complete
- **Branch:** `chore/net10-only`

## Summary

Ship the three packages for `net10.0` only: drop `net8.0` from the libraries and the tests, and stop
installing the .NET 8 runtime in CI. Dropping a target framework is breaking, so the release is
**3.0.0**. No public API change. Apps on `net8.0` or `net9.0` stay on 2.0.x.

## Decisions

| Decision | Context | Alternatives Considered |
|----------|---------|------------------------|
| Libraries and tests `net10.0` only (`<TargetFramework>`) | .NET 8 and .NET 9 left support in Nov 2026; `net8.0` and `net9.0` apps keep 2.0.1, which stays on nuget.org | Keep `net10.0;net8.0`: one more TFM to build and test for an unsupported runtime |
| Version **3.0.0** | Removing a TFM breaks `net8.0`/`net9.0` consumers on upgrade: major under SemVer | 2.1.0: hides the break |
| `MinVerMinimumMajorMinor` 3.0 (MSBuild and `build.cake`) | The master push after the merge publishes a preview; without it that is `2.0.2-preview`, carrying the break. Cake computes the package path, so both must agree | Skip it and accept one misleading preview |
| Package validation baseline stays **2.0.1**, PKV006 suppressed for `net8.0` only | 2.0.1 ships `lib/net10.0`, so ApiCompat still compares the `net10.0` API (CP0xxx). Only the dropped TFM is suppressed | Move the baseline to 3.0.0 now: not published yet. Drop validation: loses the API guard |
| CI: `setup-dotnet` from `global.json` only | No `net8.0` test run left to need the .NET 8 runtime; Cake, MinVer and gpr run on SDK 10 | Keep `8.0.x`: dead install |
| `PackageTags` `NET10` | Matches the targets | Keep `NET8`: misleading on nuget.org |
| No CHANGELOG file (maintainer decision) | The repo keeps none; `PackageReleaseNotes` points to GitHub releases. The README and the 3.0.0 release notes carry the break | Add a CHANGELOG for one entry |
| Tag `3.0.0` right after the merge (maintainer decision) | Publishes the stable release at once; listed as a post-merge step in the PR | Wait and ship previews first |

## Tasks

- [x] 1. `feat!: target net10.0 only`. In the three library csproj files and the test csproj,
  `<TargetFrameworks>net10.0;net8.0</TargetFrameworks>` becomes `<TargetFramework>net10.0</TargetFramework>`.
  `PackageTags` in `src/Directory.Build.props` becomes `NET10`.
  Test: after deleting `src/*/bin` and `src/*/obj`, `dotnet build` of each csproj builds `net10.0`
  only (no `bin/Release/net8.0`); `dotnet test src/Appy.Spatial.GeoJSON.Tests/Appy.Spatial.GeoJSON.Tests.csproj`
  reports 12/12 on `net10.0` (baseline: 12/12 on each of `net10.0` and `net8.0`).
- [x] 2. `build: suppress PKV006 for the dropped net8.0`. `dotnet pack` of each library fails with
  PKV006 for `net8.0` against 2.0.1 (red; Task 1 alone breaks pack, so this lands before any
  `dotnet cake` proof). Generate `src/*/CompatibilitySuppressions.xml` with
  `-p:ApiCompatGenerateSuppressionFile=true`; keep only the PKV006 `net8.0` entries.
  Test: pack is green with warnings as errors; no CP0xxx diagnostics; each nupkg holds
  `lib/net10.0/` only and one `net10.0` dependency group.
- [x] 3. `build: start versions at 3.0`. `MinVerMinimumMajorMinor` 3.0 in
  `src/Directory.Build.targets` and `.WithMinimumMajorMinor("3.0")` in `build.cake`.
  Test: `dotnet cake` logs `3.0.0-preview.0.N` (before: `2.0.2-preview.0.N`); the nupkg names match it.
- [x] 4. `ci: install the SDK from global.json only`. Remove `dotnet-version: 8.0.x` from the
  three `setup-dotnet` steps (`ci.yaml` x2, `publish.yaml`) and rename the step
  `Setup .NET SDK (global.json)`.
  Test: `git grep "8.0.x" .github` is empty; PR checks green on Windows, macOS and Linux.
- [x] 5. `docs: note net10.0 only for 3.0`. README "Supported frameworks": `net10.0` only from 3.0;
  `net8.0`/`net9.0` apps stay on 2.0.1, .NET Framework on 1.4.x. AGENTS.md: tests run on `net10.0`.
  `docs/Architecture.md`: plan row to Complete.
  Test: `git grep -n "net8" README.md AGENTS.md` shows only the stay-on-2.0.1 note; links resolve.

## Expected Behavior

- `net10.0` (and later) apps upgrade to 3.0.0 with no code change.
- `net8.0`/`net9.0` apps that upgrade get NU1202 at restore; they stay on 2.0.1.
- An accidental public API break still fails pack (CP0xxx against 2.0.1 `net10.0`).

## Risks

- `functions.cake` reads `<TargetFramework>` as well as `<TargetFrameworks>`, so `config.yml`
  projects still load; the Task 3 `dotnet cake` run proves it.
- A consumer that pins 3.0.0 while still on `net8.0`/`net9.0` fails restore (NU1202), not at run
  time: visible, and fixed by staying on 2.0.1.

## Verification

- [x] `dotnet cake` (Default target) green locally, warnings as errors, 12/12 tests on `net10.0`.
- [x] Nuspecs: only a `net10.0` group; Newtonsoft depends on `Newtonsoft.Json` >= 13.0.4.
- [x] Package validation passes with only PKV006 (`net8.0`) suppressed.
- [ ] PR CI green on all three OS jobs.
- [ ] Done when merged and nuget.org lists 3.0.0 for the three packages.

## Release

Maintainers rebase-merge the PR; the master push publishes `3.0.0-preview.0.N`. Right after the merge,
tagging `3.0.0` on master publishes the release; its GitHub release notes state that `net8.0`/`net9.0` users stay on
2.0.1. Then `docs(readme): change packages version to 3.0.0` (badges), move
`PackageValidationBaselineVersion` to 3.0.0 and delete the `CompatibilitySuppressions.xml` files.

Done: README badges read the latest version from nuget.org, the baseline is 3.0.0 and the suppression files are gone.

## Key Files

```
src/*/*.csproj                       # target framework
src/Directory.Build.props            # PackageTags
src/Directory.Build.targets          # package validation baseline, MinVer minimum
src/*/CompatibilitySuppressions.xml  # PKV006 for net8.0 (new)
build.cake                           # MinVer minimum
.github/workflows/ci.yaml            # setup-dotnet
.github/workflows/publish.yaml       # setup-dotnet
README.md, AGENTS.md, docs/Architecture.md
```
