This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Multipath alignments from `vg mpmap` are more decomposable in tails near soft clip
* Giraffe does not attempt rescue if it would be too slow.
* `vg gamcompare` can use distances from a distance index instead of path position annotations.
* Fix bug in `vg chunk -T` where input path ranges were incorrectly used to find subgraph size.
* Fix GAF parsing bug that caused memory explosion for long paths.
* Fix `vg augment -B` to not initialize packer object unnecessarily.
* `surject` joins `deconstruct` in supporting [vg subpath naming](https://github.com/vgteam/vg/blob/f8efd32416e973c9c8c8409499ce29e78138b267/src/path.hpp#L49-L57), but path lengths must come from `--ref-paths` in order to be valid in the output header.
* `deconstruct` AT INFO field fixed to have `Number=R` instead of `A`
* `vg mpmap` has improved sensitivity for detecting spliced alignments and ability to use genome-derived splicing statistics for non-humans
* `vg surject -S` no longer crashes if it decides that a deleted/spliced segment is too long to realign.
* `vg autoindex` can handle VCFs that list contigs for which there are no variants
* Giraffe now shuffles tied top read mapping candidates like mpmap and map, to avoid arbitrary biases
* `vg sim` now produces more realistic RNA-seq fragment length distributions.
* `libbdsg` dependency should no longer sometimes fail to build on a clean checkout due to missing `mio/mmap.hpp`\
* Tail alignments can no longer skip read sequence completely when alignment would be too large
* Giraffe progress reports now include fragment length distribution information
* Giraffe can now find `.giraffe.gbz` GBZ files automatically.
* `vg pack` gets new `-s` option to ignore first and last N bases of reads. `-s 5` works well in practice for SV genotyping.
* `vg call` default parameters re-tuned to work a bit better on complex graphs. An extra filter for completely unsupported breakpoints is added to increase precision.
* `libvgio` now uses a simpler CMake build
* `vg call -e` now works again
* CI testing now uses Toil 5.4.0

# New and Updated Submodules

* `libbdsg` and `libvgio` have been updated.

# Removed submodules



