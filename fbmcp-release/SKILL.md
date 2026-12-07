---
name: fbmcp-release
description: Release fbmcp (fbme, fbmp, fbmdr, fbmcp-w, fbmcp-ai, fbmcp-c, daph, fbmcp-l, fbmcp-docker). Use when asked to release, tag, publish or retry a release of any fbmcp repository or of the whole solution, when a release or CI run fails, or when changing a release.yml/ci.yml, release names, version sources, license secrets or repository settings.
---

# Releasing fbmcp

Every fbmcp repository releases the same way. This skill describes that convention, how
fbmcp-docker turns the component releases into one release of the whole solution, how to run a
release, and the known pitfalls.

The repositories live in the GitHub organization `fbmcp` (`fbmcp/<repo>`), checked out side by side
under `~/Documents/GitHub/`. fbmcp-docker's files are in `fbmcp-docker/fbmcp-docker/`.

## 1. The rule

- A release starts only when a tag `vX.Y.Z` is pushed. Branch pushes and pull requests run nothing.
- The tag must equal the project version. If it does not, nothing is built.
- Every test runs first. A release is created only when all of them pass.
- The release is a GitHub release with every package attached, and one checksum file.
- Ask the user before every commit, push, tag push and tag move. One approval covers only what it names.

## 2. The workflows

Each repository has the same two files in `.github/workflows/`:

| File | Starts on | What it does |
|---|---|---|
| `release.yml` | a pushed tag `vX.Y.Z` | Three jobs: `version`, `ci`, `publish`. |
| `ci.yml` | only when `release.yml` calls it | Builds and tests everything, then uploads the packages as `dist-*` artifacts. |

The three jobs of `release.yml`:

1. `version` checks that the tag equals the project version.
2. `ci` runs `ci.yml` with the version, so the packages carry it in their names.
3. `publish` downloads every `dist-*` artifact, checks the names, writes the checksums, and creates the release.

Where each repository keeps its version:

| Repository | Version source |
|---|---|
| fbme, fbmp, fbmdr | `project(... VERSION X.Y.Z)` in `CMakeLists.txt` |
| fbmcp-c, fbmcp-w, fbmcp-l | `<Version>` in `Directory.Build.props` |
| fbmcp-ai | `<Version>` in every `mcp/*/Directory.Build.props` and `assist/*/Directory.Build.props` (all must be equal), plus the version fallbacks in code and the agent-install docs |
| daph | `version` in `package.json` and `package-lock.json` |
| fbmcp-docker | `version` in `components.json` |

## 3. Names

Every file in a release follows one pattern. `X.Y.Z` is the version without the `v`.

| Kind | Name | Example |
|---|---|---|
| A package for one platform | `<component>-X.Y.Z-<platform>.tar.gz` (`.zip` for Windows) | `fbme-2.0.0-linux-arm64.tar.gz` |
| A file for every platform | `<component>-X.Y.Z-<name>.<ext>` | `fbmcp-c-2.0.0-operator.openapi.json` |
| The checksums | `<repository>-X.Y.Z-SHA256SUMS.txt` | `fbmcp-c-2.0.0-SHA256SUMS.txt` |

`<platform>` is always one of these:

| Platform | Meaning | .NET runtime id |
|---|---|---|
| `linux-x64` | Linux, x86-64 | `linux-x64` |
| `linux-arm64` | Linux, ARM64 | `linux-arm64` |
| `macos-arm64` | macOS, Apple Silicon | `osx-arm64` |
| `windows-x64` | Windows, x86-64 | `win-x64` |

`macos-x64` (`osx-x64`) is a reserved name. No repository ships it: Intel macOS runners are too slow.

Each archive holds one folder with the same name as the archive, for example
`fbme-2.0.0-linux-arm64/`. The `publish` job refuses any file whose name does not contain `-X.Y.Z-`.

## 4. What each repository releases

