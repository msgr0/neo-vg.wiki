
<!-- Reference -->

For full documentation, see <https://github.com/vgteam/vg/blob/master/doc/static/GAF.md>.

A lot of the information in a Graph Alignment Format file is encoded in tags. To interpret the file you need to know what each tag means.

Many tags are documented [in the `minimap2` man page](https://lh3.github.io/minimap2/minimap2.html#10); when vg emits one of those tags, is generally follows that.

To ensure that read sequences are recoverable, vg [uses a `minimap2`-style `cs` tag to encode a "difference string"](https://lh3.github.io/minimap2/minimap2.html#10), instead of the `cg` CIGAR string tag.

Here are some particular tags vg supports:

Shared with `minimap2`:
- `AS`: Alignment score from dynamic programing
- `dv`: Divergence

Newly invented:
- `bq`: [Base qualities](https://github.com/vgteam/libvgio/blame/b9c6acf0619a3060e2c2d1171a2899ba06ccca7d/src/alignment_io.cpp#L370-L372)
- `pd`: [Properly paired flag](https://github.com/vgteam/libvgio/pull/36/files), by Xian
- `fn`: [Next fragment in pair](https://github.com/vgteam/libvgio/pull/32/files)
- `fp`: [Previous fragment in pair](https://github.com/vgteam/libvgio/pull/32/files)


