This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release
 * Mac CI now runs on MacOS 12
 * `uniform_int_distribution` unit tests no longer hang on MacOS 12
 * `vg giraffe` can now `--align-from-chains` to do long-read alignments
 * Makefile now supports `make bin/unittest/<test_file_name>` to build a dynamically-linked binary for just one file of unit tests, for faster iteration.
* `-c` option added to `vg depth` path coverage in order to count each time a path steps on a position. By default `vg depth` continues to only count each path once

# Updated Submodules

# New Submodules

# Removed submodules


