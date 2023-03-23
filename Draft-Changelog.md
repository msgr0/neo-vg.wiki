This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

 * `vg sim` and `vg stats -a` sped up for GBZ input
 * Giraffe now uses the watchdog to detect slow reads
 * `vg construct` should no longer fail assertions and will instead report errors.
 * `vg construct` now handles IUPAC codes in the reference as Ns even if they are covered by symbolic structural variants
 * Faster haplotype sampling with `vg haplotypes`.
 * `vg stats -a` also outputs statistics on alignment scores and mapping quality.
 * `vg giraffe` should no longer crash if the distance index is read-only.
 * `vg rna` now supports the GBZ format for the input graph and haplotypes (new option `--gbz-format`).
 * `vg convert` now defaults to PackedGraph instead of HashGraph if no output format selected.
 * New option `vg clip -s` to remove stubs (dangling nodes not on ref path) 
 * `vg call` and `vg deconstruct` now only apply node ID translation from GBZ inputs if new `-O` is used.
 * `vg surject` will now enforce that the reads it is surjection actually were mapped against the graph you are surjecting against. Right now it checks node IDs and lengths. You can turn this off with `-V`/`--no-validate`.
 * `vg gbwt` now accepts a `-I`/`--gg-in` option, which lets you load a `.gg` file and a `.gbwt` file and combine them into a `.gbz` graph.
 * `vg validate` now accepts a `-A`/`--gam-only` option which will validate only the provided alignment's agreement with the graph, and not the graph itself.
 * The `vg surject`/`vg giraffe` `error: couldn't identify a path corresponding to surjected read` error message has been improved to dump more information about the offending read and path.
 * When selecting paths to surject to, a warning will now be printed if the user asks for a path with a `[]`-enclosed subrange at the end. The base path name without the `[]` subrange coordinates should usually be used instead, because that is the space in which the SAM/BAM output will have its coordinates specified.
 * The `vg surject` `Graph does not have a path named` error message should now no longer print pointer values, and is extended to explain a bit more about subpaths.


## Updated Submodules


## New Submodules


## Removed submodules


