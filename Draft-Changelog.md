This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Large variants are now always handled as flat, and not aligned to themselves, in `vg construct`.
* rGFA files (such as those output by minigraph) can now be imported into vg with `vg convert -g`
* `vg autoindex` can now construct indexes for the `vg mpmap`/`rpvg` transcriptomic pipeline and the `vg giraffe` tool
* Cigar overlaps replaced with *'s and trailing tabs removed to make GFA output more compliant with 1.0 spec.
* GBWT and GBWTGraph construction from GFA input.
* `vg convert` can convert GBWTGraph to other graph formats.
* Fixed typo in the `IntegratedSnarlFinder` test case description
* XG indexes now take somewhat less space (especially those with many paths).
* `vg convert` can output vg paths (that adhere to certain naming conventions) to GFA W-lines with the `-w` option.
* Build should fail less on GCC 10.2.1-1.
* `vg convert` can now output GFA, with selected reference paths written to "rank 0" rGFA tags
* `vg combine` no longer loads graphs as, and writes graph to, protobuf. Also fixed to join id spaces if necessary.
* vg now uses the vgteam fork of SDSL.
* CI now moved to Gitlab and Github Actions.
* `vg autoindex` can now simplify plans with joint recipes
* `IndexRegistry` uses per-instance temp directories
* vg Docker build is now optimized for layer caching
* vg can now build on the `arm64` architecture and pass unit (but not CLI) tests
* Updated to latest vgteam version of the DYNAMIC library
* Converting GFA with P-lines and W-lines into GBWTGraph stores the P-lines under sample name `_gbwt_ref`.
* `vg convert` from GBWTGraph to another graph type stores the threads for a specified sample (default `_gbwt_ref`) as paths.

# New and Updated Submodules

* DYNAMIC, fermi-lite, GBWT, GBWTGraph, GCSA2, gssw, libbdsg, mmmultimap, sdsl-lite, ssw, and xg have been updated.
* mio and atomic_queue have been added.

# Removed submodules




