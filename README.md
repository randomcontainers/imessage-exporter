# imessage-exporter

Container images with [imessage-exporter](https://github.com/ReagentX/imessage-exporter), which exports iMessage, SMS, MMS and RCS conversations to text or HTML files, with their attachments. It reads the `chat.db` database of the Messages app on a Mac and the backups that a Mac or PC makes of an iPhone or iPad, encrypted or not, and reports diagnostics about a database. The images build imessage-exporter from its release tag with a pinned Rust release. The default image adds ImageMagick and FFmpeg, which imessage-exporter calls to convert HEIC photos to JPEG and voice messages and videos to MP4. The images are built on Ubuntu and Alpine for `linux/amd64` and `linux/arm64`, and rebuilt when imessage-exporter publishes a release and when the base image changes.

This is an unofficial build, not affiliated with or endorsed by the imessage-exporter project or by Apple. iMessage, iPhone, iPad and macOS are trademarks of Apple Inc. Report problems with the image in this repository and bugs in imessage-exporter in its [issue tracker](https://github.com/ReagentX/imessage-exporter/issues).

## Quick start

The Messages app keeps its database and attachments in `~/Library/Messages`. Copy that folder first, from a terminal that has Full Disk Access (System Settings > Privacy & Security > Full Disk Access), then export the copy to HTML:

```sh
cp -R ~/Library/Messages ./Messages
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/imessage-exporter \
  -p Messages/chat.db -r /work/Messages -f html -c full -o export
```

The entrypoint runs `imessage-exporter` under `tini` in `/work`, so paths are relative to the directory you mount. `-p` is the database. The database records each attachment as a path under `~/Library/Messages`, and `-r` replaces that part with the path of the copy, which must be absolute inside the container. `-o` is the directory to write to, and it must not already hold an export in the same format. `export/` then has one file per conversation, named after its participants or the group's name, and `attachments/` with the copied files. `-c full` converts HEIC photos to JPEG and CAF and AMR voice messages and MOV videos to MP4, so that browsers show them; `-c clone` copies every file as it is, and without `-c` no attachments are copied. Run the image without arguments to see every option. A few more commands:

```sh
# Text files instead of HTML, with the attachments as they are
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/imessage-exporter \
  -p Messages/chat.db -r /work/Messages -f txt -c clone -o export-txt

# Only the conversations with one person, during 2025
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/imessage-exporter \
  -p Messages/chat.db -r /work/Messages -f html -c full -t 5558675309 -s 2025-01-01 -e 2026-01-01 -o export-2025

# Times in your own time zone instead of UTC
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" -e TZ=Europe/Paris ghcr.io/randomcontainers/imessage-exporter \
  -p Messages/chat.db -r /work/Messages -f html -c full -o export

# Counts of messages and attachments, the files that are missing and the converters found
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/imessage-exporter \
  -p Messages/chat.db -r /work/Messages --diagnostics
```

`-t` takes names, phone numbers or email addresses, separated by commas, and exports every conversation with those people, group conversations included. `-s` and `-e` take dates as `YYYY-MM-DD`; `-e` is the first day left out. Containers run in UTC, so pass your zone with `-e TZ` to get the times your phone shows; the date filters use the same zone. imessage-exporter reads only what is in the database or backup: messages kept only in iCloud are not exported. The [imessage-exporter documentation](https://github.com/ReagentX/imessage-exporter/tree/develop/docs) describes the formats and the diagnostics.

## iPhone and iPad backups

imessage-exporter reads a local backup of an iPhone or iPad. Pass the backup's own directory, the one named after the device's ID that holds `Manifest.plist`:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/imessage-exporter \
  -p "backup/<udid>" -f html -c full -o export
```

Finder makes these backups on a Mac, in `~/Library/Application Support/MobileSync/Backup/`, and the Apple Devices app or iTunes makes them on Windows. On Linux, `idevicebackup2 backup --full backup` from [libimobiledevice](https://libimobiledevice.org/) writes one to `backup/<udid>`. Attachments are read from the backup itself, so `-r` is not used.

For an encrypted backup, add `-it` to `docker run`, and imessage-exporter asks for the backup password:

```sh
docker run --rm -it --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/imessage-exporter \
  -p "backup/<udid>" -f html -c full -o export
```

`-x <password>` gives the password without a prompt, for scripts, but it is then visible in the process list, in your shell history and in `docker inspect`. imessage-exporter writes the decrypted backup manifest, messages database and contacts database, and each attachment it copies, to `/tmp` in the container before it reads them, and `--rm` deletes them with the container.

## Contact names

Without contacts, conversations are labeled with phone numbers and email addresses. A backup contains the device's contacts, and imessage-exporter uses them. For a `chat.db` from a Mac, copy a contacts database from `~/Library/Application Support/AddressBook/Sources/<id>/AddressBook-v22.abcddb` (with Full Disk Access, as above) and pass it with `-n`:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/imessage-exporter \
  -p Messages/chat.db -r /work/Messages -n AddressBook-v22.abcddb -f html -c full -o export
```

On a Mac, imessage-exporter reads every database in `Sources` by itself. In the container they are not there, and `-n` takes one database, so pick the source that holds your contacts.

## What is in the image

- `imessage-exporter` in `/usr/local/bin`, built from the release tag with upstream's release profile (link-time optimization, one code generation unit, `panic = "abort"`). It is linked against the distro's C library and libgcc_s: glibc on Ubuntu, musl on Alpine.
- SQLite, compiled into the binary from the copy that the libsqlite3-sys crate bundles, as upstream's builds do. The distro's SQLite is not used. Its version is in `buildinfo`.
- In the default image, ImageMagick and FFmpeg (see [Default or slim](#default-or-slim)).
- The source of every Rust crate that the binary records (see [Licenses](#licenses)).

Copying `/usr/local/bin/imessage-exporter` into another image with `COPY --from` works only on a base with the same C library, at the same or a newer version, and libgcc_s.

`/usr/local/share/randomcontainers/imessage-exporter/buildinfo` has the commit, the version change described below, the Rust release with the URL and SHA-256 of each archive it was installed from, the output of `rustc -vV`, the cargo-auditable version, the SQLite version, the version imessage-exporter reports, and every crate the binary was built from, with its version, whether it is linked in or used only during the build, and its license.

## Changes to imessage-exporter

The release tags give both crates of the workspace, imessage-exporter and imessage-database, the version `0.0.0`. Before it builds the release binaries, upstream's `build.sh` writes the release version into their `Cargo.toml` files. The build here makes the same change, and the matching one to the two entries in `Cargo.lock`, so that `imessage-exporter --version` prints `iMessage Exporter <version>` as upstream's binaries do. It stops unless that changes exactly those four lines. It makes no other change to the source. `build.sh` also points imessage-exporter at the imessage-database release on crates.io; this build keeps the copy in the tag.

## Default or slim

Use the default image (`latest`) for general work: `-c basic` and `-c full` call ImageMagick to convert HEIC photos, `-c full` also calls FFmpeg to convert voice messages and videos, and the default image has both. It adds the `slim` builds of [ImageMagick](https://github.com/randomcontainers/imagemagick), which reads HEIC with libheif and libde265, and [FFmpeg](https://github.com/randomcontainers/ffmpeg). `slim` has imessage-exporter alone. Use it for text exports, `-c clone`, diagnostics, or as the base for your own image. With `-c full` or `-c basic` it copies the attachments without converting them, after a warning that no converter was found.

The default image includes FFmpeg, which is licensed under the GNU General Public License (GPL-3.0-or-later), like imessage-exporter. The default image is also published as `ghcr.io/randomcontainers/imessage-exporter-imagemagick-ffmpeg`, built in the [imessage-exporter-imagemagick-ffmpeg](https://github.com/randomcontainers/imessage-exporter-imagemagick-ffmpeg) repository with the same contents and a different digest.

## Tags

`<version>` is an imessage-exporter release such as `5.0.1`. `<minor>` and `<major>` are its shorter forms, `5.0` and `5`, and follow the newest release in that series.

| Default (with ImageMagick and FFmpeg) | Slim | Base |
|---|---|---|
| `latest`, `<version>`, `<minor>`, `<major>` | `slim`, `<version>-slim`, `<minor>-slim`, `<major>-slim` | Ubuntu |
| `ubuntu`, `<version>-ubuntu`, `<minor>-ubuntu`, `<major>-ubuntu` | `slim-ubuntu`, `<version>-slim-ubuntu`, `<minor>-slim-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04` | `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `<version>-alpine`, `<minor>-alpine`, `<major>-alpine` | `slim-alpine`, `<version>-slim-alpine`, `<minor>-slim-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24` | `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current imessage-exporter version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Each image contains imessage-exporter built for its own architecture and is built natively on GitHub-hosted runners, without emulation.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. imessage-exporter's defaults for `-p` and `-o` are under `HOME`, which in the container holds no database and may not be writable, so always pass both. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

imessage-exporter opens the database read-only and does not change the source files. It checks that the disk holding `-o` has room for the export before it starts; `-b` skips that check.

## Private data

Message databases and backups hold private conversations, and imessage-exporter does not need the network. Run it with `--network none` to be sure nothing leaves the machine, and mount only the directory with the data:

```sh
docker run --rm --network none --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/imessage-exporter -p Messages/chat.db -r /work/Messages -f html -c full -o export
```

The database names the files it copies as attachments, so a database from someone else can make imessage-exporter copy any file it can read into the export. In the container it reaches only the image's own files and what you mount.

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` move to each new imessage-exporter release and are rebuilt when the base image changes. Switch to root to install more, then back. This adds `sqlite3`, for queries of your own against the same database:

```dockerfile
FROM ghcr.io/randomcontainers/imessage-exporter:slim-ubuntu@sha256:...
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends sqlite3 \
 && rm -rf /var/lib/apt/lists/*
USER 1000:1000
```

On Alpine, start from `slim-alpine` and use `apk add --no-cache sqlite`. The entrypoint is `["tini", "--", "imessage-exporter"]`; set your own `ENTRYPOINT` if your image runs something else. To pick up new imessage-exporter releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

Everything the image adds is under `/usr/local`. `/usr/local/share/randomcontainers/imessage-exporter/` holds the version, the source URLs, the build details, the license files, the crate sources and `runtime-deps`, the list of distro packages imessage-exporter needs at run time. It is empty on Ubuntu, and on Alpine it names musl and libgcc_s by their `so:` names.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/imessage-exporter:latest \
  --repo randomcontainers/imessage-exporter --signer-repo randomcontainers/ci
```

Images published since November 2026 also have a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures. Tags last built before then have only the attestation.

```sh
cosign verify ghcr.io/randomcontainers/imessage-exporter:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/imessage-exporter
```

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/imessage-exporter:latest --format '{{ json .SBOM }}'
```

imessage-exporter is built with [cargo-auditable](https://github.com/rust-secure-code/cargo-auditable), which stores the list of crates compiled into it in the binary's `.dep-v0` section. Syft, Grype and Trivy read that list, so SBOM tools and image scanners see those crates, libsqlite3-sys among them. They do not see the SQLite version inside it, which is in `buildinfo`. The Rust standard library is not in the list, and scanners do not report its advisories; `buildinfo` names the Rust release that built imessage-exporter, and [Updates](#updates) says when it moves.

imessage-exporter publishes no source tarball, so each version is pinned to the commit of its tag. The build clones the `<version>` tag of [ReagentX/imessage-exporter](https://github.com/ReagentX/imessage-exporter) and stops unless the tag points to the commit recorded in `package.yml`. cargo downloads the crates in the tag's `Cargo.lock` and checks each against the checksum there, and the build that follows has no network access. It also stops if a release adds a cargo configuration file, which would change how it is built.

Rust comes from static.rust-lang.org. The release manifest named in `package.yml` is checked against the SHA-256 recorded there and against its signature, made with the Rust release key (fingerprint `108F 6620 5EAE B0AA A8DD 5E1C 85AB 96E6 FA1B E5FE`, kept in [keys/rust.gpg](keys/rust.gpg)). Each archive installed from it is checked against the SHA-256 that the manifest lists. cargo-auditable, which runs only during the build, is compiled from its crates.io crate, checked against the SHA-256 in `package.yml`, with the crates listed in its own `Cargo.lock`.

## Updates

The project checks the releases of [ReagentX/imessage-exporter](https://github.com/ReagentX/imessage-exporter/releases) every 15 minutes. A release is picked up once it is 24 hours old. The new version and the commit of its tag are then committed to `package.yml` and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built.

The Rust release that builds imessage-exporter follows Rust's stable channel. Each new stable release is committed to `package.yml` once it is a day old, and the images are rebuilt with it. cargo-auditable is pinned by hand. An imessage-exporter release that needs a newer Rust than the pinned one does not build until the pin moves. A release also waits for a person when it adds a crate under a license that the image's label does not cover, adds a crate without a license file, adds a crate that builds or links native code (one with a `links` key), stops using libsqlite3-sys, adds a cargo configuration file, or no longer has the version `0.0.0` in the places described under [Changes to imessage-exporter](#changes-to-imessage-exporter).

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes, the default ones when a new ImageMagick or FFmpeg image is published, and all of them at least every 7 days, so distro security fixes reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_COMMIT=<commit from package.yml> \
  --build-arg RUST_TOOLCHAIN_VERSION=<rust-toolchain version from package.yml> \
  --build-arg RUST_TOOLCHAIN_SHA256=<rust-toolchain sha256 from package.yml> \
  --build-arg CARGO_AUDITABLE_VERSION=<cargo-auditable version from package.yml> \
  --build-arg CARGO_AUDITABLE_SHA256=<cargo-auditable sha256 from package.yml> \
  -t imessage-exporter:local .
```

Use `Dockerfile.alpine`, with the same arguments, for the Alpine image. The build downloads 120 to 135 MB of Rust archives on Ubuntu and about 170 MB on Alpine, and the crates in `Cargo.lock`. `--build-arg JOBS=<n>` limits the number of crates cargo compiles in parallel. imessage-exporter's release profile uses link-time optimization with a single code generation unit, so the final compile and link of imessage-exporter uses one core.

## Licenses

imessage-exporter and imessage-database are licensed under the GNU General Public License, version 3 or later (GPL-3.0-or-later). The binary also contains the Rust crates they depend on. Most of them are under `MIT OR Apache-2.0` or MIT, and the others offer a choice of licenses that includes MIT, except these: crabapple and crabstep, which read iOS backups and the typedstream data in message bodies, are under GPL-3.0-or-later; fdlimit, rpassword and rtoolbox are Apache-2.0 only; and foldhash is under the zlib license. libsqlite3-sys (MIT) compiles in SQLite, whose authors disclaim copyright to it and give a blessing in place of a license (SPDX `blessing`). The Rust standard library and the crates it uses are linked in too. They are under `MIT OR Apache-2.0` or another choice that includes MIT, except compiler-builtins, which is under `MIT AND Apache-2.0 WITH LLVM-exception`, and the Unicode data tables in core, which are under Unicode-3.0.

The image's license label is `GPL-3.0-or-later AND MIT AND Apache-2.0 AND Zlib AND blessing AND Unicode-3.0 AND Apache-2.0 WITH LLVM-exception`, with MIT chosen wherever a crate offers it. The build stops when a crate linked into imessage-exporter has a license that this label does not cover. The default image also contains ImageMagick (ImageMagick license), libheif and libde265 (LGPL-3.0-or-later) and FFmpeg (GPL-3.0-or-later, with libsrt under MPL-2.0 and its parts under BSD-3-Clause, Zlib and the Unlicense); see their repositories, linked under [Default or slim](#default-or-slim). The Ubuntu and Alpine packages in the images keep their own licenses. The SBOM lists them.

The license files are in `/usr/local/share/randomcontainers/imessage-exporter/licenses/`: imessage-exporter's `LICENSE` from the release tag; `COPYING.sqlite3.c`, the notice at the top of the bundled `sqlite3.c`; `crates/<crate>-<version>/` with the license files of every crate that the binary records, including those used only while it is built, and `crates/CRATES.tsv`, which lists each of them with its license; and `rust/` with the license files of rust-lang/rust, the standard library and the crates it vendors, from the `rust-src` archive of the Rust release that built imessage-exporter (all of them except LLVM's libunwind, which the dynamically linked binary does not contain).

imessage-exporter links its Rust crates statically, so its corresponding source includes the source of each of them. The source for each image:

- imessage-exporter: every version has a GitHub release in this repository, named `v<version>`, with `imessage-exporter-<version>.tar.gz`, an archive of the commit its tag points to, together with the Rust release manifest and its signature and the cargo-auditable crate. The build changes the four version lines described under [Changes to imessage-exporter](#changes-to-imessage-exporter) and applies no patches.
- Rust crates: the `.crate` file of every crate that the binary records, in `/usr/local/share/randomcontainers/imessage-exporter/crate-sources/`, as cargo downloaded it and checked it against the tag's `Cargo.lock`. `/usr/local/share/randomcontainers/imessage-exporter/source` lists the commit, the Rust release manifest and its `rust-src` archive, the cargo-auditable crate, the crates.io URL of each of these crates and the release.
- Build scripts: this repository at the commit in the image's `org.opencontainers.image.revision` label.
- Ubuntu packages: the source packages on [Launchpad](https://launchpad.net/ubuntu) for the versions listed in the SBOM. `apt-get source <package>=<version>` fetches a version that is still in the Ubuntu archive.
- Alpine packages: Alpine has no source packages. For the versions listed in the SBOM, the source is the APKBUILD and patches in [aports](https://gitlab.alpinelinux.org/alpine/aports/-/tree/3.24-stable), branch `3.24-stable`, and the archives on [distfiles.alpinelinux.org](https://distfiles.alpinelinux.org/distfiles/v3.24/).

The files in this repository are available under the MIT license, see [LICENSE](LICENSE), except the license texts in `licenses/`, which keep their own terms. The test database in `package.yml` was written for this repository and is under the same MIT license; the HEIC image in the default image's test is the one from the tests of [randomcontainers/imagemagick](https://github.com/randomcontainers/imagemagick).

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
