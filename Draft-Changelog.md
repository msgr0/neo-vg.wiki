This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Large variants are now always handled as flat, and not aligned to themselves, in `vg construct`.
* rGFA files (such as those output by minigraph) can now be imported into vg with `vg convert -g`
* Cigar overlaps replaced with *'s and trailing tabs removed to make GFA output more compliant with 1.0 spec.
* GBWT and GBWTGraph construction from GFA input.
* `vg convert` can convert GBWTGraph to other graph formats.
* Fixed typo in the `IntegratedSnarlFinder` test case description

# New and Updated Submodules

* GBWT and GBWTGraph have been updated.

# Removed submodules




