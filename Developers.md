This section contains information related to developing Qt on OS/2.

# Repository Structure

The original Qt source code is hosted in a number of git repositories with URLs like `git://code.qt.io/qt/PROJECT.git` where PROJECT is one of numerous Qt modules (`qt5`, `qtbase` etc). The web interface for these repositories is available at http://code.qt.io/cgit/qt/.

While it was technically possible to mirror these git repositories (via upstream remotes) in our own repositories at GitHub and perform OS/2 development on dedicated branches, we decided not to do so. Mostly because the original Qt history is huge and the Qt team generates too many new commits every day. Having it all in our repositories would drag too much attention from the OS/2 development and occupy additional hard disk space for nothing. Instead, we will create a clean repository for each Qt module that we decide to work on and use a method of "squashing" all intermediate commits between import points into a new one which is then pushed to our repository on a special branch named `vendor`. Import points are usually official Qt releases (originally tagged as `vX.Y.Z` where X.Y.Z is the released Qt version number).

The `vendor` branch then becomes a starting point and a future merge source for the `master` branch where all OS/2 development takes place. Once a new Qt release is imported into `vendor` (as a single "squashed" commit tagged as `vX.Y.Z` for convenience), it is then merged to `master` once we decide to move all our OS/2 work to a new version and start working on it. This scheme is flexible enough and also allows to support the development (maintenance) of several OS/2 versions of Qt independently by creating branches from `master` which are to be named `X.Y[.Z]` according to their start point.

Once a new OS/2 release of Qt is out, it is tagged as `vX.Y.Z[.NNN]-os2` where X.Y.Z is the Qt version number this release is based on. Note that the optional NNN part which is a sequential number used if there is more than one OS/2 release of a given Qt version. This is possible because we try to provide new OS/2 releases as soon as we can, without waiting until all Qt features are implemented on OS/2, and for this reason our release cycle will most likely not match the Qt release cycle.



