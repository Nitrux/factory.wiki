# ISO builds

The ISO target turns a rootfs archive into a bootable ISO using an asset directory supplied by the build configuration. It verifies a remote rootfs checksum before extraction, runs the selected stage files in YAML order, creates a SquashFS filesystem, and invokes the supplied ISO tooling. The current flavor values are Mesa and NVOpen.

## 1. Rootfs input

The ISO YAML selects one local archive path or one HTTP(S) download URL. A local archive may include a SHA-256 value. A remote archive must include either a SHA-256 value or the URL of a checksum sidecar. The checksum is checked before extracting the archive.

Paths in the ISO definition, including a local rootfs archive, the output directory, and the optional temporary work directory, are resolved from the ISO YAML file's directory. The final output directory receives the image, SHA-512 checksum, bootstrap log, package build lists, and any generated variable-data archives.

## 2. Flavor and stage order

`iso.flavor` selects `mesa` or `nvopen`. The flavor is passed into the chroot stage environment. NVOpen stages enable the NVIDIA repository and driver-specific packages, services, modules, and initramfs checks. Mesa keeps those NVOpen-only changes disabled.

`iso.data_dir` points to the external asset tree used for the build. `iso.stages` is a required ordered list of stage filenames found in that tree. Factory does not provide default stages or interpret their distribution-specific behavior. When `iso.prepare_host` is enabled, the asset tree must also provide the host dependency stage; it runs separately and is not selectable as a chroot stage.

## 3. SquashFS settings

The `iso.squashfs` mapping controls the compressor, compression level, block size, and memory limit passed to `mksquashfs`. Supported compressors are zstd, xz, gzip, lzo, and lz4. Each compressor has its own supported level range; xz does not take a level, and LZ4 levels require the corresponding `mksquashfs` support. The complete key reference is in [YAML configuration syntax → SquashFS keys](YAML-Configuration-Syntax#32-squashfs-keys).

## 4. Host and output requirements

ISO builds require effective UID 0 and the host tools used by the chroot runner, SquashFS builder, signed-boot checks, and ISO authoring scripts. By default, `prepare_host` runs the host dependency stage supplied in the asset tree. Set it to `false` when those tools have already been installed.

File hosting limits depend on the service used by the project that publishes the rootfs or ISO. Factory writes build outputs to the configured output directory and does not publish them.