| Repository | Files | Platforms |
|---|---|---|
| fbme | `fbme-X.Y.Z-<platform>` (static and shared library, headers, CMake package) | linux-x64, linux-arm64, macos-arm64, windows-x64 |
| fbmp | `fbmp-X.Y.Z-<platform>` (same, PCRE2 linked in) | linux-x64, linux-arm64, macos-arm64, windows-x64 |
| fbmdr | `fbmdr-X.Y.Z-<platform>` (libraries, headers, `fbmdr-cli`) | linux-x64, linux-arm64, macos-arm64, windows-x64 |
| fbmcp-w | `fbmcp-w-X.Y.Z-<platform>` (NativeAOT `fbmcp` with the three libraries, schemas, examples) | linux-x64, linux-arm64, macos-arm64, windows-x64 |
| fbmcp-c | `fbmcp-c-X.Y.Z-<platform>` (self-contained API); `fbmcp-c-X.Y.Z-{operator,agent,ingest}.openapi.json` | linux-x64, linux-arm64, windows-x64 |
| daph | `daph-X.Y.Z-web.tar.gz` (the built portal, for any web server) | any |
| fbmcp-ai | `fbmcp-query-…`, `fbmcp-assist-…`, `fbme-mcp-…`, `fbmp-mcp-…`, `fbmdr-mcp-…`, `fbmcp-w-mcp-X.Y.Z-<platform>` (self-contained) | linux-x64, linux-arm64, macos-arm64, windows-x64 |
| fbmcp-l | `fbmcp-l-X.Y.Z-<platform>` (the license CLI, with the public key material) | linux-x64, linux-arm64, macos-arm64, windows-x64 |
| fbmcp-docker | see section 5 | linux-x64, linux-arm64 |

No build trusts fbmcp-l's test keys, tests included. Tests that need a usable license read real ones
from GitHub secrets. fbmcp-l issues them (customer "fbmcp CI", `fbmcp-l/<product>/issued/fbmcp-ci.lic`).

| Secret | Repositories |
|---|---|
| `FBME_LICENSE` | fbme, fbmcp-w, fbmcp-c, fbmcp-ai |
| `FBMP_LICENSE` | fbmp, fbmcp-w, fbmcp-c, fbmcp-ai |
| `FBMDR_LICENSE` | fbmdr, fbmcp-w, fbmcp-c, fbmcp-ai |
| `FBMCP_W_LICENSE` | fbmcp-w, fbmcp-c, fbmcp-ai |
| `FBMCP_C_LICENSE`, `DAPH_LICENSE` | fbmcp-c |

The workflows are the source of truth. In each repository, `git grep -n "secrets\..*_LICENSE" -- .github`
lists what it reads, and `gh secret list --repo fbmcp/<repo>` (names only) shows what is set.

### A new major version

Every license has `max_major`. A new major version (for example 2.x to 3.0.0) makes every existing
license fail with UnsupportedVersion. Before such a release:

1. Set `currentMajor` in every `fbmcp-l/<product>/module.json`. `issue` and `verify` use it as their
   default, and so does the fbmcp-docker `bundle` job. Release fbmcp-l before fbmcp-docker.
2. Back up `fbmcp-l/<product>/issued/`. Then reissue `fbmcp-ci.lic`, `demo.lic` and `expired.lic` with the
   same kid, customer and dates and the new `--max-major`. For `expired.lic` use
   `--nbf 2026-01-01 --expires 2026-01-31`. UnsupportedVersion is checked before Expired, so old expired
   licenses break the tests.
3. Copy the new `expired.lic` over the committed fixtures: fbme, fbmp and fbmdr `testdata/license/`,
   fbmcp-w `tests/TestVectors/`, fbmcp-c `tests/TestData/licenses/`. Copy the demo licenses into
   `fbmcp-docker/fbmcp-docker/licenses/`.
4. Update every secret in the table above. A higher `max_major` still works on older builds, so this can
   happen before the release.

The major version is hard-coded in four places: `kVersionMajor` (fbme `include/fbme/fbme.h`, fbmp
`include/fbmp/fbmp.h`), `FBMDR_VERSION_MAJOR` (fbmdr `include/fbmdr.h`) and `DAPH_MAJOR` (daph
`src/app/license/license.service.ts`). The .NET products read it from `<Version>`.

Private keys (`fbmcp-l/*/keys/private/`) and issued licenses (`fbmcp-l/*/issued/`) are gitignored.
Never commit, print or bundle them. Pass a license to a local build through an environment variable
read from the file (`FBME_LICENSE="$(cat …/fbmcp-ci.lic)"`), never by echoing its value.

