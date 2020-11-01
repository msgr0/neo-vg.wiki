This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

**NOTE TO RELEASER: fix the libbdsg tutorial not to ask for `vg view --extract-tag` as it will no longer work and is no longer necessary after this release.**

* XG indexing now uses the temporary directory also for SDSL temp files.
* New GBWT construction interface in `vg gbwt`.
* `vg mpmap` now can perform multiple spliced alignments on one read and spliced alignments on multiple mappings.

# New and Updated Submodules

* xg and mmmultimap have been updated.
* gbwt has been updated.
