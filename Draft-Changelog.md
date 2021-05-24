This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg call -a` fixed to not include redundant base at beginning of alleles
* "path end" field corrected in GAF output
* VG now supports ARM Macs.
* `vg recalibrate` has been removed (deprecated since 1.30.0).
* `vg find` kmer output also lists samples/phases for the matching haplotypes.
* `vg`'s GAF parser now reads `cg` cigar strings when no `cs` cigars found so, for example, `vg pack` can now properly load a GAF from `GraphAligner`.
* `vg gbwt -R` now removes multiple samples correctly.
* `vg deconstruct` can more easily use reference paths (or subpaths) from the GBWT
* `vg mcmc` now accepts non-`vg::VG` graphs as input
* `vg deconstruct` fixed to not write sites with no alt alleles when genotyping with a gbwt

# New and Updated Submodules

* libvgio
* GBWT, GBWTGraph, GCSA2, DYNAMIC, and vcflib have been updated.
* HTSlib and tabixpp have been added as direct submodules (used to be under vcflib).

# Removed submodules

* Vowpal Wabbit has been removed.


