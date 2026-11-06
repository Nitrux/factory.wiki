# Limitations

nx-bootstrap coordinates APT package installation, rootfs archiving, package downloads, and the Nitrux ISO stages. It depends on the configured repositories and the capabilities of its build environment.

## 1. Build environment

- Rootfs and ISO builds require effective UID 0. UID 0 inside a rootless container may pass the tool's UID check, but the container can still restrict `chroot`, device creation, or mounts.
- The APT worker needs Python-APT available to its selected interpreter or to `/usr/bin/python3`.
- The host needs GNU tar and the compressor selected for the rootfs archive. ISO builds also depend on the tools used by the packaged ISO stages and image creation scripts.
- Repository and signing-key URLs must be reachable from the build environment.
- The rootfs build does not mount whole `/proc` or `/sys` filesystems during package installation. It attempts device setup for `/dev`, with file placeholders as a final fallback. Maintainer scripts that require mounted kernel filesystems or working device nodes can fail in restricted containers.

## 2. Repository and package scope

- Each rootfs repository must declare its URL, suite, architecture, components, and signing-key source.
- Repositories in one rootfs build must use the same architecture.
- The fixed minbase and YAML package roots are resolved from the configured APT repositories. A package or required dependency unavailable for the selected architecture prevents the build.
- Exclusions apply to the baseline, requested package set, and dependency closure. A build fails if an excluded package is required.
- nx-bootstrap installs binary packages; it does not build source packages.

## 3. ISO scope

The ISO target runs stage scripts shipped in the nx-bootstrap package. YAML selects and orders those stages; it cannot supply custom scripts. The current stage set and flavor behavior target Nitrux.

## 4. Release size

The included rootfs workflow publishes the rootfs archive and SHA-256 checksum to a GitHub Release. Each GitHub Release asset must stay below 2 GiB. This limit does not prevent local ISO creation, but it affects where a large ISO can be uploaded.
