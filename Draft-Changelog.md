This page tracks all changes since the last release of VG.

When you merge a PR, add a bullet point to this page.

When you do a release, copy the changelog from this page and clear it out.

# Changes For Next Release

* CI test jobs now cache pulled Docker images
* GAF output should now have more correct path end positions and block lengths
* Paths that look like PanSN but aren't, due to having a non-numeric haplotype number field, will no longer be parsed, and should thus no longer produce crashes due to parsing failures.
* Haplotype sampling now copies the vg node to GFA segment translation correctly from the original graph.
* `vg minimizer` requires a distance index for building a minimizer index.

## Updated Submodules

## New Submodules

## Removed submodules


