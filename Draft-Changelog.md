This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Support for the [GBZ format](https://github.com/jltsiren/gbwtgraph/blob/master/SERIALIZATION.md) in `vg gbwt`, `vg convert`, and `vg minimizer`.
  * `vg gbwt`: GBWT + GBWTGraph <-> GBZ
  * `vg convert`: GBZ -> other graph types
  * `vg minimizer`: As an alternative to GBWT + graph
* `vg convert` outputs HashGraph instead of VG by default.
* GBWT / GBWTGraph / GCSA2 structures are serialized as bare files for better compatibility with external tools.

# New and Updated Submodules

* gbwt, gbwtgraph, and sdsl-lite have been updated.

# Removed submodules



