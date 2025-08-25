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
* `vg giraffe` now has a `--softclip-penalty` flag to reduce alignment scores per-base for softclips
* `vg filter` now has a `-W/--overwite-score` flag to save the scores from `--rescore`.
* `vg filter` now checks to make sure you aren't using `--rescore` or related options when they would do nothing.
* Internal changes in `vg giraffe` to allow multiple presets to potentially share settings.
* Bug fixes for chain transition distance measurement with the zip code tree in `vg giraffe`
* vg now supports Protobuf 30+ and its string view return types.
* `vg mod` now has an `--invert-keep-paths` option to save the complement of path names passed to `--keep-paths`
* `vg giraffe -b hifi` preset now uses a `--max-min-chain-score` of 100
* `vg` now has a `libbdsg` that can run `is_regular_snarl()` on a distance-less distance index.


## Updated Submodules

* gbwtgraph

## New Submodules

## Removed submodules


