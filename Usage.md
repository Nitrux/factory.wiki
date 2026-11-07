# Usage

Factory has three command targets: rootfs construction, ISO construction, and package snapshot downloads. Install the project in the Python environment you intend to use for the CLI. The host must also provide Python-APT for the system interpreter used by the APT worker, the archive compressor selected by the rootfs definition, and the tools required by the ISO stages.

## 1. Build a rootfs

Use `factory build --rfs <rootfs-config.yml>`. The command reads the `buildinfo`, package-list, and exclusion sections, then asks APT to create and populate the configured target root. Rootfs builds require effective UID 0 in the build environment. The result is a compressed tar archive whose contents are at the archive's top level.

## 2. Build an ISO

Use `factory build --iso <iso-config.yml>`. The ISO definition points to a rootfs archive, an external ISO asset directory, and an explicit ordered list of stage files. It also controls SquashFS settings. The command verifies remote rootfs checksums before extraction. ISO builds require effective UID 0 and the tools used by the supplied assets and image creation steps.

## 3. Download a package snapshot

Use `factory snapshot <snapshot-config.yml>`. This command does not need root. It reads the configured APT package index, downloads the requested `.deb` files, and verifies their SHA-256 checksums before placing them in the output directory.

## 4. Configuration ownership

Factory does not include distribution build definitions, package selections, release workflows, or ISO stage assets. Keep those inputs in the project that owns the distribution build, and pass their paths to Factory. Rootfs creation, package publication, release creation, and ISO upload can be orchestrated by that project’s local scripts or CI workflow.
