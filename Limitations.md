# Limitations

Factory coordinates APT package installation, rootfs archiving, package downloads, and ISO creation from user-supplied assets. It depends on the configured repositories and the capabilities of its build environment.

## 1. Build environment

- Rootfs and ISO builds require effective UID 0. UID 0 inside a rootless container may pass the tool's UID check, but the container can still restrict `chroot`, device creation, or mounts.
- The APT worker needs Python-APT available to its selected interpreter or to `/usr/bin/python3`.
- The host needs GNU tar and the compressor selected for the rootfs archive. ISO builds also depend on the tools used by the supplied ISO stages and image creation scripts.
- Repository and signing-key URLs must be reachable from the build environment.
- The rootfs build does not mount the whole `/proc` or `/sys` filesystems during package installation. It attempts device setup for `/dev`, with file placeholders as a final fallback. Maintainer scripts that require mounted kernel filesystems or working device nodes can fail in restricted containers.

## 2. Repository and package scope

- Each rootfs repository must declare its URL, suite, architecture, components, and signing-key source.
- Repositories in one rootfs build must use the same architecture.
- The fixed minbase and YAML package roots are resolved from the configured APT repositories. If a package or required dependency is unavailable for the selected architecture, the build fails.
- Exclusions apply to the baseline, requested package set, and dependency closure. A build fails if an excluded package is required.
- Factory installs binary packages; it does not build source packages.

## 3. ISO scope

The ISO target requires an external asset directory and an explicit stage list. Factory does not ship distribution build definitions, stages, boot files, or ISO tooling. The current flavor handling supports Mesa and NVOpen.

## 4. Publishing outputs

Factory does not publish rootfs archives or ISO images. The project that supplies the build configuration chooses its release and file hosting services, including any applicable per-file size limits.
