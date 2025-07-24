This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg index` now accepts a `-w` option to up-weight nodes to push the top-level chain through them when finding snarls
* Added a warning that path selection options are not compatible with `vg paths -g`
* `vg haplotypes` exits with an error if the snarl decomposition contains a cyclical top-level chain.
* `scripts/check_options.py` now catches if something other than `, ` is between shortform and longform options
* Add option `vg autoindex --no-guessing` to allow force-regenerating indices

## Updated Submodules

* gbwtgraph

## New Submodules

## Removed submodules


