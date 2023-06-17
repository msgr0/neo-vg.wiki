This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

 * Giraffe can now use weighted minimizers, which try to avoid selecting frequent kmers as minimizes.
 * `vg inject` can read BAM files with unmapped reads
 * `vg giraffe` now has `--match`, `--mismatch`, `--gap-open`, `--gap-extend`, and `--full-l-bonus` options to control alignment scoring.
 * Fix crash during assertion in `vg deconstruct` on PGGB graph that was introduced in v1.48.0
 * `:` character now allowed in path name during `contig:start-end` range extraction from command line options (ie in `vg chunk`). 
 * vg now builds with C++17 on Mac, as required by the version of Protobuf packaged in Homebrew
 * vg now deduplicates arguments from pkg-config, to limit command line length with Protobuf's 30-odd Abseil dependencies.
 * Better default parameters for haplotype sampling.
 * `vg clip` crash on PackedGraphs fixed.
 * Mac CI now collects Homebrew debug info
 * vg's CI can now run on local Gitlab runners
 * CI no longer does extra Docker builds without proper caching
 * `vg giraffe -b fast` preset now works again and is under test
* Serialized mutable graphs keep proper track of the number of edges they contain


## Updated Submodules

* gbwtgraph
* libbdsg

## New Submodules


## Removed submodules


