# ISO builds

The ISO target turns a rootfs archive into a bootable Nitrux ISO. It verifies a remote rootfs checksum before extraction, runs the selected packaged stages in their YAML order, creates a SquashFS filesystem, and invokes the packaged ISO tooling. The supported flavors are Mesa and NVOpen.

## 1. Rootfs input

The ISO YAML selects one local archive path or one HTTP(S) download URL. A local archive may include a SHA-256 value. A remote archive must include either a SHA-256 value or the URL of a checksum sidecar. The checksum is checked before the archive is extracted.

Paths in the ISO definition, including a local rootfs archive, the output directory, and the optional temporary work directory, are resolved from the ISO YAML file's directory. The final output directory receives the image, SHA-512 checksum, bootstrap log, package build lists, and any generated variable-data archives.

## 2. Flavor and stage order

`iso.flavor` selects `mesa` or `nvopen`. The flavor is passed into the chroot stage environment. NVOpen stages enable the NVIDIA repository and driver-specific packages, services, modules, and initramfs checks. Mesa keeps those NVOpen-only changes disabled.

`iso.stages` is an ordered list of stage names shipped in the nx-bootstrap package. The default sequence covers repository setup, system package changes, bootloader and kernel installation, Nitrux configuration, and final checks. The host dependency installer runs separately when `iso.prepare_host` is enabled; it is not a selectable chroot stage. YAML can select or reorder packaged stages, but it cannot define new shell stages.

## 3. SquashFS settings

The `iso.squashfs` mapping controls the compressor, compression level, block size, and memory limit passed to `mksquashfs`. Supported compressors are zstd, xz, gzip, lzo, and lz4. Each compressor has its own supported level range; xz does not take a level, and LZ4 levels require the corresponding `mksquashfs` support. The complete key reference is in [YAML configuration syntax → SquashFS keys](YAML-Configuration-Syntax#32-squashfs-keys).

## 4. Host and output requirements

ISO builds require effective UID 0 and the host tools used by the chroot runner, SquashFS builder, signed-boot checks, and ISO authoring scripts. By default, `prepare_host` runs the packaged dependency stage. Set it to `false` when those tools have already been installed.

GitHub Release assets have a 2 GiB per-file limit. The rootfs release workflow checks the rootfs archive against that limit. ISO images larger than the limit must be uploaded to a host that accepts larger files.