## 5. The solution release (fbmcp-docker)

`components.json` names the release tag of every repository that makes up one fbmcp version.
The fbmcp-docker release builds from exactly those tags and holds:

| File | What it is |
|---|---|
| `fbmcp-docker-X.Y.Z-compose.tar.gz` | The bundle: `docker-compose.yml` that runs the release images, `.env.example`, `README.md` (install guide), `CONFIGURATION.md`, the Keycloak realm and sign-in theme, `licenses/` with demo licenses for all six products (customer "Demo", issued by the release, valid 90 days), and empty `brand/` and `input/` folders. |
| `fbmcp-docker-images-X.Y.Z-linux-x64.tar.gz`, `…-linux-arm64.tar.gz` | Every image of the stack (the six fbmcp images, PostgreSQL, Keycloak), for installs without registry access: `docker load -i <file>`. |
| `fbmcp-docker-X.Y.Z-configuration.md` | Every setting of every component (`CONFIGURATION.md`). |
| Every file of every component release | Copied from the releases named in `components.json`, so this one release is the full download. |
| `fbmcp-docker-X.Y.Z-SHA256SUMS.txt` | The checksums of all of the above. |

The images are also pushed to the registry in `components.json` (`ghcr.io/fbmcp`), one tag `X.Y.Z` per
image for `linux/amd64` and `linux/arm64`: `fbmcp-c`, `daph`, `fbmcp-query`, `fbmcp-admin`, `fbmcp-assist`, `fbmcp-w`. fbmcp-c's image carries fbmcp-w for the workflow sandbox (build context `fbmcp_w` in `docker-compose.yml`).

The bundle's demo licenses expire 90 days after the release. Release fbmcp-docker again (a patch
version is enough) before they run out.

## 6. How to release

1. Release the libraries first, then what is built on them. Each step needs the tags of the step before:
   1. fbme, fbmp, fbmdr
   2. fbmcp-w (pins fbme, fbmp, fbmdr in `.github/dependencies.env`)
   3. fbmcp-ai (pins fbme, fbmp, fbmdr, fbmcp-w in `.github/dependencies.env`), fbmcp-c (pins fbmcp-w in
      `.github/dependencies.env`: its sandbox tests and packages download that fbmcp-w release), daph, fbmcp-l
   4. fbmcp-docker
2. In each repository: set the version (section 2), update `.github/dependencies.env` if it has one, commit, then
   `git tag vX.Y.Z && git push origin vX.Y.Z`.
3. In fbmcp-docker: set `version` and the component tags in `components.json`, commit, tag and push.

Before tagging, check what CI checks, so a release does not fail on it:

- Style: `cmake --build --preset release --target format-check` (fbme, fbmp, fbmdr). CI installs
  Homebrew `llvm`, which can be a newer clang-format than the local one. In fbmp, configure a separate build
  folder with `-DFBMP_BUILD_FBME_BRIDGE=OFF`: with `../fbme` next to it, fbmp also runs fbme's checks, which CI
  never does. Delete that folder afterwards so `git add -A` does not pick it up.
- Windows is only tested in CI. Code that builds paths, reads file names or watches files growing needs a
  Windows thought before tagging (see "Windows" in section 7).
- .NET builds treat analyzer warnings as errors. Build in Release before tagging.
- A dependent repository's CI checks out its siblings at the tags in `.github/dependencies.env`. To
  reproduce that locally, clone the siblings at those tags into a scratch folder, not over the working copies.

### Watching a release

- `gh run list --repo fbmcp/<repo> --workflow release.yml --limit 1` finds the run;
  `gh run view <id> --repo fbmcp/<repo>` shows its jobs.
