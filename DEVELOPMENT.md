# Developing registries-conf

This covers building, testing and maintaining the tool. For what it does and
how to use it, see the [README](README.md).

## Layout

| Path | Contents |
| --- | --- |
| `cmd/registries-conf/main.go` | Subcommand dispatch, shared flags, `--format` handling |
| `cmd/registries-conf/resolve.go` | `resolve`: candidates and their ordered pull sources |
| `cmd/registries-conf/shortname.go` | Short-name expansion, ported from `pkg/shortnames` (see [below](#why-short-name-expansion-is-ported)) |
| `cmd/registries-conf/config.go` | `config` and `check` |
| `cmd/registries-conf/version.go` | `version` / `--version`, from link-time values and Go build info |
| `cmd/registries-conf/testdata/` | Example `registries.conf` and drop-in used by the tests and `nix flake check` |
| `package.nix` | The `buildGoModule` derivation, including `vendorHash` |
| `flake.nix`, `flake.lock` | Package, overlay, app, dev shell and checks; pins nixpkgs, and therefore the Go toolchain |
| `scripts/release-build.sh` | Builds the release binaries and `SHA256SUMS`; used by the release workflow and for reproducing a release |
| `.github/workflows/` | `ci.yml` (pull requests, `main`, and called by releases) and `release.yml` |

## Development environment

```sh
nix develop
```

This gives you Go, `gopls`, `govulncheck` and `nix-update`. It also sets
`CGO_ENABLED=0`, so local builds match the Nix package. Without Nix, use Go
1.26 or newer and export `CGO_ENABLED=0` yourself; otherwise Go looks for a C
compiler.

## Building

```sh
nix build                          # runs the Go tests, then ./result/bin/registries-conf
nix run . -- resolve nginx         # build and run in one step
go build -trimpath -ldflags="-s -w" ./cmd/registries-conf   # plain Go, same flags as the package
```

The binary is static, so cross-compiling with plain Go works directly:

```sh
GOOS=linux GOARCH=arm64 go build -trimpath -ldflags="-s -w" ./cmd/registries-conf
```

The flake defines packages for x86_64 and aarch64 Linux and for aarch64 macOS.
Building a platform other than your own with
`nix build .#packages.<system>.default` needs a builder for that platform; the
flake does not set up Nix cross-compilation.

Intel macOS (x86_64-darwin) is not in the flake: nixpkgs dropped it in 26.11,
so with the flake's `nixos-unstable` input its packages fail to evaluate. On an
Intel Mac, either use the overlay with nixpkgs 26.05 (the overlay builds with
the caller's nixpkgs), or build with plain Go: `go install`, or cross-compile
from another machine with `GOOS=darwin GOARCH=amd64` as above.

## Testing

```sh
go test ./...       # unit tests, including the parity test against upstream
nix flake check     # the above in the Nix sandbox, plus the example-config and version checks
```

Tests use their own `short-name-aliases.conf` in a temporary directory (see
`TestMain`). That keeps a developer's real recorded aliases out of the results,
and keeps the tests working in the Nix sandbox, where `$HOME` is not writable.

### Continuous integration

`.github/workflows/ci.yml` runs on every pull request and every push to `main`,
with two jobs:

| Job | Runs on | What it covers |
| --- | --- | --- |
| `nix` | x86_64 and aarch64 Linux, aarch64 macOS: every system the flake declares | `nix flake check`, then `nix run . -- version`. This is what Nix users get, including a correct `vendorHash`. |
| `go` | the minimum Go in `go.mod`, and the current stable Go | `gofmt`, `go mod tidy -diff`, `go vet`, `go test`, `go build`. This is what `go install` users get, on Go versions the Nix build doesn't use. |

To reproduce the `go` job locally with a specific Go, let the toolchain download
it:

```sh
nix develop -c env GOTOOLCHAIN=go1.26.0 go test ./...
```

The `go.mod` minimum is Go 1.26.0: the oldest supported Go release, and the
one nixpkgs' `buildGoModule` uses by default. The minimum job installs exactly
that version, so it catches code that needs a newer Go. Raise the minimum
when nixpkgs' default Go moves on, or when a dependency requires it (`go get`
raises it automatically in that case). The job reads `go.mod`, so it follows
without a workflow change.

The actions are pinned to full commit SHAs, with the version in a comment.
To update one, look up the new tag's commit (`git ls-remote
https://github.com/actions/checkout refs/tags/v7.0.1`) and replace both.

Runner images are pinned too (`ubuntu-26.04`, `ubuntu-26.04-arm`, `macos-26`)
rather than `-latest`, so an OS upgrade happens here, as a reviewed change.
Check the workflow with `nix run nixpkgs#actionlint`. Its built-in label list
predates Ubuntu 26.04, so `.github/actionlint.yaml` declares those labels.

## Updating Go dependencies

Our one direct dependency is `go.podman.io/image/v5`; everything else comes in
through it.

```sh
nix develop

# 1. Bump. Usually just containers/image:
go get go.podman.io/image/v5@latest
#    or every module we compile against, to its latest minor/patch:
#    go get -u ./...
go mod tidy

# 2. Test.
go test ./...

# 3. Refresh vendorHash in package.nix.
nix-update --flake --version=skip default

# 4. Check everything in the sandbox.
nix flake check
```

Commit `go.mod`, `go.sum` and `package.nix` together.

`nix-update` replaces a stale `vendorHash` string but not the `lib.fakeHash`
placeholder. Without `nix-update`, set `vendorHash = lib.fakeHash;`, run
`nix build`, and copy the hash from the `got:` line of the error. Either way, a
wrong hash can't slip through: `nix build` fails with a hash mismatch.

If `nix-update` fails with `opening file "/nix/store/…-source": No such file or
directory`, `nix flake metadata` reported a source path that was never copied
into the store (seen with Nix 2.35). Copy it in first, then retry:

```sh
nix flake archive
nix-update --flake --version=skip default
```

To see what is out of date, limited to the modules that are actually compiled
in (a newer version is shown in brackets, e.g. `v1.9.4 [v1.10.2]`):

```sh
go list -deps -f '{{with .Module}}{{.Path}}{{end}}' ./cmd/registries-conf | sort -u \
  | xargs go list -m -u
```

`go list -m -u all` lists far more, because it includes modules containers/image
declares for features we never compile, such as signing, OpenTelemetry and
sqlite.

### The Go toolchain comes from nixpkgs

`go get` updates libraries. The compiler and standard library come from
nixpkgs, pinned in `flake.lock`:

```sh
nix flake update
nix flake check
```

- Run this periodically. Security fixes in the standard library (for example
  `crypto/tls`) arrive this way, not through `go.mod`.
- A containers/image release can require a newer Go, and `go get` raises the
  `go` line in `go.mod` to match. If that goes above the Go in the locked
  nixpkgs, `nix build` fails. Update `flake.lock` first.

### Vulnerability scanning

```sh
govulncheck ./...
```

It reports separately whether our code can reach a vulnerability, or only
imports or requires an affected package. Only the first category needs urgent
action. Standard-library findings are fixed by updating `flake.lock` once
nixpkgs ships the patched Go.

## What to check when bumping containers/image

Most of the tool uses containers/image's stable API. In these three places we
rely on more than that; each is guarded so that an upstream change fails a test
or the build instead of changing behavior silently.

| What | Where | Guarded by |
| --- | --- | --- |
| Short-name expansion ported from `pkg/shortnames` | `shortname.go` | `TestExpandShortNameMatchesUpstream` compares candidates, descriptions and error text with upstream |
| Parsing the `%q`-formatted string from `ConfigurationSourceDescription` | `configSources` in `config.go` | `TestConfigJSON` and `TestParseQuotedList`; an unrecognized format is an error, not a guess |
| `GetRegistries`, deprecated upstream | `loadConfig` in `config.go` | Fails to compile if removed. It is still the only way to list every `[[registry]]` table. |

If the parity test fails, upstream changed how short names resolve. Port the
change into `shortname.go`; don't loosen the test.

Also skim the release notes for `pkg/sysregistriesv2`, for example new
`registries.conf` keys that `config` should report.

### Binary size

The binary is about 3.7 MiB. A dependency that starts using `text/template` (or
`reflect`'s `Method`/`MethodByName`) forces the linker to keep every exported
method and adds about 1.6 MiB. After a bump:

```sh
nix build && ls -l result/bin/registries-conf
go list -deps ./cmd/registries-conf | grep -E 'text/template|promptui'   # expect no output
```

## Versions and releasing

`registries-conf version` (or `--version`) reports the tool's version and git
revision, the Go version, and the versions of `go.podman.io/image/v5` and
`go.podman.io/storage` that were compiled in. `--json` gives the same as JSON.
The dependency versions always come from Go's build info. The tool's own
version comes from different places depending on how it was built:

| Build | Version | Revision |
| --- | --- | --- |
| `nix build` / `nix run` | `version` in `package.nix`, passed with `-X main.version` | the flake's `self.rev`, or `self.dirtyRev` with uncommitted changes (shown as "modified") |
| `go install …@vX.Y.Z` | the git tag | none: Go records no VCS data for `go install` from the module proxy |
| `go build` in a checkout | a pseudo-version, e.g. `v0.0.0-20261019165301-5899c6fd28ee+dirty` | `vcs.revision` and `vcs.modified` |
| release binaries | `version` in `package.nix`, passed to `scripts/release-build.sh` by the release workflow | the release commit |

Nix builds need the `-X` flags because the sandbox has no `.git` and Go sees the
module as `(devel)`. The `version` flake check makes sure the reported version
matches `package.nix`.

### Releasing

A release is a GitHub release with binaries for linux/amd64, linux/arm64,
darwin/amd64 and darwin/arm64 (fully static on Linux), a `SHA256SUMS` file, and
a build provenance attestation. Its git tag `vX.Y.Z` also makes the version
available to `go install`.

**A version can only be released once.** As soon as anyone fetches `@vX.Y.Z`
(or `@latest`), the Go module proxy caches the tag's content and the checksum
database records it permanently, so a tag can't be moved or recreated later.
The release workflow therefore creates the tag last, after everything else has
passed:

1. **Bump `version` in `package.nix`** (e.g. `0.2.0`) in a normal PR, and merge
   it.
2. **Run the Release workflow on `main`** (Actions → Release → Run workflow).
   It takes no inputs; the version comes from `package.nix`. In order, it:
   1. checks it is running on `main`, that the version is `X.Y.Z`, and that
      `vX.Y.Z` doesn't exist yet;
   2. runs the full CI workflow on that exact commit;
   3. builds the binaries with `scripts/release-build.sh` and attests them;
   4. runs each binary on its own platform (including Intel and Apple Silicon
      macOS, since those are cross-compiled from Linux);
   5. uploads everything to a draft release, then publishes it. Publishing
      creates the tag on the tested commit.

If any step before publishing fails, nothing is public yet: fix the problem on
`main` and run the workflow again with the same version. A draft left by a
failed run is replaced. Once a release is published it is final; a fix ships as
the next patch version.

**Repository settings that back this up:**

- **Immutable releases** (Settings → General → Releases), so a published
  release's tag and files can't be changed. The workflow already uploads to a
  draft before publishing, which immutable releases require.
- **A tag ruleset for `v*`** that only lets GitHub Actions create tags, so
  nobody can bypass the checks by pushing a tag by hand.

**Reproducing and verifying a release.** Release builds pin their Go version in
`scripts/release-build.sh` (via `GOTOOLCHAIN`) and don't depend on the
checkout's state, so anyone can rebuild a release byte for byte:

```sh
git checkout v0.2.0
scripts/release-build.sh 0.2.0 "$(git rev-parse HEAD)" dist
diff dist/SHA256SUMS <(gh release download v0.2.0 -p SHA256SUMS -O -)
```

To check that a downloaded binary was built by the release workflow:

```sh
gh attestation verify registries-conf_0.2.0_linux_amd64 --repo devinrsmith/registries-conf
```

Release binaries are built with upstream Go rather than by Nix. nixpkgs
patches Go to read `/etc/services`, `/etc/protocols` and time-zone data from
the Nix store, which Nix-built binaries then reference, and Nix would need a
native builder per platform. Nix users get the tool from the flake instead.

## Design notes

### Why short-name expansion is ported

`pkg/shortnames` imports `promptui` for its interactive registry picker, which
pulls in `text/template` and grows the binary from about 3.7 to 5.3 MiB. We
never prompt, so `shortname.go` reimplements only the non-interactive path,
using public `sysregistriesv2` functions (`ResolveShortNameAlias`,
`UnqualifiedSearchRegistriesWithOrigin`). Upstream is imported only by the
parity test, so it stays out of the binary.

### Why `sources` is parsed from a string

`sysregistriesv2` exposes the configuration search paths only through
`ConfigurationSourceDescription`, as `fmt.Sprintf("%q", paths)`. Calling
`go.podman.io/storage/pkg/configfile` directly would mean copying private
options such as the rootless UID lookup, which could drift from what Podman
reads. Parsing the string back is exact, and fails loudly if the format
changes.

## Automation

Renovate and Dependabot can open PRs that bump `go.mod`, but neither updates
`vendorHash`, so their PRs fail the `nix` CI job until the hash is fixed. A scheduled
CI job that runs the four update steps above (with `nix-update` for the hash)
and opens a PR avoids that.
