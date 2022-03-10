This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* CI now uses Toil compatible with Pip 22.
* `FlatFileBackTranslation` should no longer mistake nonzero offsets for the reverse strand
* GSSW regressions have been fixed
* Fixed a rare bug in `vg mpmap`'s spliced alignment routine.
* `vg giraffe` can now produce GAF using GFA segment name coordinates.
* Ambiguous soft-clipping edge case better handled by gam/gaf conversion and parsing
* Clean up some nonsense "error" messages in `vg clip`
* `vg sim` no longer annotates reads with positions along synthesized haplotype paths
* `vg sim` supports the `--multi-position` option of `vg annotate`, for annotating simulated reads with path positions per node.
* `vg autoindex` now doesn't throw out graph paths when subsampling a GBWT
* `vg gbwt` has a `--pass-paths` option to use paths from a passed-in graph when computing a path cover or local haplotype cover GBWT.
* `vg sim` can now simulate from a set of HSTs in a pantranscriptome from `vg rna`
* Fixed intermittent crashes in the `autoindex` pipeline for `mpmap`
* Fixed a rare bug in `vg mpmap`'s spliced alignment routine
* GAM-space back translation with cycles is now under test
* `vg giraffe` can now annotate reads with coverage by minimizers that gave rise to correct seeds.
* `vg giraffe` correctness-tracking position comparison now has acceptable algorithmics
* vg no longer drops the ends of some SAM record lines when producing large SAM files
* Position-indexed overlays used when loading graphs like GBZ should now build faster, in parallel
* Static builds no longer attempt to load libdebuginfod dynamic library (and thus no longer can crash at startup when doing so)


# Updated Submodules

# New Submodules

# Removed submodules