- `gh run view --log` works only after the whole run has finished. When one job has failed and the
  run would otherwise keep going for a long time, `gh run cancel <id>` ends it so the logs can be read
  (ask the user first). Then save one job's log to a file: `gh run view --repo fbmcp/<repo> --job <job id>
  --log > job.log`. Piping it straight into `grep` can cut the stream.
- Each fix to a repository whose release failed means another tag move, and the Windows jobs only run on
  a tag. Look for Windows-only code (section 7) before the first tag, so the number of tag moves stays small.
- A test job that fails on every platform at once right after a license change usually means a secret
  still holds the old license. `gh secret list --repo fbmcp/<repo>` shows when each was last set.
- `gh release view vX.Y.Z --repo fbmcp/<repo>` confirms the release and its assets.

### Retrying a failed release

- A failed release leaves no release behind. Fix the cause, commit, then move the tag to the fixed
  commit: `git tag -f vX.Y.Z && git push -f origin vX.Y.Z`. The user approves each tag move.
- A release that already published cannot be redone that way (`gh release create` fails because
  the release exists). Release the next patch version instead, and point `components.json` and the dependants' `.github/dependencies.env` at it.
- GitHub often cancels macOS arm64 jobs with "The job was not acquired by Runner of type hosted even
  after multiple attempts". That is runner capacity, not the code. Re-run only the failed jobs:
  `gh run rerun <id> --repo fbmcp/<repo> --failed`. No tag move is needed.
- fbmcp-docker failing to read fbmcp-l (403 "Write access to repository not granted", or "not found")
  means `FBMCP_REPOS_TOKEN` is wrong: see section 8. After the user fixes the secret, re-run the failed jobs.

## 7. Known pitfalls

Each of these breaks a release. The fixes are in place: keep them when changing the affected files.

### Windows

- `ilammy/msvc-dev-cmd` sets `Platform=x64`. `dotnet` then builds for a platform the projects do not
  define. Clear it on every dotnet step with `env: Platform: ""`.
- Never name an environment variable `PLATFORM` in a workflow. MSBuild turns environment variables
  into properties and ignores case, so it becomes `Platform`. fbmcp-ai uses `TARGET_PLATFORM`.
- `ilammy/msvc-dev-cmd` also sets `VCPKG_ROOT` to Visual Studio's own vcpkg, which has none of the
  installed packages. Every `build-native.ps1` picks the vcpkg that has the triplet installed:

  ```powershell
  $triplet = 'x64-windows-static-md'
  $roots = @($env:VCPKG_ROOT, $env:VCPKG_INSTALLATION_ROOT) | Where-Object { $_ }
  $vcpkg = $roots | Where-Object { Test-Path (Join-Path $_ "installed\$triplet") } | Select-Object -First 1
  if (-not $vcpkg) { $vcpkg = $roots | Select-Object -First 1 }
  ```

- fbme reports archive paths with `/` on every platform. Convert them to the local separator
  (`ArchivePath.Local` in fbmcp-w, `Local()` in fbme-mcp) before comparing them with
  `Path.GetFullPath` results.
- MSBuild's `%(RecursiveDir)` ends in `\` on Windows. Code that finds an embedded resource by name
  must accept either separator.
- Reading a file that another writer holds open needs `FileShare.ReadWrite | FileShare.Delete`.
- A folder listing's file size (`FileInfo` from `EnumerateFiles`) is the directory entry's, which NTFS
  updates only when the writer closes the file. To watch a file grow, open it and use
  `RandomAccess.GetLength` (fbmcp-c `SandboxService.OpenFileLength`).
- `Path.GetFileName` reads `a:` as a drive on Windows and drops it. To take the name after the last
  folder, split on `/` and `\` yourself.
- `Path.Combine` joins with `\` on Windows. Tests must build expected paths with `Path.Combine` too, and
  paths shown to users (fbmcp-w's sandbox result) are turned into `/` on purpose.
- Every Windows job must pass. fbmcp-w's Windows job once had `continue-on-error`, so v3.0.0 shipped
  without `fbmcp-w-3.0.0-windows-x64.zip` and fbmcp-c, which downloads it, could not release. Never add
  `continue-on-error` to a job that produces a package.
- git checks files out with CRLF line endings on Windows. Tests that compare text from files must
  normalize line endings (`ReplaceLineEndings("\n")`).
- `windows.h` (pulled in by curl's headers, too) defines `min` and `max` macros. The C++ projects
  define `NOMINMAX` for all of Windows in CMake (`if(WIN32) add_compile_definitions(NOMINMAX)`).
- MSVC cannot stringize a raw string literal that contains `\"` inside a macro argument. Use a
  normal string literal there.
