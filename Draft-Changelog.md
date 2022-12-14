This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

 * `vg clip -d` now removes *edges* not meeting the depth threshold, in addition to nodes
 * `vg paths -C` reports both undirected (visit any node twice) and directed (visit any node twice in same orientation) cyclicity
 * Macports-based installation instructions have been simplified
 * vg Mac build now works even if `g++ --version` doesn't actually have the version string on the first line
 * vg no longer supports the "ODGI" format. The implementation that vg used was never compatible with the implementation in the [actual `odgi` tool](https://github.com/pangenome/odgi). If you have graphs in the old vg-odgi format, use vg 1.44.0 to convert them to another format. To exchange data with the `odgi` tool, use the GFA format.
 * Fix `stats -p` option
 * `vg giraffe --align-from-chains` invokes a separate (still experimental) long-read-optimized codepath.
 * `vg giraffe` option parsing uses a new setup that makes it easier to add and report on options.
 * Giraffe funnel explanations can track correctness and placed-ness along the length of a read. 
 * `vg mpmap` has increased sensitivity for detecting splice junctions
 * `vg autoindex` can produce graphs (included spliced graphs) from FASTAs without requiring VCFs
 * `vg autoindex` now splits the indexing for `vg mpmap` from the indexing for `rpvg`. The previous behavior can be recapitulated by indicating both workflows: `--workflow mpmap --workflow rpvg`

## Updated Submodules

## New Submodules

## Removed submodules


