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


## Updated Submodules


## New Submodules


## Removed submodules


