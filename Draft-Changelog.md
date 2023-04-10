This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg chunk` will now report an error if asked to chunk reads that do not go with the graph
* `vg autoindex` can construct linear reference indexes from a FASTA file 
* `vg gbwt` will now refuse to add reference sample names with `#` in them, and will try and advise on what the tags are supposed to be like
* `vg surject` can project to paths that intersect themselves in the reverse orientation
* `vg surject` will now print warning messages when processing a read or pair takes a suspiciously long amount of time.
 * `vg giraffe` should no longer try to put hypothetical sequencing errors in empty intervals, and should report errors in MAPQ cap computation in a more debuggable way.
 * Crashes now include the stack trace by default; set `VG_FULL_TRACEBACK=0` to suppress it to a file.
 * `vg surject` and `vg giraffe` should now include relevant read name hints when crashing in many cases.
 * Added `crash_unless()` as an alternative to `assert()` that reports these hints. We eventually want to use it everywhere.
 * Crash reports now have cool hyperlinks. 

## Updated Submodules


## New Submodules


## Removed submodules


