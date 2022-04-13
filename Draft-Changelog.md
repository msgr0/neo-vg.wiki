This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg mpmap` now distinguishes unmapped reads from reads with MAPQ 0
* `vg mpmap` is faster on very complex cyclic graphs
* Add system dependency on `libzstd` for faster compression
* README now explains how to migrate to ARM Macs
* `vg chunk -m` no longer bothers parsing `Alignment`s
* Building path position overlays on multiple threads should no longer produce undefined behavior
* `vg sim` will not spin forever trying to avoid Ns, but will stop if there are too many Ns in the source graph


# Updated Submodules

# New Submodules

# Removed submodules



