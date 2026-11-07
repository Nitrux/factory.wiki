# Overview

Factory is a Python command-line tool for assembling Debian-based root filesystems and building ISO images. Users provide build definitions for APT repositories, package selections, exclusions, archive settings, and ISO stages. The tool uses Python-APT to work with APT metadata and package transactions inside the target root filesystem.

The rootfs, package snapshot, and ISO targets share one installable project and CLI. Build definitions, package selections, release workflows, and ISO assets remain with the project that supplies them.

## 1. Key features

- Select repository URLs, suites, components, architectures, and signing keys through YAML.
- Install a fixed minbase baseline, then add the package list declared by the rootfs definition and its required dependencies.
- Exclude packages from the baseline or dependency closure; fail when APT cannot honor an exclusion.
- Download selected Debian binary packages and verify them against SHA-256 metadata in the package index.
- Create rootfs archives with selectable compression and compression levels.
- Build ISO images from an externally supplied asset directory and ordered stage list.
- Download selected Debian packages for use by external repository and release workflows.

## 2. What is Factory?

### 2.1 Rootfs builder

The rootfs target creates a target directory, installs the signing keys and APT sources declared by the YAML, and refreshes the target's package indexes. It downloads and extracts the fixed bootstrap runtime so package scripts can run, then uses APT to configure minbase. The YAML package list is installed in a separate APT transaction. APT resolves required dependencies from the configured repositories; it disables recommendations and suggestions. The completed root filesystem is archived for later use by the ISO target.

### 2.2 Package snapshot tool

The snapshot target reads a repository's compressed package index, locates the selected binary packages, downloads them, and verifies each download against the SHA-256 value in that index. It writes the packages to the configured output directory. The command downloads packages; the configured external workflow handles publication.

### 2.3 ISO builder

The ISO target reads a local rootfs archive or downloads one with a required SHA-256 checksum. It extracts the archive, runs the requested stage scripts from the supplied asset directory, creates the SquashFS filesystem, and produces the bootable ISO and checksum files. Factory does not provide the stage scripts, boot files, or image-authoring tools.

## 3. What isn't Factory?

- **A source-package build farm.** Factory consumes binary packages from APT repositories; it does not compile Debian source packages.
- **A repository host.** The snapshot command downloads package files. Publishing to APT repositories or release services is outside Factory.
- **A hosted collaboration service.** The CLI runs on a local host or a runner. It does not provide project hosting, build workers, access control, or review queues.
- **A hosted build service.** Factory runs on a local machine or a CI runner configured by its user; it does not provide build workers, project hosting, or artifact publication.
- **A replacement for the APT repository itself.** APT uses the repository metadata and signing keys declared in the rootfs YAML to find and authenticate packages.
