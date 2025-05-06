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

## Updated Submodules

## New Submodules

## Removed submodules


