# Usage

nx-bootstrap has three command targets: rootfs construction, ISO construction, and package snapshot downloads. Install the project in the Python environment you intend to use for the CLI. The host must also provide Python-APT for the system interpreter used by the APT worker, the archive compressor selected by the rootfs definition, and the tools required by the ISO stages.

```bash
pipx install .
```

## 1. Build a rootfs

Use `nx-bootstrap build --rfs <rootfs-config.yml>`. The command reads the `buildinfo`, package-list, and exclusion sections, then asks APT to create and populate the configured target root. Rootfs builds require effective UID 0 in the build environment. The result is a compressed tar archive whose contents are at the archive's top level.

## 2. Build an ISO

Use `nx-bootstrap build --iso <iso-config.yml>`. The ISO definition points to a rootfs archive, selects the ISO flavor and packaged stages, and controls SquashFS settings. The command verifies remote rootfs checksums before extraction. ISO builds require effective UID 0 and the tools used by the ISO stage runner and image creation steps.

## 3. Download a package snapshot

Use `nx-bootstrap snapshot <snapshot-config.yml>`. This command does not need root. It reads the configured APT package index, downloads the requested `.deb` files, and verifies their SHA-256 checksums before placing them in the output directory.

## 4. Rootfs release workflow

The repository's `nx-bootstrap` GitHub Actions workflow is manually dispatched with a release tag. It downloads the configured amd64 and arm64 package sets, replaces matching packages in the Nitrux Packagecloud repository, builds the rootfs archive, creates a SHA-256 sidecar, checks the archive against GitHub's per-asset size limit, and attaches both files to a GitHub Release. The workflow requires the `PACKAGECLOUD_TOKEN` repository secret.

ISO creation is a separate operation. It reads a rootfs archive, normally one obtained from a release, and writes the ISO and its build records to the configured output directory.
