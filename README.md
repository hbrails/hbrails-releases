# hbRails Releases

> **Core 0.1.0-dev.8.18 - Linux ARM64:** prerelease with a fix for incremental
> rebuilding of Views, Partials and Layouts. Selective invalidation preserves
> independent modules and no-op builds. Manager **0.1.0-dev.2** is unchanged.
> [dev.8.18 notes and seven assets](https://github.com/hbrails/hbrails-releases/releases/tag/v0.1.0-dev.8.18).

Public distribution channel for **hbRails**: Core, the official Mail feature,
Manager, bootstrap and checksums. No private checkout is required to use the
packages. The root installer selects **0.1.0-dev.8.18 by default**.

## Standard installation - Linux ARM64

Download the current bootstrap again and run it under your own account:

```sh
curl -fsSL https://raw.githubusercontent.com/hbrails/hbrails-releases/main/install.sh -o install-hbrails.sh
sh ./install-hbrails.sh
export PATH="$HOME/.local/bin:$PATH"
hash -r
hbrails --version
hbrails versions
```

To select this version explicitly, use `sh ./install-hbrails.sh 0.1.0-dev.8.18`.
An older copy of the script does not update itself. To reproduce the versioned
dev.8.18 bytes:

```sh
curl -fsSL https://github.com/hbrails/hbrails-releases/releases/download/v0.1.0-dev.8.18/install.sh -o install-dev818.sh
sha256sum install-dev818.sh
# Expected: eed0ff398673b5ced1206051dcffe46809bcb99f11c0be68cb4fdd2cb7c68475
sh ./install-dev818.sh 0.1.0-dev.8.18
```

The bootstrap verifies the Manager checksum and actual architecture before
executing it. The Manager validates the package before activation. Unavailable
combinations are rejected without falling back to another version or architecture.
Do not mix targets within the same installation prefix.

## Requirements and limitations

- This prerelease is available exclusively for `linux-aarch64` (Linux ARM64/AArch64).
- Core and Manager require GLIBC **2.38 or later**, `libm.so.6`, `libc.so.6`
  and the `ld-linux-aarch64.so.1` loader; Mail uses `libcurl.so.4` and its dependencies.
- Bootstrap: POSIX shell, uname, curl with HTTPS, sha256sum, od and common utilities.
- Application builds: Harbour/hbmk2 r2607071000 and a toolchain compatible with
  the qualified profile `linux-aarch64|harbour-r2607071000|gcc-15.2.0|binutils-2.46`.
  Validation used GCC Ubuntu 15.2.0-16ubuntu1 and binutils 2.46.
- Development libraries and headers must be prepared according to your environment's
  policies; on Debian/Ubuntu, these include zlib1g-dev and libcurl4-openssl-dev.
  The installer does not install system dependencies.

Linux ARM64 technical validation was completed under the conditions described in
the release notes. **Acceptance testing on another VM remains pending**.
Architecture alone does not guarantee compatibility; this release does not
qualify other platforms or constitute a stable version.

## Create and validate an application

In a separate directory, using an application name that does not already exist:

```sh
hbrails new native_review
cd native_review
hbrails version use 0.1.0-dev.8.18
hbrails info
hbrails doctor --details
hbrails build
hbrails routes
HBRAILS_ENV=development HBRAILS_HOST=127.0.0.1 HBRAILS_PORT=3103 hbrails server
```

On the same VM, open `http://127.0.0.1:3103/` and `/status`. Stop your own server
with Ctrl-C. Views, Partials and Layouts are compiled at build time; normal
changes are incorporated through incremental builds without requiring `--force`.
Application configuration and logs remain in `config/application.prg` and `log/`.

## Official Mail feature

From the application root:

```sh
hbrails features
hbrails feature add mail
hbrails feature info mail
hbrails build
```

Mail is distributed as a separate package and is bound to the exact public Core
identity. Use only the set corresponding to the selected version. SMTP configuration
belongs to the application; adding the feature does not authorize sending messages.
To remove the feature from the application composition, use
`hbrails feature remove mail` and build again.

## Preserved releases

| Version | Target | Status |
| --- | --- | --- |
| [0.1.0-dev.8.18](https://github.com/hbrails/hbrails-releases/releases/tag/v0.1.0-dev.8.18) | linux-aarch64 | Current prerelease for external acceptance testing |
| [0.1.0-dev.8.17](https://github.com/hbrails/hbrails-releases/releases/tag/v0.1.0-dev.8.17) | linux-aarch64 | Previous release preserved |
| [0.1.0-dev.8.16](https://github.com/hbrails/hbrails-releases/releases/tag/v0.1.0-dev.8.16) | linux-aarch64 | Previous release preserved |
| [0.1.0-dev.8.15](https://github.com/hbrails/hbrails-releases/releases/tag/v0.1.0-dev.8.15) | linux-aarch64 | Previous release preserved |
| [0.1.0-dev.8.14](https://github.com/hbrails/hbrails-releases/releases/tag/v0.1.0-dev.8.14) | linux-aarch64 | Previous release preserved |
| [0.1.0-dev.8.13](https://github.com/hbrails/hbrails-releases/releases/tag/v0.1.0-dev.8.13) | linux-aarch64 | Previous release preserved |
| [0.1.0-dev.8.12](https://github.com/hbrails/hbrails-releases/releases/tag/v0.1.0-dev.8.12) | linux-aarch64 | Previous release preserved |
| [0.1.0-dev.8.11](https://github.com/hbrails/hbrails-releases/releases/tag/v0.1.0-dev.8.11) | linux-x86_64 | Historical release preserved; no new qualification in this release |

To roll back within a compatible installation prefix, run the bootstrap with the
previous version explicitly. To select a project version, use `hbrails version use`;
this selection does not change the account default. The seven files of each
release and their corresponding identities remain immutable.
