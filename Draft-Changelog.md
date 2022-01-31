This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* JSON GAM quality string representation of base64-encoded PHRED+0 is now under test
* `vg deconstruct` now uses OMP tasks instead of nested parallel sections, which caused problems keeping threads caches straight. 
* `vg giraffe --output-basename` is respected again 
* Multithreaded GBWT / GBZ construction from GFA in `vg gbwt`.
* Multithreaded GBZ / GBWTGraph to GFA conversion in `vg convert`.
* `make clean` now works on submodules that lack top-level Makefiles
* vg now builds with GCC 11
* `vg giraffe --named-coordinates` can produce GAM output with positions in the space of the input GFA, for indexes produced from a GFA with `vg autoindex`.
* CI jobs that use Docker builder deployment now stop early if they don't see it.
* `vg autoindex` supports `--gbwt-buffer-size` to increase the buffer size for indexing long haplotypes.
* `vg snarls` now supports `--named-coordinates` for reporting snarls and snarl traversals in input GFA coordinates.

# Updated Submodules

* gbwt
* gbwtgraph
* libhandlegraph
* libvgio
* sdsl-lite

# New Submodules

# Removed submodules



