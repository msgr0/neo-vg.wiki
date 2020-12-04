This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* XG indexing now uses the temporary directory also for SDSL temp files.
* New GBWT construction interface in `vg gbwt`.
* `vg mpmap` now can perform multiple spliced alignments on one read and spliced alignments on multiple mappings.
* Update to latest vcflib ("Configure for default, libcurl-using HTSLib config") to get non-x86 support
* Cross building for other architectures is now easier due to the use of `$PKG_CONFIG` for specifying `pkg-config` binary
* SAM/BAM/CRAM TLENs should now match BWA's for identical alignments
* Remove multiple samples with `vg gbwt -R`.
* Mac builds on Catalina no longer fail with a "missing separator" error.
* CIGAR strings in SAM/BAM/CRAM should now consistently coalesce runs of adjacent insertions and deletions.
* Readme no longer encourages using the unsupported GNU GCC build on Mac.
* Spliced multipath alignments are strand consistent and have a more complete representation of variation near splice sites.
* `vg filter` can now work on GAMP files with `-M`, and reads with a given subsequence can be filtered with `-a` and `-A`.
* `vg mod -n` should now work properly when self loops happen at the ends of merged nodes 
* CIGAR strings for spliced surjection from GAM files now have correct intron lengths
* CI now tests macOS 10.15
* vg now uses (and needs!) system Boost for Vowpal Wabbit instead of bundling a subset
* Parallel GBWT merging algorithm in `vg gbwt`.

# New and Updated Submodules

* xg and mmmultimap have been updated.
* gbwt has been updated.
