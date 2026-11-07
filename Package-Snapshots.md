# Package snapshots

The `snapshot` target fetches selected binary packages from an APT repository. It reads repository metadata rather than guessing package filenames, then checks each downloaded package against the SHA-256 recorded in that package index before placing it in the configured output directory.

## 1. What the snapshot target does

1. Reads the configured suite, component, and architecture.
2. Fetches the compressed package index for that selection.
3. Resolves each requested package name to its package filename and SHA-256 value.
4. Downloads available `.deb` files to temporary files and verifies their contents.
5. Replaces destination files only after verification succeeds, then reports unavailable package names.

The command only downloads packages. Repository publication and any workflow that uses the downloaded packages are managed by the project supplying the snapshot configuration.

## 2. Snapshot configuration

The required snapshot keys and their types are documented in [YAML configuration syntax → Package snapshot document](YAML-Configuration-Syntax#2-package-snapshot-document). `packages` accepts either a list or a string with names separated by whitespace or commas. Architecture qualifiers are ignored when matching index package names. `output_dir` is resolved from the command's working directory.

Package selection files are user-supplied inputs. Factory does not provide distribution-specific selections or defaults.

## 3. Repository and integrity behavior

The snapshot command uses the repository URL, suite, component, and architecture from YAML. It tries the gzip package index and falls back to xz when needed. It verifies package files against the index SHA-256 value. It rejects packages with missing or malformed checksum metadata; a failed download does not replace an existing destination file.
