This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

 * `vg gamcompare` now keeps track of whether reads could have possibly been gotten correct, based on there being a truth position for them in the truth set, and excludes reads without a truth from plots and accuracy statistics.
 * vg giraffe no longer produces alignments with deletions on one end
 * Multithreaded path cover / local haplotypes GBWT construction.
 * CI should no longer fail due to truncated FTP download
 * GBZ paper citation link now points to the right place
 * `vg surject` will left align relative to the forward strand most of the time.

## Updated Submodules

* gbwtgraph

## New Submodules

## Removed submodules


