# Overview

nx-bootstrap is a Python command-line tool for assembling Debian-based root filesystems and building Nitrux ISO images. Its build definitions describe APT repositories, package selections, exclusions, archive settings, and ISO stages. The tool uses Python-APT to work with APT metadata and package transactions inside the target root filesystem.

The project also contains the package snapshot workflow previously maintained by RepoSnap and the ISO stage tooling previously maintained by iso-tool. The rootfs, snapshot, and ISO targets now share one installable project and CLI.

## 1. Key features

- Select repository URLs, suites, components, architectures, and signing keys through YAML.
- Install a fixed minbase baseline, then add the package list declared by the rootfs definition and its required dependencies.
- Exclude packages from the baseline or dependency closure; fail when APT cannot honor an exclusion.
- Download selected Debian binary packages and verify them against SHA-256 metadata in the package index.
- Create rootfs archives with selectable compression and compression levels.
- Build Mesa or NVOpen ISO images by running an ordered selection of packaged stages.
- Run the rootfs package snapshot and release workflow through GitHub Actions.

## 2. What is nx-bootstrap?

### 2.1 Rootfs builder

The rootfs target creates a target directory, installs the signing keys and APT sources declared by the YAML, and refreshes the target's package indexes. It downloads and extracts the fixed bootstrap runtime so package scripts can run, then uses APT to configure minbase. The YAML package list is installed in a separate APT transaction. APT resolves required dependencies from the configured repositories; recommendations and suggestions are disabled. The completed root filesystem is archived for later use by the ISO target.

### 2.2 Package snapshot tool

The snapshot target reads a repository's compressed package index, locates the selected binary packages, downloads them, and verifies each download against the SHA-256 value in that index. It writes the packages to the configured output directory. The command downloads packages; publication is handled by the configured external workflow.

### 2.3 ISO builder

The ISO target reads a local rootfs archive or downloads one with a required SHA-256 checksum. It extracts the archive, runs the requested packaged stage scripts in order, creates the SquashFS filesystem, and produces the bootable ISO and checksum files. The shipped stages are Nitrux build stages, with Mesa and NVOpen behavior selected by the ISO flavor.

## 3. What isn't nx-bootstrap?

- **A source-package build farm.** nx-bootstrap consumes binary packages from APT repositories; it does not compile Debian source packages.
- **A repository host.** The snapshot command downloads package files. Packagecloud and GitHub Releases in the included Actions workflow are separate publishing services.
- **A hosted collaboration service.** The CLI runs on a local host or a runner. It does not provide project hosting, build workers, access control, or review queues.
- **A general-purpose ISO authoring framework.** The ISO stage names select scripts shipped in the nx-bootstrap package. YAML can choose their order, but it does not supply arbitrary shell scripts.
- **A replacement for the APT repository itself.** APT uses the repository metadata and signing keys declared in the rootfs YAML to find and authenticate packages.
