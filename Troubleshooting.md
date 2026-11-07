# Troubleshooting

## 1. YAML and repository configuration

### 1.1 A rootfs document is rejected before APT starts

Check that the document has a `buildinfo` mapping, a `buildinfo.distrorepo` list, and a non-empty top-level `base` or `packages` list. The optional `exclude` value must be a list of package names.

### 1.2 APT cannot update or authenticate a repository

Check the repository URL, suite, architecture, and components. Confirm that exactly one signing-key source is configured and that the key matches the repository's signed metadata. A local `keyring` path is resolved from the rootfs YAML file's directory.

### 1.3 A package has no install candidate

The package may be absent from the configured suite or component, unavailable for the selected architecture, or excluded by an APT pin. Check the repository metadata and package selection before changing the mirror or suite.

## 2. Package exclusions

If APT reports that an excluded package was selected or cannot satisfy dependencies, inspect the requested packages and their required dependency closure. Remove the conflicting exclusion, or choose a package set that doesn't require it. Factory does not silently override an exclusion.

## 3. Container permissions

The rootfs builder creates static device nodes when possible, then tries individual device binds, and finally creates placeholder files when the container blocks both methods. It does not mount `/proc` or `/sys` for the APT transaction. A package maintainer script that requires those kernel filesystems or functional device nodes may fail. UID 0 inside a rootless container does not grant capabilities that the runtime has removed.

If a previous build left mounts below the marked rootfs, Factory attempts to unmount stale `/dev`, `/proc`, and `/sys` mounts before replacing it. If the container refuses cleanup, unmount the reported path in the same mount namespace before retrying.

## 4. Host Python and tools

### 4.1 The CLI cannot import Python-APT

When its own interpreter cannot import `apt`, Factory tries `/usr/bin/python3`. Install the system `python3-apt` package for that interpreter and confirm it imports the `apt` and `apt_pkg` modules.

### 4.2 A compressor or ISO tool is missing

Install the compressor selected in the rootfs YAML. For ISO builds, confirm the external asset directory contains the host dependency stage when `prepare_host` is enabled, or install the required tools before disabling it. LZ4 compression levels require support in the installed `mksquashfs` binary.

## 5. ISO input and stage selection

A remote rootfs needs a valid 64-character SHA-256 value or a reachable checksum sidecar. Check that `iso.data_dir` resolves to an asset tree with the required files, and that every `iso.stages` entry matches a stage file there. Stage names cannot be repeated or refer to the separate host dependency stage. See [YAML configuration syntax → ISO document](YAML-Configuration-Syntax#4-iso-document) for details.
