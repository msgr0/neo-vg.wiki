This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Giraffe now properly sets paired end read cross-references
* No longer crashes when converting GFAs that lack a header line
* GAF support in `vg paths`
* GAF support in `vg augment`
* `vg mpmap` can now produce spliced alignments when using the `rna` preset
* `vg gampcompare` now handles spliced GAMP files correctly
* Build an r-index with `vg gbwt`.
* `vg snarls -e` will output a traversal for every embedded path through each snarl, regardless of snarl complexity
* Refactored `vg gbwt`.
* Fixed a rare `GaplessExtender` bug.
* Use the same temp directory for all submodules in `vg index`.
* Faster parallel GAF input streaming, especially in `vg pack`.
* `vg surject` now supports GAF input with `-G`.
* Divided handles with reversing self-edges no longer drop the edge.
* New path cover GBWT defaults: n = 64 for local haplotypes and 16 otherwise.


# New and Updated Submodules

* `libvgio` has been updated.
* `gfakluge` has been updated.
* `gbwt` has been updated.
* `gbwtgraph` has been updated.
