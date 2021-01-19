This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg paths` now has `-C` option to list which paths are cyclic and which aren't
* fixed `vg view` bug which caused outputting to GFA to use too much memory
* Giraffe can now `--show-work` to explain itself.
* Giraffe funnel plots no longer invent fake candidates
* Giraffe now maps and caps MAPQs properly with syncmers
* `vg mpmap` produces more complete multipath alignments around indels in low complexity sequences.
* Update libvgio dependency (fixed cmake handlegraph dependency)
* The following subcommands are now deprecated: `combine`, `compare`, `explode`, `join`, `kmers`, `locify`, `msga`, `recalibrate`, `sift`, `sort`, `srpe`, `translate`.
* The following subcommands have been deleted: `bugs`, `crash`.
* Crash reports now direct users directly to the new issue URL
* `rocksdb` is no longer a dependency.
* `vg index` no longer will produce RocksDB indexes of GAMs or graphs.
* `vg find` can no longer be used to query from RocksDB indexes.
* `vg genotyp`e no longer accepts RocksDB GAM indexes, and instead accepts only GAMs.
* `vg gamsort` can no longer sort using the RocksDB order.
* `vg compare` has been removed.
* `vg locify` has been removed.
* The following subcommands are now deprecated: `concat`, `explode`, `join`, `kmers`, `msga`, `recalibrate`, `sift`, `sort`, `srpe`, `translate`.
* `vg prune` is now more memory efficient.
* Giraffe mapping quality cap is now more numerically stable and fails assertions less
* The roc plot script now runs

# New and Updated Submodules

* `libbdsg`
* `libhandlegraph`
* `libvgio`

# Removed submodules

* `rocksdb`


