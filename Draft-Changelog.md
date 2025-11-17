This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Minor formatting improvements in README
* Fix bug in distance indexing where there weren't enough bits per int to represent all values
* Add more softclip statistics to `vg stats`
* `vg inject` now has the option `--allow-missing-contig`/`-a` which treats reads mapped to missing contigs as unmapped instead of erroring (Resolves #4613)
* Warn in `vg snarls` when `-l`, `-o`, or `-a` is used without `--traversals`
* Make helptext for `vg index --snarl-limit` match reality
* Minimizer index changes:
  * New version of the minimizer index. **Existing indexes must be rebuilt.**
  * Fixes for `vg minimizer` and `autoindex` after the `--rec-mode` changes (`vg minimizer` no longer fails to save oversized zipcode references).
  * The index now knows the type of the payload stored with each hit.
  * A `--rec-mode` also knows the path name fields used to identify haplotypes.
* Fix bug causing `vg pack -d -e` crash.
* `vg describe` subcommand for identifying and describing files based on header information.
* Create utility functions for basic parsing/validity checks, and use them in subcommands + `src/index_registry.cpp`
    * At least attempt to enforce the use of some new standardized parsing/validity functions
    * Create utility functions `info()`, `warn()`, and `error()` for pretty error/warning printing (also exposed by a `Logger` object) and use them in subcommands + `src/index_registry.cpp`
* Fix two broken tests in `test/t/03_vg_view.t`
* Changes to GAF output:
    * Header lines starting with `@`. **All tools reading GAF files must be updated to handle headers.**
    * Unaligned sequences are preserved as insertions aligned to an empty target path.
* `libhandlegraph` versions have been re-synced
* `deconstruct -f` option to write fasta file of off-reference sequence, as well as a tsv table describing its locations
* `vg giraffe` will again use path payloads from the minimizer index
* If `vg index --snarl-limit` has a threshold equal to a snarl's size, it no longer counts as an oversized snarl
* Hint to the user what value they might need to increase `--snarl-limit` to
* `vg snarls -w` option added to specify node weights (similar to `index -w`)
* `vg call` and `vg deconstruct` now use reference-guided snarl decomposition by default. 
* `vg clip`, `vg simplify` and `vg stats` now use reference information when applicable/available during snarl computation.
* Empty string SAM tags can now be parsed when embedded in GAM records.
* `vg surject -p` now works on haplotype paths (with their `#0`, `#1` etc. fragment numbers) in a GBZ.
* vg manpage generator now includes `vg combine`
* In `vg giraffe` chaining mode, don't bother calculating DP matrix size if a conservative/minimal size estimate would exceed the maximum threshold
* Put long read giraffe preprint link in README for citation
* Remove [duct tape](https://github.com/vgteam/vg/pull/4715) by reordering snarl ranks, which **breaks previous distance indexes**

## Updated Submodules

* gbwtgraph
* libhandlegraph
* libvgio
* sdsl-lite
* libbdsg

## New Submodules

## Removed submodules


