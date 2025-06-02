This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* vg can build on CMake 4
* Mention the [new wiki page](https://github.com/vgteam/vg/wiki/Getting-alignment-statistics-with-%E2%80%90%E2%80%90tsv%E2%80%90out) about the `--tsv-out` option within its helptext
* Add transcript paths to spliced transcriptome graph before saving in autoindex
* Added `-u`/`--cut-alignment` option to `vg chunk` to allow cutting long alignments down to the portion(s) actually in the chunk.
* Renamed GAM-related `vg chunk` options to be about generic alignments (with fallback aliases of the old names).
* Change README and vg giraffe's helptext to indicate that it supports long reads as well as short reads
* `vg giraffe` no longer un-maps the read being used for rescue when no significant alignment is found for the read being rescued
* vg can now surject to CRAM. To use an external reference, you will need to pre-populate the reference cache (see `REF_PATH` and `REF_CACHE` documentation at https://www.htslib.org/workflow/cram.html).
* `vg surject` now slides by twice the anchor length looking for suspicious anchors
* `vg surject` now uses a slightly increased gap open penalty in DP to encourage idiomatic gaps.
* `vg filter --progress` now shows you the progress of reading through the input file.
* Standardize capitalization in helptext
* `vg surject` should no longer suffer from score overflows in tail alignment from the new higher gap open penalty.
* Fix broken link in README due to wiki page rename
* `giraffe-facts.py` script works again (with backported changes from the long read Giraffe experiments repo) and is now under CI test
* `vg surject` no longer increases the gap open penalty by default, but allows it to be adjusted with `--extra-gap-cost`/`-E`.
* `vg giraffe` will always assign MAPQ 0 to unmapped reads in pairs
*  * assertion error fixed in `vg paths -n`
* Add option to `vg convert` to promote generic-sense paths to haplotype-sense paths
* Old vg CI jobs will now be canceled automatically when a new commit is pushed to a branch
* Reads fetched from indexed GAF files are now deduplicated because one read might intersect multiple ID ranges
* Reads fetched from indexed GAF files are now parsed and checked for actual intersection with the query range
* snarl clipping options in `vg clip` expanded and refined
* `vg giraffe` now admits to taking FASTA input with `-f`
* Add a CIGAR option to `--tsv-out`
* Add new option `--track-last` to track either last correct alignment (current/default) or last existing alignment in `scripts/giraffe-facts.py`
* `vg construct` progress bars should fit longer PanSN contig names
* Zip code tree iterator no longer tries to handle a stack depth that can't occur in `S_SKIP_CHAIN`
* Option to output the GBWT of the paths when sorting GAF with `vg gamsort`.
* `vg clip -d`  and `-D` can now be used together (depth threshold applied to edge clipping)

## Updated Submodules

* gbwtgraph
* sdsl-lite

## New Submodules

## Removed submodules


