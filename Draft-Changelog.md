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

# New and Updated Submodules

