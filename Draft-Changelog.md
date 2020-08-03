This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg gbwt -a` adds a path cover of components without haplotypes to an existing GBWT. This resolves the Giraffe issue with a large number of incorrect mapq 60 reads in some graphs with the full GBWT.
* New seeding algorithm targeted at miRNA
* More flexible build system
* Pangenome ontology now has linkZoomLayer
* Synchronized semantics for OVERLAP_THRESHOLD
* Chopping with `mod -X` changed to run natively on handle graphs
* `vg stats` -F prints graph format
* Major `vg index` refactor.
* Always build GBWT from a single graph with a single thread source (VCF, GAM, GAF, paths).
* Index embedded paths as samples instead of contigs with `vg index` option `--paths-as-samples`.
* Correct names for long options in `vg gbwt`.
* Ignore metadata in empty indexes when merging GBWTs.
* add vg stats -D option to print degree distribution
* GAM/GAF I/O code moved into libvgio
* Ability to specify contig ploidy in vg sim
* Alignment with dozeu can now handle large full length bonuses without crashing
* dozeu is now non-x86 compatible.
* Made match pruning in mpmap less aggressive for very short reads
* mpmap can now use the distance index's algorithm for rescue graph extraction
* mpmap now can use the distance index in place of a snarl manager to guide the structure of multipath alignments
* Better `vg map` error message when xg input not found
* GBWT construction from GAM/GAF is faster and handles duplicate read names correctly.
* `vg sim` can now output a table of the path positions that reads were simulated from
* Added a subcommand `gampcompare` to evaluate mapping correctness of multipath alignments
* libvgio now only tries to find Protobuf once
* Memory should no longer blow up in `mpmap` on splice-abundant graphs
* GaplessExtender returns all non-overlapping full-length extensions.
* The statistic used to detect mismapping in `mpmap` has been changed back to alignment score, but with some bugs fixed.
