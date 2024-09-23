This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* vg's self-reported version information should no longer be able to lag behind the actual Git revision checked out
* `vg stats --snarl-contents` added to print a table of `snarl` / `depth` / `parent` / `nested node ids`
* `vg inject` can now handle reads that softclip after the end of the target path
* `vg paths -n` option added to normalize graphs using path information to "snap together" redundant paths through snarls.  After running, no two path traversals through a snarl will ever produce the same sequence string without the traversals themselves being identical.
* vg build system no longer patches kff-cpp-api CMakeLists.txt.

## Updated Submodules

## New Submodules

## Removed submodules


