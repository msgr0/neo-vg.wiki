This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* Giraffe now just uses a single chaining pass, instead of a fragmenting pass and then a chaining pass
* Remove a useless check/error that can by definition never be raised
* `vg paths` should again work on GBZ files containing only haplotypes
* Giraffe/DeepVariant is now under CI test.
* Per-unit-test-set binaries (like `bin/unittest/snarl_distance_index`) work again
* Operations on GBZ graphs no longer hide haplotype paths from the `PathHandleGraph` iteration functions. `vg` attempts to request the appropriate path senses when haplotype paths should be ignored for a particular operation.
* `vg giraffe` chaining mode bugfix; minor accuracy improvement
* vg now requires C++17 on Linux
* `vg giraffe` help now mentions its `start[:end[:step]]` range specification syntax
* Help `vg autoindex` not error when indexing a graph with oversized snarls
* Update `vg surject` helptext to be clear that GAM is the default output format
* `vg giraffe` in non-chaining mode will no longer mis-index pair distances when rescue fails
* `vg giraffe --supplementary`
* `test/build_graph` executable should no longer be mistaken for malware
* Fixed some non-wrapping `vg index` helptext
* GBZ version 2 with better compression for sequences (existing files can still be used).

## Updated Submodules

## New Submodules

## Removed submodules


