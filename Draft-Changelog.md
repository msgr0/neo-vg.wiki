This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg surject` now supports GAF input with `-G`.
* `vg surject` can now take GAMP files from `vg mpmap` as input with `-m`
* `vg surject` is now substantially faster
* `vg mpmap` can now toggle between output formats (including single path and linear formats) with a single option. Some command line arguments have changed semantic meaning.
* Divided handles with reversing self-edges no longer drop the edge.
* New path cover GBWT defaults: n = 64 for local haplotypes and 16 otherwise.
* Giraffe now properly sets paired end read cross-references
* `vg deconstruct` includes new option `-a` to process every snarl (instead of just top-level snarls)
* `vg mpmap -m` now correctly removes the full length bonus from reported scores
* -lpthread and -lm can be linked dynamically again
* Base quality-adjusted scoring now adjusts the full length bonus.
* Updated with less-patched Raptor dependency
* `vg convert` calls with `-g` as the last option will now convert to the correct format, not always Protobuf
* `vg msga` handles terrible alignments better.


# New and Updated Submodules

* `libvgio`, `raptor`, `dozeu`, and `vcflib` have been updated.
* `htslib` has been removed. We now use the HTSlib from vcflib.

