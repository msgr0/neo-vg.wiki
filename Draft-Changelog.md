This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg sim` no longer crashes on graphs with 1-node cycles
* `vg autoindex` can identify haplotypes specified as P-lines in a GFA
* Set reference samples in GBWT or GBZ with `vg gbwt` option `--set-reference`.]
* `vg rna` no longer projects transcripts twice onto a reference given by `RS` tag in a GFA
* `vg rna` assigns unique names to twice-projected transcripts on cyclic haplotypes
* GBWT construction automatically increases buffer size if the paths are too long.
* In `vg haplotypes`, the default number of candidates for diploid sampling is now 32.
* `vg giraffe` now explains that `--named-coordinates` works for GAF output
* `libvgio` now uses quoted includes internally
* vg's README now [prominently lists some recommended papers to cite](https://github.com/vgteam/vg#citing-vg) when using parts of `vg` in your work

## Updated Submodules

* gbwt

## New Submodules

## Removed submodules


