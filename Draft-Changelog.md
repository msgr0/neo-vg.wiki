This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* `vg clip -D` fixed to do a better job breaking up giant snarls. 
* Option `-A` added to `vg call` to call all snarls, including child snarls (analagous to `vg deconstruct -a`)
* Options `-c` and `-C` added to `vg call` to restrict snarl calling to sites within specified size range
* `vg construct -a` no longer generates, and other vg tools no longer expect to see, empty paths for some variants
* The segment translation table can be extracted from a GBZ file with `vg gbwt`.
* `vg autoindex` no longer calls out-of-scope lambdas captured by reference

# New and Updated Submodules



# Removed submodules