- `setenv` is POSIX only. Use `_putenv_s` on Windows.
- PowerShell `Set-Content` bound license text as a path. Write files with `[IO.File]::WriteAllText`.

### macOS

- Floating-point `std::to_chars` needs macOS 13.3 or newer. fbmdr targets macOS 14.0.
- `macos-x64` is not built: Intel macOS runners are too slow.
- macOS arm64 runners are short of capacity (see "Retrying a failed release"). Jobs that do not need
  macOS run on Linux: the fbme and fbmp fuzz jobs run on `ubuntu-24.04` with `clang-18` and
  `libclang-rt-18-dev`.

### Sanitizers and tests

- glibc marks the pointer arguments of `memchr`, `memcmp` and friends as never null, so UBSan on
  Linux reports an empty buffer's null `data()` passed to them. macOS does not. Skip the call when
  the size is 0.
- libdeflate picks its CPU-specific code lazily on first use, which races under TSAN. fbme makes the
  first call once, through a function-local static (`src/codecs/libdeflate_once.h`).
- glibc's `mktime` (tzset) races under TSAN. fbme serializes the calls with a mutex.
- Tests that measure CPU time must not run next to other tests. They run in a second
  `gtest_discover_tests` with `TEST_FILTER` and `RUN_SERIAL TRUE`.
- The fuzzers and many tests need the product license: without `FBME_LICENSE`/`FBMP_LICENSE` set,
  `Session::Create` fails and the fuzzer aborts at once.

### .NET and workflows

- Analyzer CA2026 rejects `JsonDocument.Parse(...).RootElement` (the document is never disposed).
  Use `JsonElement.Parse`. CI's newer SDK can report it where a local Release build does not, so search
  for the pattern (`git grep -n "JsonDocument.Parse(.*).RootElement"`) before tagging.
- A published release with a missing package needs the next patch version, not a tag move. Check the
  asset list after each release (`gh release view`): every platform in section 4 must be there.
- A stray `\ ` at the end of a line in a workflow `run:` block breaks the command. Read the whole
  step after editing one.
- A `.gitignore` with `bin/` does not match a folder literally named `bin\Debug` created by a Windows
  path written on Unix. fbmcp-c ignores `bin\\*` and `obj\\*` as well.

## 8. Repository settings

- `FBMCP_REPOS_TOKEN` (secret, in fbmcp-w, fbmcp-ai and fbmcp-docker): a token that can read the other
  fbmcp repositories and their releases, which the workflows' own `GITHUB_TOKEN` cannot read. Make it a
  fine-grained personal access token whose resource owner is the `fbmcp` organization (not a user),
  with Repository permissions > Contents: Read-only on the repositories it must read (fbmcp-l at least).
  Check the secret's name exactly (`gh secret list --repo fbmcp/<repo>`); a misspelled name silently
  leaves the real one empty.
- The `release` environment (in fbmcp-docker) holds the private signing keys the release uses to issue
  the bundle's demo licenses: `FBMCP_C_SIGNING_KEY`, `DAPH_SIGNING_KEY`, `FBMCP_W_SIGNING_KEY`,
  `FBME_SIGNING_KEY`, `FBMP_SIGNING_KEY` and `FBMDR_SIGNING_KEY`. Each one is the whole content of
  `fbmcp-l/<product>/keys/private/<kid>.key.json`. Only the `bundle` job of `ci.yml` can read them.
  Limit the environment to tags `v*` (Settings > Environments > release > Deployment branches and tags),
  and when the keys rotate, update the secrets and release fbmcp-l with the new public keys first: the
  release checks each demo license against the public keys of the fbmcp-l tag in `components.json`.
  Anyone who can change fbmcp-docker's workflows and push a `v*` tag can read these keys, so give write
  access to fbmcp-docker only to people you would trust with them.
- fbmcp-docker pushes to `ghcr.io/fbmcp` with its own `GITHUB_TOKEN`. The organization must allow it to
  create packages. How to pull them: the `fbmcp-deploy` skill.
- Secrets are set by the user (`gh secret set <NAME> --repo fbmcp/<repo>`). Never ask for, read or
  print a secret's value.
