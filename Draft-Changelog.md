This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

 * Added `vg giraffe --haplotype-sampling` to automatically count kmers and haplotype-index and haplotype-sample the graph. Make sure to have [kmc](https://github.com/refresh-bio/KMC?tab=readme-ov-file#kmc) installed. Providing either a `--kff-name` or `--haplotype-name` will now also trigger generation of the other. To do one-reference sampling, continue to use `--set-reference`. To do non-diploid sampling with a certain number of haplotypes, use `--no-diploid-sampling` and `--num-haplotypes`.
* `vg giraffe` will no longer claim to be guessing a GBZ file you definitely told it to use
* `vg paths -u` fixed to use use reference path to help root the integrated snarl finder.
* `vg gbwt` option `--gbz-v1` for writing GBZ version 1 for compatibility with older tools
* Remove broken `vg paths --extract-vg` option which would extract a partial Protobuf graph file in a way so poorly explained as to be unusable.

## Updated Submodules

## New Submodules

## Removed submodules


