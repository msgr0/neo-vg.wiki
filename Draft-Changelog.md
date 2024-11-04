This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Changed the protocol of the `elfutils` submodule from git:// to https://
* Set snarl distance to 0 in path normalizer now that distance index is fixed.
* GCSA indexing now checks for I/O errors on temporary kmer files.
* `make get-deps` can no longer demand you set a timezone even when `DEBIAN_FRONTEND=noninteractive` in the calling shell.
* `vg chunk` can now reference-index particular haplotype paths when requested.
* `vg paths -o` added to apply a `ReferencePathOverlayHelper` before looking at the paths.
* Mac CI now uses macOS 15 base image.
* `source_me.sh` is no longer needed.
* fix validate bug on protobuf graphs
* `vg surject --prune-low-cplx` should no longer assess different contexts for different orientations of the same read, and should properly detect short tail anchors.
* `sublinear-Li-Stephens` now builds with the same compiler as the rest of the vg build
* `vg rna` can now output a haplotypes GBWT with node IDs matching the spliced graph

## Updated Submodules

## New Submodules

## Removed submodules


