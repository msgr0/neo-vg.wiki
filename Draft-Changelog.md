This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

 * vg GFA output should now use P lines instead of W lines when nonzero phase blocks are present, to allow them to be round-tripped.
 * `vg call` `-c` and `-C` options changed to limit search based on all alleles and not just reference allele.  This means these options work much better in practice to prevent `vg call` from being lost in giant snarls. 
 * `--progress` option added to `vg call`
 * Paths with subranges on phase block 0 (or on haplotype paths without explicit phase blocks) can now be saved to GFA again.
 * vg now supports reading from indexed GAF files of reads in many places where an indexed GAM file can be used

## Updated Submodules

## New Submodules

## Removed submodules


