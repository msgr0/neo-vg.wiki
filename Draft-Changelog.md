This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Multipath alignments have correct copy and move operators
* `vg annotate -m` can annotate reads with a path position for each Mapping to a node
* `vg annotate` now actually respects passed search limit (`-l`)
* Align promising partial extensions in Giraffe.
* `gampcompare` now returns the correct distances with the `-d` option
* `vg mpmap -a` now agglomerates  multipath alignments into a single disconnected alignment (`-a` no longer controls the maximum alignments through a snarl)
* `mpmap`s MAPQ now incorporates multiplicities from cluster and alignment hard caps
* `vg depth` now supports GAF input
* "no sequence" mode using `vg view -du` where the node sequence is replaced by its size, e.g. to visualize large graphs with dot
* `vg sim -E` now produces correct positions in single-end simulations
* `vg gampcompare` output now includes a column to indicate if a read was mapped
* `vg surject -S` no longer produces occasional malformed BAM records
* Improved heuristic for choosing the extensions to align in Giraffe.
* New option `-a` for `vg call` includes `0/0` calls. It can help compare and merge VCFs from multiple samples called against the same graph.
* `vg mpmap -a` no longer crashes on read pairs that fail to find a consistent pair of mappings

# New and Updated Submodules

