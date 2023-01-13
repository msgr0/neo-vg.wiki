This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

 * Long read Giraffe codepath now falls back to non-GBWT alignment for very long tails, which is slow but at least tends to finish
 * Long read Giraffe codepath refuses to use Dozeu for tails, because the tails are very long and Dozeu will clobber the stack when given a long alignment
 * More knobs have been added to long read Giraffe to tweak what inter-pre-cluster connections are sent to reseeding, and what chains are actually made into alignments
 * `vg stats` now reports on time-usage information in GAM files if available
 * Wiki tutorial on programming with `libbdsg` and `gbwtgraph` is now under CI test.
 * Rescue alignment in `vg giraffe` paired-end mode should no longer decide it rescued off of the wrong alignments 
 * GAMP files no longer lose the "secondary" annotation when converted to GAM

## Updated Submodules

`libbdsg`

## New Submodules

## Removed submodules


