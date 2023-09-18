This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Giraffe can do haplotype sampling automatically if sufficient inputs are provided.
* Simplified `vg giraffe` command line help; full list of options is still available with `-h`.
* Diploid mode for haplotype sampling: first select N haplotypes, then choose the best pair.
* Add ref-path stubbification option -S to vg clip
* `vg validate` now complains about duplicate path names
* vg CI expects only the allocated cores on the Gitlab runners
* vg CI Buildkit docker builds use the local Docker Hub mirror
* `vg convert` option `--no-translation` for converting GBWTGraph to GFA directly without using the node-to-segment translation.
* `vg rna` will not crash when adding transcripts with an intron of length 0
* `vg paths` now supports `-H` for selecting haplotype paths and `-R` for selecting reference paths


## Updated Submodules

* gbwtgraph

## New Submodules

## Removed submodules


