This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg index` now accepts a `-w` option to up-weight nodes to push the top-level chain through them when finding snarls
* Added a warning that path selection options are not compatible with `vg paths -g`
* `vg haplotypes` exits with an error if the snarl decomposition contains a cyclical top-level chain.
* `scripts/check_options.py` now catches if something other than `, ` is between shortform and longform options
* Add option `vg autoindex --no-guessing` to allow force-regenerating indices
* Lookup of regions within paths that are themselves subpaths (like `Stella_v1p1#0#Chr4__Stella_v1p1[11578420-11580540]:0-100`) should now work again.
* Add errors when using incompatible options in `vg depth`
* SAM-style tags are no longer lost on unmapped reads during surject
* vg's vcflib build will now use the default `python3` instead of the latest installed Python (which might not have its headers)
* Add `nodes` as a `vg filter --tsv-out` field option; prints a comma-separated list of nodes traversed by the read's path

## Updated Submodules

* gbwtgraph

## New Submodules

## Removed submodules


