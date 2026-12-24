# c2pa-go

[![Go Reference](https://pkg.go.dev/badge/github.com/duggaraju/c2pa-go/c2pa.svg)](https://pkg.go.dev/github.com/duggaraju/c2pa-go/c2pa)
[![CI](https://github.com/duggaraju/c2pa-go/actions/workflows/ci.yml/badge.svg)](https://github.com/duggaraju/c2pa-go/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![c2pa-rs](https://img.shields.io/badge/c2pa--rs-v0.92.10-orange?logo=rust)](https://github.com/contentauth/c2pa-rs)

Go bindings for the [c2pa-rs](https://github.com/contentauth/c2pa-rs) Content
Authenticity SDK. This package exposes the C2PA reader, builder, signer and
settings APIs through cgo so that Go programs can read, create and sign
[C2PA](https://c2pa.org) manifests (also known as Content Credentials), adding
Content Authenticity and Content Integrity metadata to media assets.

**Keywords:** c2pa, c2pa-go,  c2pa-rs, Content Authenticity, Content Integrity, Content Credentials, content provenance.

The bindings track c2pa-rs `0.92.x` and link against the `c2pa_c` shared library
produced by the `c2pa_c_ffi` crate.

## Status

- Supported assets: anything supported by c2pa-rs (JPEG, PNG, TIFF, MP4, etc.).
- Supported algorithms: `Ps256`/`Ps384`/`Ps512`, `Es256`/`Es384`/`Es512`,
  `Ed25519`.
- Supported platforms (CI-built):
  - Linux amd64, Linux arm64 (glibc)
  - macOS arm64 (Apple Silicon). Intel (amd64) Macs are not built or tested in
    CI and new releases ship no macOS amd64 bundle (older releases keep theirs).
    Building from source on Intel may still work but is unsupported.
  - Windows amd64 (MinGW-w64 / GCC toolchain via cgo)
  - Windows arm64 (LLVM / MinGW-w64 toolchain via cgo)
- Linux with musl libc is supported by building the native library locally (the
  prebuilt libraries are glibc only): Alpine/musl hosts use the stock flow, and
  glibc hosts can cross-build static musl executables with `-tags=musl`. See
  [Building for musl and other C libraries](#building-for-musl-and-other-c-libraries).
- Bindings are not yet API-stable; the surface may change before a tagged
  release.

## Repository layout

```
c2pa/                 Go package (module github.com/duggaraju/c2pa-go/c2pa)
c2pa/schema/          Generated Go types from the c2pa JSON schemas
                      (package github.com/duggaraju/c2pa-go/c2pa/schema)
c2pa/cmd/fetchlib/    Helper CLI that downloads the prebuilt native library
                      tarball for the current OS/arch from a GitHub Release
                      and extracts it into c2pa-rs/target/release (see
                      "Using prebuilt C libraries" below)
c2pa-cli/             Sample CLI that reads and signs assets
                      (module github.com/duggaraju/c2pa-go/c2pa-cli)
c2pa-rs/              Pinned upstream submodule built into the c2pa_c static lib
```

## Requirements

- Go 1.24+
- `cgo` enabled (`CGO_ENABLED=1`) with a C toolchain:
  - Linux: `gcc` or `clang` (for musl: `musl-gcc`, or Alpine's native `gcc`; see
    [Building for musl](#building-for-musl-and-other-c-libraries))
  - macOS: Xcode Command Line Tools (`xcode-select --install`)
  - Windows: a mingw-w64 toolchain on `PATH` (e.g. MSYS2 `MINGW64` for amd64,
    `CLANGARM64` for arm64). The MSVC `cl.exe` toolchain is **not** supported
    by cgo.
- Rust toolchain (only required to rebuild `c2pa-rs`)
  - On Windows, install the **gnu** variant (`stable-x86_64-pc-windows-gnu` on
    amd64 or `stable-aarch64-pc-windows-gnullvm` on arm64) so `cargo` emits a
    mingw-compatible `libc2pa_c.a`. Setting it as your default with
    `rustup default stable-<triple>` keeps `cargo build` writing to
    `c2pa-rs/target/{debug,release}/`.
- `git submodule update --init --recursive` for the pinned c2pa-rs checkout
- `node`/`npx` (only required to regenerate the `c2pa/schema/` package)

The `c2pa` package also compiles cleanly with `CGO_ENABLED=0` — every cgo
call is isolated in [c2pa/native.go](c2pa/native.go) and stubbed in
[c2pa/native_nocgo.go](c2pa/native_nocgo.go). This is purely so that
pkg.go.dev and other doc/indexing tools can build the package; at runtime
every constructor returns a "native library unavailable" error.

## Building

The repo uses `go:generate` for every build artifact that isn't pure Go. The
cgo flag files in [c2pa](c2pa) target the host OS automatically via Go build
constraints; cross-arch builds are not currently supported by the
`go:generate` directives — build on a host matching your target `GOOS/GOARCH`
or download a prebuilt library from a GitHub Release (see below). The one
exception is cross-building for Linux/musl from a glibc host, which has its own
`-tags=musl` path (see
[Building for musl and other C libraries](#building-for-musl-and-other-c-libraries)).

There are two supported paths:

1. **Without the Rust toolchain** (recommended for consumers) — download a
   prebuilt `libc2pa_c` from a GitHub Release with the `fetchlib` helper, then
   run `go build`. No `cargo`/`rustup` required. See
   [Using prebuilt C libraries](#using-prebuilt-c-libraries) below for the
   full recipe; the short version is:

   ```sh
   git submodule update --init --recursive
   go run ./c2pa/cmd/fetchlib            # populates c2pa-rs/target/release/
   go build -tags=release ./c2pa
   (cd c2pa-cli && go build -tags=release .)
   ```

   From a project that just depends on this module (no checkout needed):

   ```sh
    go run github.com/duggaraju/c2pa-go/c2pa/cmd/fetchlib@latest \
       -dest ./c2pa-rs/target/release
   go build -tags=release ./...
   ```

2. **With the Rust toolchain** — rebuild the C FFI from source via
   `go generate`:

   ```sh
   git submodule update --init --recursive

   # Build the c2pa-rs C FFI static library (debug flavor) into c2pa-rs/target/debug.
   go generate ./c2pa

   # Or build the release flavor into c2pa-rs/target/release.
   go generate -tags=release ./c2pa

   # Build the bindings and the sample CLI.
   go build ./c2pa                       # debug
   go build -tags=release ./c2pa         # release
   (cd c2pa-cli && go build .)
   ```

The platform-specific `go:generate` directives in [c2pa](c2pa) build the
native library inside `c2pa-rs/c2pa_c_ffi` for the flavor matching the `-tags`
passed to `go generate`. Targeting only `./c2pa` uses the checked-in
[schema types](c2pa/schema/schema.go) without regenerating them; see
[Regenerating the schema package](#regenerating-the-schema-package) for the separate regeneration command.
CI regenerates and checks the schema only on Linux/amd64.
The cgo flag files in [c2pa](c2pa) point the linker at
`c2pa-rs/target/{debug,release}` accordingly.

Remote operations (remote manifest fetches, OCSP, RFC 3161 timestamp
authorities) are handled by the bundled reqwest-based HTTP client in
`libc2pa_c` and work out of the box. They can optionally be redirected to
a Go-side resolver wired up through `ContextBuilder.SetHttpResolver` — see
[HTTP resolver](#http-resolver) below — if you want to control transport,
proxy through a custom `http.Client`, inject test fixtures, or eventually
build `libc2pa_c` without the `http` feature.

### Building for musl and other C libraries

The prebuilt bundles (see [below](#using-prebuilt-c-libraries)) are linked
against **glibc**. They cannot be linked on musl (Alpine, `musl-gcc`), and a
`libc2pa_c` built for one C library must not be linked into a program using
another, so build the native library locally.

**On Alpine (or any musl host):** nothing musl-specific is needed. The stock
flow builds natively against the host's musl and links with the default cgo
flags:

```sh
apk add build-base git go rust cargo
git submodule update --init --recursive

CGO_ENABLED=1 go generate -tags=release ./c2pa
CGO_ENABLED=1 go build -tags=release ./c2pa
(cd c2pa-cli && CGO_ENABLED=1 go build -tags=release .)
```

The result is dynamically linked against musl, as usual on Alpine.

**From a glibc host (e.g. Ubuntu), to produce static musl executables:** use
the `musl` build tag, which selects
[cgo_flags_linux_musl.go](c2pa/cgo_flags_linux_musl.go) and the
`generate_musl_*.go` hooks. They cross-build `libc2pa_c.a` for the host's
architecture (`x86_64` or `aarch64`, from `uname -m`) into
`c2pa-rs/target/<arch>-unknown-linux-musl/{debug,release}` and copy Rust's
`libunwind.a` next to it.

```sh
git submodule update --init --recursive

# musl-gcc comes from musl-tools on Debian/Ubuntu; the Rust target comes from rustup.
sudo apt install musl-tools
rustup target add x86_64-unknown-linux-musl     # aarch64-unknown-linux-musl on arm64

export CGO_ENABLED=1 CC=musl-gcc
go generate -tags=release,musl ./c2pa
go build -tags=release,musl ./c2pa

# Fully static executable (runs on any Linux kernel, including `FROM scratch`):
(cd c2pa-cli && go build -tags=release,musl \
    -ldflags '-linkmode external -extldflags "-static"' .)
```

Notes:

- Pass the same `-tags` to every `go generate`/`build`/`vet`/`test`/`run`
  invocation.
- `CC` must target musl. With the default glibc `gcc` the link fails, so set
  `CC=musl-gcc` (or a cross compiler such as `x86_64-linux-musl-gcc`). The same
  variable is picked up by cargo for the C code in dependencies such as `ring`.
- Without `-extldflags "-static"` the executable is dynamically linked against
  musl and needs `/lib/ld-musl-<arch>.so.1` at run time. If the host cannot run
  dynamically linked musl programs, pass the same `-ldflags` to the tests:
  `go test -tags=release,musl -ldflags '-linkmode external -extldflags "-static"' ./c2pa`.
- `libunwind.a` is copied because the static library needs an unwinder it does
  not bundle (`cargo rustc ... -- --print native-static-libs` reports
  `-lunwind -lc`), and the glibc host's `libgcc_eh.a` is not usable with musl.
  The cgo flags link it with `-l:libunwind.a`.
- The upstream `cdylib` is not built for musl by default (cargo prints
  `dropping unsupported crate type cdylib`); only the static library is used.
- Only `amd64` and `arm64` are wired into the musl cgo flags, and the host
  architecture is used for the build. Use the generic recipe below for other
  architectures or for cross-architecture builds.
- Do not use `fetchlib` for musl: the prebuilt bundles are glibc only. It
  refuses to run on a musl host or with `-libc=musl` (use `-libc=glibc` to
  override a wrong detection).

**Other C libraries and custom toolchains (uClibc-ng, other musl architectures,
sysroots, ...):**

The cgo flag files only need to find `libc2pa_c.a` and `c2pa.h`, so any
target Rust supports can be used by building the library yourself and pointing
cgo at it with `CGO_CFLAGS`/`CGO_LDFLAGS` (these are searched before the flags in
[c2pa](c2pa), so no source changes are needed):

```sh
# 1. Build the static library for your target triple (see `rustup target list`).
rustup target add <triple>
(cd c2pa-rs/c2pa_c_ffi && \
    CC_<triple_with_underscores>=<cross-gcc> \
    CARGO_TARGET_<TRIPLE_UPPERCASE>_LINKER=<cross-gcc> \
    cargo build --release --target <triple> \
        --no-default-features --features rust_native_crypto,http,add_thumbnails)

# 2. List the system libraries the static library needs (printed as
#    "native-static-libs: -lunwind -lc ..."). Anything beyond the C library
#    itself, such as -lunwind, must be supplied on the link line.
(cd c2pa-rs/c2pa_c_ffi && cargo rustc --release --target <triple> \
    --no-default-features --features rust_native_crypto,http,add_thumbnails \
    -- --print native-static-libs)

# 3. Build the Go code with a C compiler for the same libc and the right flags.
lib=$PWD/c2pa-rs/target/<triple>/release
export CGO_ENABLED=1 CC=<cross-gcc> GOOS=linux GOARCH=<goarch>
export CGO_CFLAGS="-I$lib"
export CGO_LDFLAGS="-L$lib -l:libc2pa_c.a -l:libunwind.a"   # add what step 2 reported
go build -tags=release ./c2pa
```

If the Rust target ships its own unwinder it is at
`$(rustc --print sysroot)/lib/rustlib/<triple>/lib/self-contained/libunwind.a`
(copy it next to `libc2pa_c.a` as above, or point `-L` at that directory).
Targets without a prebuilt Rust standard library (some uClibc-ng and
Buildroot toolchains) additionally need a nightly toolchain with
`-Z build-std`.

### Linting locally

The CI workflow runs `golangci-lint` on the Linux amd64 release build path.
To reproduce that locally, install the same major/minor version and run it once
per Go module:

```sh
go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@v2.5.0

cd c2pa
CGO_ENABLED=1 golangci-lint run --build-tags=release ./...

cd ../c2pa-cli
CGO_ENABLED=1 golangci-lint run --build-tags=release ./...
```

### Using prebuilt C libraries

CI publishes `libc2pa_c` + `c2pa.h` for every supported OS/arch as GitHub
Release assets (named `c2pa-c-libs-release-<os>-<arch>.tar.gz`). Each bundle
contains the static archive plus the platform's shared library/import library
when available. The Linux bundles are built against **glibc**; on musl (e.g.
Alpine) build from source instead, see
[Building for musl and other C libraries](#building-for-musl-and-other-c-libraries).
The macOS arm64 bundle is attached by a separate CI job once the release
exists, so it can show up later than the Linux and Windows bundles when GitHub's
macOS runners are busy.
To consume the bindings without a Rust toolchain, use the
`fetchlib` helper to download and extract the bundle for your host:

```sh
# From a checkout of this repo:
go run ./c2pa/cmd/fetchlib                              # default version, default dest
go run ./c2pa/cmd/fetchlib -version c2pa/vX.Y.Z         # pin a specific release
go run ./c2pa/cmd/fetchlib -link dynamic -env           # print dynamic-linker CGO_*FLAGS
go run ./c2pa/cmd/fetchlib -dest /tmp/c2pa-libs -env    # also print suggested CGO_*FLAGS

# Or from an arbitrary working directory, without cloning the repo:
go run github.com/duggaraju/c2pa-go/c2pa/cmd/fetchlib@latest \
    -dest ./c2pa-rs/target/release
```

By default the helper writes to `c2pa-rs/target/release/` relative to the
current directory, which matches the cgo flag files. `fetchlib` also accepts
`-link static|dynamic`; `static` is the default and matches the Linux release
cgo flags in this repo. After running it, `go build -tags=release ./c2pa`
will link against the prebuilt library and you no longer need `cargo` or
`rustup` installed.

`fetchlib` downloads the bundle for the host `GOOS`/`GOARCH`; pass `-os` and
`-arch` to target another platform. In asset names `<os>` is `linux`, `macos`
or `windows`: the helper maps Go's `darwin` to `macos` for you, and `-os macos`
is accepted as well.

If you ship the library to a non-default location, pass `-dest` and either
update the cgo flag files in [c2pa](c2pa) or override `CGO_CFLAGS`/`CGO_LDFLAGS`
at build time (the helper prints a starter set with `-env`).

You can also download the archive manually from the
[Releases page](https://github.com/duggaraju/c2pa-go/releases) and extract it
into the same destination directory if you prefer to avoid running the helper.

### Regenerating the schema package

The Go types in [c2pa/schema/schema.go](c2pa/schema/schema.go) are produced from
the JSON schemas emitted by the upstream `export_schema` Rust binary. The
generated file is checked in so that consumers of this module do not need Rust
or Node installed. To refresh it after bumping c2pa-rs:

```sh
go generate ./c2pa/schema/...
```

This runs `cargo run` for `c2pa-rs/export_schema`, rewrites the top-level
schema titles to `ManifestDefinition` and `ManifestStore`, and runs
`quicktype` (via `npx`, pinned to the version in
[generate_unix.go](c2pa/schema/generate_unix.go) so the output is reproducible)
to emit [c2pa/schema/schema.go](c2pa/schema/schema.go).

In your own Go module, add the package as a dependency:

```sh
go get github.com/duggaraju/c2pa-go/c2pa
```

You will still need a built `libc2pa_c` available at link time. The cgo flag
files in [c2pa](c2pa) point at `c2pa-rs/target/{debug,release}` (or
`c2pa-rs/target/<arch>-unknown-linux-musl/{debug,release}` with `-tags=musl`);
adjust them for your deployment if you ship the shared library elsewhere.

## Usage

All operations are scoped to a `*c2pa.Context`. A context optionally carries
`Settings` (trust list, verification policy, builder defaults, etc.).

### Reading a manifest

```go
package main

import (
    "fmt"
    "log"

    c2pa "github.com/duggaraju/c2pa-go/c2pa"
)

func main() {
    ctx, err := c2pa.NewContext()
    if err != nil {
        log.Fatal(err)
    }
    defer ctx.Close()

    r, err := c2pa.NewReader(ctx)
    if err != nil {
        log.Fatal(err)
    }
    defer r.Close()

    if err := r.WithFile("signed.jpg"); err != nil {
        log.Fatal(err)
    }

    fmt.Println(r.Json())
    fmt.Println("embedded:", r.IsEmbedded())
}
```

### Loading settings from TOML

```go
builder, err := c2pa.NewContextBuilder()
if err != nil { log.Fatal(err) }
defer builder.Close()

content, _ := os.ReadFile("settings.toml")
settings, err := c2pa.NewSettings()
if err != nil { log.Fatal(err) }
defer settings.Close()

if err := settings.UpdateFromString(string(content), "toml"); err != nil {
    log.Fatal(err)
}
if err := builder.SetSettings(settings); err != nil {
    log.Fatal(err)
}

ctx, err := builder.Build()
if err != nil { log.Fatal(err) }
defer ctx.Close()
```

### Signing an asset

Provide a manifest definition and a signer accepted by `Builder.Sign`.
For Go callback-based signing, implement `c2pa.CallbackSigner`; the binding
will invoke `Sign` via a cgo callback when c2pa-rs needs a COSE signature over
the claim bytes.

```go
manifestJson := `{
  "claim_generator": "my-app/1.0",
  "title": "example.jpg"
}`

builder, err := c2pa.NewBuilder(ctx)
if err != nil { log.Fatal(err) }

builder, err = builder.WithDefinition(manifestJson)
if err != nil { log.Fatal(err) }
defer builder.Close()

signer := &MyPs256Signer{ /* certs PEM + RSA key */ }

manifest, err := builder.Sign("in.jpg", "out.jpg", signer)
if err != nil { log.Fatal(err) }
fmt.Printf("wrote %d manifest bytes\n", len(manifest))
```

A minimal `CallbackSigner` implementation (PS256, RSA-PSS over SHA-256):

```go
type MyPs256Signer struct {
    certsPEM string
    key      *rsa.PrivateKey
}

func (s *MyPs256Signer) Alg() c2pa.SigningAlg     { return c2pa.SigningAlgPs256 }
func (s *MyPs256Signer) Certificates() string    { return s.certsPEM }
func (s *MyPs256Signer) TimeStampUrl() string    { return "" }

func (s *MyPs256Signer) Sign(input, output []byte) (int, error) {
    h := sha256.Sum256(input)
    sig, err := rsa.SignPSS(rand.Reader, s.key, crypto.SHA256, h[:],
        &rsa.PSSOptions{SaltLength: rsa.PSSSaltLengthEqualsHash})
    if err != nil {
        return -1, err
    }
    if len(sig) > len(output) {
        return -1, fmt.Errorf("output too small")
    }
    return copy(output, sig), nil
}
```

The certificate PEM bundle (leaf first, then intermediates) is what
c2pa-rs embeds in the COSE `x5chain` header.

### CAWG identity signers

`NewIdentitySigner` combines a claim signer with a second signer that produces
an X.509 CAWG identity assertion. For other credential types, implement
`CredentialHolder` and use `NewIdentitySignerWithCredentialHolder` instead:

```go
type CredentialHolder interface {
    SignatureType() string
    ReserveSize() int
    Sign(input, output []byte) (int, error)
}

signer, err := c2pa.NewIdentitySignerWithCredentialHolder(
    claimSigner,
    holder,
    []string{"c2pa.actions"},
    []string{"author"},
)
```

The holder receives the CBOR signer payload after referenced assertion hashes
are final. Its `Sign` method may be called more than once and must not write
more than `ReserveSize` bytes.

### Builder helpers

Beyond `Sign`, `Builder` exposes most of the upstream API:

```go
builder.SetIntent(c2pa.IntentCreate, c2pa.SourceDigitalCapture)
builder.SetRemoteUrl("https://example.com/manifest.c2pa")
builder.SetNoEmbed()
builder.AddAction(`{"action":"c2pa.color_adjustments"}`)
builder.AddResourceFromFile("thumbnail", "thumb.jpg")
builder.AddIngredientFromFile(`{"title":"parent"}`, "parent.jpg")
builder.ToArchiveFile("manifest.c2pa")
```

For custom embedding workflows, `Builder.ComposeManifest` converts raw
`application/c2pa` manifest bytes into format-specific bytes using the asset
handlers registered on the builder's `Context`:

```go
embeddable, err := builder.ComposeManifest("image/jpeg", manifestBytes)
```

The lower-level embeddable signing workflow is exposed through
`NeedsPlaceholder`, `Placeholder`, `SetDataHashExclusions`,
`UpdateHashFromStream`, and `SignEmbeddable`.

### Reader helpers

```go
fmt.Println(r.Json())          // summary JSON
fmt.Println(r.DetailedJson())  // detailed JSON
fmt.Println(r.RemoteUrl())     // "" if remote-only
r.ResourceToFile("self#jumbf=c2pa.assertions/c2pa.thumbnail", "thumb.jpg")
```

### HTTP resolver

The `c2pa_c` library is built with the reqwest-based `http` feature, so
remote-manifest fetches, OCSP lookups, and RFC 3161 timestamping (verified
against `http://timestamp.digicert.com`) all work without any extra wiring.

The bindings also expose an optional Go-side resolver. Use it when you want
to route every C2PA HTTP request through your own `http.Client` (custom
transport, proxy, request signing, fixtures in tests, etc.) or when you
plan to build `libc2pa_c` without the `http` feature to shrink the binary.
Install one on the `ContextBuilder` before calling `Build`:

```go
builder, err := c2pa.NewContextBuilder()
if err != nil { log.Fatal(err) }
defer builder.Close()

resolver := &c2pa.DefaultHttpResolver{
    // Optional; defaults to http.DefaultClient.
    Client: &http.Client{Timeout: 30 * time.Second},
}

if err := builder.SetHttpResolver(resolver); err != nil {
    log.Fatal(err)
}

ctx, err := builder.Build()
if err != nil { log.Fatal(err) }
defer ctx.Close()
```

For custom transport behaviour (proxying, request signing, fixtures in tests,
etc.), implement the `c2pa.HttpResolver` interface directly:

```go
type HttpResolver interface {
    Resolve(req *http.Request) (*http.Response, error)
}
```

The resolver is invoked synchronously from c2pa-rs; return errors normally
and they are surfaced through the calling Go API. Installing
a resolver fully replaces the bundled reqwest client for the lifetime of
the `Context`.

### Typed APIs

In addition to the raw JSON entry points, the bindings expose Go types
generated from the upstream JSON schemas in the
[`schema`](https://pkg.go.dev/github.com/duggaraju/c2pa-go/c2pa/schema)
subpackage. Use them when you would rather build manifests, parse manifest
stores, or configure settings with statically typed values instead of hand-
written JSON strings.

```go
import (
    c2pa "github.com/duggaraju/c2pa-go/c2pa"
    "github.com/duggaraju/c2pa-go/c2pa/schema"
)
```

#### Typed manifest definition

`Builder.WithManifestDefinition` accepts a `*schema.ManifestDefinition` and
marshals it internally before handing it to c2pa-rs:

```go
title := "example.jpg"
format := "image/jpeg"
vendor := "my-app"

def := &schema.ManifestDefinition{
    Title:  &title,
    Format: &format,
    Vendor: &vendor,
    ClaimGeneratorInfo: []schema.ClaimGeneratorInfoElement{{
        Name:    "my-app",
        Version: ptr("1.0.0"),
    }},
    Assertions: []schema.AssertionElement{{
        Label: "c2pa.actions",
        Data: map[string]any{
            "actions": []map[string]any{{"action": "c2pa.created"}},
        },
    }},
}

builder, err := c2pa.NewBuilder(ctx)
if err != nil { log.Fatal(err) }

builder, err = builder.WithManifestDefinition(def)
if err != nil { log.Fatal(err) }
defer builder.Close()

// Add an extra action assertion from a typed value.
builder.AddActionTyped(map[string]any{"action": "c2pa.color_adjustments"})
```

#### Typed manifest store (Reader)

`Reader.Manifest` and `Reader.DetailedManifest` return a parsed
`*schema.ManifestStore` rather than a JSON string:

```go
store, err := r.Manifest()
if err != nil { log.Fatal(err) }

if store.ActiveManifest != nil {
    active := store.Manifests[*store.ActiveManifest]
    if active.Title != nil {
        fmt.Println("title:", *active.Title)
    }
    for _, a := range active.Assertions {
        fmt.Println("assertion:", a.Label)
    }
}

if store.ValidationState != nil {
    fmt.Println("state:", *store.ValidationState)
}
```

#### Typed settings

`Settings.UpdateFrom` accepts a `*schema.Settings` value:

```go
settings, err := c2pa.NewSettings()
if err != nil { log.Fatal(err) }
defer settings.Close()

typed := &schema.Settings{
    Verify: &schema.Verify{
        VerifyAfterReading: ptr(true),
        VerifyTrust:        ptr(true),
    },
}
if err := settings.UpdateFrom(typed); err != nil {
    log.Fatal(err)
}
```

A tiny helper for taking the address of a literal is convenient since most
schema fields are pointers (so the JSON `omitempty` semantics are preserved):

```go
func ptr[T any](v T) *T { return &v }
```

## Sample CLI

The [c2pa-cli](c2pa-cli) directory contains a small CLI demonstrating `read`
and `sign`. It is published as its own module,
`github.com/duggaraju/c2pa-go/c2pa-cli`, so it can be installed directly:

```sh
go install github.com/duggaraju/c2pa-go/c2pa-cli@latest
```

`go install` only links if a prebuilt `libc2pa_c` is reachable by the linker.
The easiest way to set that up — without a Rust toolchain or even a checkout
of this repo — is to use the `fetchlib` helper and the CGO env vars it prints:

```sh
# 1. Download the prebuilt c2pa_c library bundle to a directory of your choice.
go run github.com/duggaraju/c2pa-go/c2pa/cmd/fetchlib@latest -dest "$PWD/libs"

# 2. Export the CGO flags fetchlib prints. -env prints them without re-downloading.
eval "$(go run github.com/duggaraju/c2pa-go/c2pa/cmd/fetchlib@latest \
    -dest "$PWD/libs" -env)"

# 3. Install the CLI.
go install github.com/duggaraju/c2pa-go/c2pa-cli@latest
c2pa-cli -v
```

From a checkout of this repo the default cgo flags already point at
`c2pa-rs/target/release`, so the build is a two-step recipe:

```sh
go run ./c2pa/cmd/fetchlib            # populates c2pa-rs/target/release/
cd c2pa-cli
go build -tags=release .

./c2pa-cli -v
./c2pa-cli read -i ../c2pa-rs/sdk/tests/fixtures/C.jpg
./c2pa-cli sign \
    -i ../c2pa-rs/sdk/tests/fixtures/C.jpg \
    -o /tmp/signed.jpg \
    -c ../c2pa-rs/sdk/tests/fixtures/certs/ps256.pub \
    -k ../c2pa-rs/sdk/tests/fixtures/certs/ps256.pem
```

Both subcommands accept `-s settings.toml` to load a settings file; see
[c2pa-cli/settings.toml](c2pa-cli/settings.toml) for a working sample with a
custom trust list and verification policy.

## License

This project is dual-licensed under the MIT license and the Apache License 2.0
(matching c2pa-rs). See [LICENSE](LICENSE) for details.
