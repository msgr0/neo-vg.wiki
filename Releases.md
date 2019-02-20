The latest stable release of vg can always be found at: [https://github.com/vgteam/vg/releases](https://github.com/vgteam/vg/releases).

### Release schedule
vg aims to make a new release available every six weeks.

The next release, **1.15.0**, is scheduled for **April 1, 2019**.
* [Release Issue](https://github.com/vgteam/vg/issues/2047)
* [Release Milestone](https://github.com/vgteam/vg/milestone/46) 

### Versioning
vg currently does not implement semantic versioning. We do try
to minimize breaking changes but there are no guarantees in place.

We do try to maintain a semantic-like naming scheme for releases (e.g.
the major release after 1.7.0 is 1.8.0).

### Docker
The vgteam docker register also receives a new docker image when a release is cut.
These live at [quay.io/vgteam/vg](quay.io/vgteam/vg).

### Before a release
1. Run all unit and integration tests (both Travis and Jenkins).
2. Make note of any breaking changes (e.g. deprecated functions, new submodules, additional dependencies, etc)
in the release issue.

### Release process
To cut a new release:  
1. [ ] Create a new release [on Github](https://github.com/vgteam/vg/releases/new)
    1. [ ] Look up the next scheduled codename in [`version.cpp`](https://github.com/vgteam/vg/blob/master/src/version.cpp). If we have run to the end of the list of codenames, quickly PR some more to `master`.
    2. [ ] Tag it  **vX.Y.Z**
    3. [ ] Title it **vg X.Y.Z - Codename Here**
    4. [ ] Mark it as a prerelease
    5. [ ] Publish it (which tags the commit)
2. [ ] Produce a buildable source tarball, containing code for `vg` and all submodules, and upload it to the release.
    ```
    mkdir source-tarball
    cd source-tarball
    git clone --recursive https://github.com/vgteam/vg.git
    cd vg
    git fetch --tags origin
    LATEST_TAG="$(git describe --tags `git rev-list --tags --max-count=1`)"
    git checkout "${LATEST_TAG}"
    git submodule update --init --recursive
    make include/vg_git_version.hpp
    rm -Rf .git
    find deps -name ".git" -exec rm -Rf "{}" \;
    cd ..
    mv vg "vg-${LATEST_TAG}"
    tar -czf "vg-${LATEST_TAG}.tar.gz" "vg-${LATEST_TAG}"
    rm -Rf "vg-${LATEST_TAG}"
    ```         
3. [ ] Build and upload a static Linux binary for the release  (Mac OS X can't build static binaries.)
    ```
    cd vg
    git remote add upstream https://github.com/vgteam/vg.git || true
    git fetch --tags upstream
    LATEST_TAG="$(git describe --tags `git rev-list --tags --max-count=1`)"
    git checkout "${LATEST_TAG}"
    git submodule sync
    git submodule update --init --recursive
    make -j8 static
    strip -d bin/vg
    bin/vg test
    ```
4. [ ] In the new release describe:
    1. [ ] Any breaking changes (e.g. a change in vg.proto)
    2. [ ] Any new dependencies.
    3. [ ] Any updated or new submodules
    It may help to consult the log of commits since the last release.
5. [ ] Kick off a build of the Docker image. If you already have a clone of https://github.com/vgteam/vg_docker you can do:
    ```
    cd vg_docker
    git checkout master
    git pull origin
    git submodule sync
    git submodule update --init
    cd vg
    git fetch --tags
    LATEST_TAG="$(git describe --tags `git rev-list --tags --max-count=1`)"
    git checkout "${LATEST_TAG}"
    cd ..
    git add vg
    git commit -m "Release vg ${LATEST_TAG}"
    git push origin master
    ```
6. [ ] Create a milestone for the next release [here](https://github.com/vgteam/vg/milestones/new), named **vX.Y+1.Z**, due in 6 weeks.
7. [ ] Create an issue **Release vg vX.Y+1.Z** for the next release [on the Gihub issues page](https://github.com/vgteam/vg/issues/new), using the checklist template [from the wiki](https://github.com/vgteam/vg/wiki/Releases).
    1. [ ] Assign it to the milestone.
8. [ ] Update [this wiki page](https://github.com/vgteam/vg/wiki/Releases) with the next release version, date, issue, and milestone.
9. [ ] When the Docker build finishes, add the tag into the release description.
10. [ ] Edit the release and mark it as no longer a pre-release, to make it the latest stable release.
11. [ ] Close the previous release issue, and the previous release milestone [in the milestone list](https://github.com/vgteam/vg/milestones).


### References
* [Information on tag finding with Git](https://stackoverflow.com/a/22857288)