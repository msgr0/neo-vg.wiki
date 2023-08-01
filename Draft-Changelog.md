This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* CI test jobs now cache pulled Docker images
* GAF output should now have more correct path end positions and block lengths
* Paths that look like PanSN but aren't, due to having a non-numeric haplotype number field, will no longer be parsed, and should thus no longer produce crashes due to parsing failures.
* Haplotype sampling now copies the vg node to GFA segment translation correctly from the original graph.
* `vg minimizer` requires a distance index for building a minimizer index.
* `-S` option added to `vg call` to select reference paths by sample name.  This is more convenient as it allows, ex `-S GRCh38` to be used in place of `-p GRCh38#0#chr1 -p GRCh38#0#chr2 ..`. Such selection is necessary when the graph has more than one reference sample and `vg call` will now refuse to handle graphs with multiple reference samples unless paths are selected with `-S` or `-p`.
* `vg filter` can filter to only mapped or only unmapped reads
* `vg deconstruct` changed back to writing the full sample / hap/ contig name in VCF contig field.  In order to just write the contig name (like in the past few versions of vg), use the new `-C` option. 

## Updated Submodules

## New Submodules

## Removed submodules


