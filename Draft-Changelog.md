This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Giraffe will no longer cut nodes wrong when anchoring an extracted subgraph's end on the reverse strand of the same node as its start
* Giraffe will make fewer tips, by enforcing path length strictly for connecting subgraph extraction. Dagification will still produce tips that will still be trimmed.
* `vg giraffe` will no longer confuse the two orientations of single bounding nodes when aligning between positions, a source of invalid alignments.
* New `vg align --between POS,POS` feature for manually exercisign the align-between-positions code used by `vg giraffe`.
* vg now only builds required parts of `vcflib`




## Updated Submodules

* gcsa2, gbwtgraph

## New Submodules

## Removed submodules


