# Overview

Factory is a command-line tool for building rootfs archives and ISO images from user-supplied YAML and ISO assets, and for creating verified snapshots of selected packages from APT repositories.

## 1. Key Features

* Build Debian-based root filesystems with Python-APT, configured repositories, minbase, and selected packages.
* Download selected `.deb` packages and verify them against repository SHA-256 metadata.
* Build ISO images from a rootfs archive and externally supplied stages, files, and tools.
* Configure rootfs archive compression and ISO SquashFS settings through YAML.

## 2. What is Factory?

- **A rootfs builder.** Installs the fixed minbase baseline and the packages selected in the rootfs YAML from its configured APT repositories, then creates a compressed archive.

- **A package snapshot tool.** Reads an APT package index, downloads selected binary packages, and verifies their SHA-256 checksums. The project handles publication using Factory.

- **An ISO builder.** Uses a rootfs archive and the ISO stages, files, and tools supplied by the build configuration to create a bootable image.

## 3. What isn't Factory?

- **A source-package build farm.** Factory installs binary packages from APT repositories; it does not compile Debian source packages.

- **An APT repository or release host.** Factory downloads and builds artifacts but does not publish packages or releases.

- **A hosted build or collaboration service.** Factory runs locally or in CI managed by its users; it does not provide build workers, project hosting, or review queues.

- **A repository of distribution build inputs.** Factory does not include user YAML configurations, package selections, ISO assets, or release workflows.

- **Not a container, runtime, VM hypervisor, Live USB creator, Linux distro, desktop environment, emulator, abstraction layer, or—for the record—proprietary software.**

> [!NOTE]
> We don't know why anyone would think that, but you can never know, so let's clarify.
