The latest stable release of vg can always be found at: [https://github.com/vgteam/vg/releases](https://github.com/vgteam/vg/releases).

### Release schedule
vg aims to make a new release available every six weeks.

### Versioning
vg currently does not implement semantic versioning. We do try
to minimize breaking changes but there are no guarantees in place.

We do try to maintain a semantic-like naming scheme for releases (e.g.
the major release after 1.7.0 is 1.8.0).

### Docker
The vgteam docker register also receives a new docker image when a release is cut.
These live at [quay.io/vgteam/vg](quay.io/vgteam/vg).

### Release process
To cut a new release:  
1. Create a new release [on Github](https://github.com/vgteam/vg/releases/new)  
2. Tag a commit with the desired release version  
3. Build a static Linux binary for the release  (Mac OS X can't build static binaries.)  
4. Create an issue for the next release [on the Gihub issues page](https://github.com/vgteam/vg/issues)
5. Rebuild the vgteam/vg Docker file, tag the new image, and push it to the repo (this step may happen automatically)