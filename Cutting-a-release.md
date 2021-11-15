# Major version

This document details the instructions for cutting a new release of Halide.

Let `Halide_VERSION` be the version to be released. Similarly let `Halide_VERSION_{MAJOR,MINOR,PATCH}` refer to the major, minor, and patch versions. Since this a major version release, `Halide_VERSION_MINOR` and `Halide_VERSION_PATCH` should be `0`.

## Step 0: Update the version in the repo

In the main repo, make sure `README.md` has the new version number. Make sure this has happened some time before the release commit.

Double check that the version number in `CMakeLists.txt` is correct, too... should have been updated last time (in step 2).

## Step 1: Create a new release branch

First, you will want to check-out the commit that will constitute the release. Ideally, this will be the `HEAD` of `master` (soon to be `main`), but might come earlier in the history if the release is delayed.

Then create a branch off of this commit named `release/${Halide_VERSION_MAJOR}.x`. Push it.

## Step 2: Bump the major version

In `CMakeLists.txt`, there is a version number listed at the top, in the call to `project`. Increase this to `(${Halide_VERSION_MAJOR}+1).0.0`. Open a PR (e.g. [#6040]). No need for buildbot testing here.

## Step 3: Update the buildbot master

The buildbot master currently has a hard-coded list of Halide and LLVM versions. These need to be updated for the new release. See [halide/build_bot#191] for an example. Get that merged and restart the build-master (currently only @steven-johnson can do this).

It might be necessary to force-schedule the packaging builds.

## Step 4: Write a change-log for the release

Look through the git history for a list of changes and write a change-log while you wait for the buildbots to run.

A useful command is:

```
$ git log --no-merges --oneline ${PREVIOUS_RELEASE}..${COMMIT}
```

## Step 5: Get the binaries from the buildbots

Some time after updating the buildbot master, there should be new binaries ready for Halide. You should expect to see:

```
Halide-${Halide_VERSION}-arm-32-linux-${COMMIT}
Halide-${Halide_VERSION}-arm-64-linux-${COMMIT}
Halide-${Halide_VERSION}-arm-64-osx-${COMMIT}
Halide-${Halide_VERSION}-x86-32-linux-${COMMIT}
Halide-${Halide_VERSION}-x86-32-windows-${COMMIT}
Halide-${Halide_VERSION}-x86-64-linux-${COMMIT}
Halide-${Halide_VERSION}-x86-64-osx-${COMMIT}
Halide-${Halide_VERSION}-x86-64-windows-${COMMIT}
```

Download these via

```
$ wget -nd --directory-prefix="${COMMIT}" -r --no-parent --no-clobber -A "*${COMMIT}*" https://buildbot.halide-lang.org/
```

This will save all eight archives to a directory named `$COMMIT`.

## Step 6: Create a new GitHub release

Begin drafting a new release here: https://github.com/halide/Halide/releases/new

The tag should be `v${Halide_VERSION}`. Paste in the change-log you wrote in Step 4 and upload the binaries you got in Step 5. Now you're set!

## Step 7: Update the tutorial

In the Halide repo, sync to `${COMMIT}`, then:

```
make distrib -j32 && cd tutorial/figures && bash ./generate_output_snippets.sh
```

This script requires `gdb`, so running on Linux is much easier than macOS. Also note you must have functioning OpenCL installed.

In the halide.github.com repo:

```
cd tutorials/ && bash ./gen_tutorials.sh $(ls /path/to/halide/tutorial/*.{cpp,sh})
``` 

Again, this is likely to require running from a Linux box. You must have `highlight` installed.

Sanity-check the tutorials by opening tutorials/tutorial_introduction.html in a browser

Finally, commit the result:

```
git commit -am "Regenerate tutorials for Halide ${Halide_VERSION}"
```

**TODO:** convert these steps to CMake.

## Step 8: Update documentation

Again in the halide.github.com repo do:

```
$ git rm -r docs
$ make -C /path/to/halide doc 
$ cp -r /path/to/halide/share/doc/Halide docs
$ git add docs
```

Sanity check the docs and tutorials by opening docs/index.html in a browser

Finally, commit the result:

```
git commit -am "Regenerate documentation for Halide ${Halide_VERSION}"
```

## Step 9: Let people know!

Send an email to `halide-dev@lists.csail.mit.edu`. Also let our package maintainer partners know about the changes. We keep an open issue tracking this here: [#4660]

# Minor or patch version

## Step 0: Prepare the Backports branch

Apply all fixes in a corresponding `backports/${Halide_VERSION_MAJOR}.x` branch. If this branch doesn't exist yet for a new release, create it by forking from the corresponding `release/${Halide_VERSION_MAJOR}.x` branch. Push it.

If the branch does exist, it should be current with the last point release.

## Step 1: Cherry-pick fixes from Master into the Backports branch

Cherry-pick fixes from master into this branch that have passed Q/A.  Be sure to use the -x flag for `git cherry-pick -x` to include the relevant change-set in the commit log.  Push these and create a PR to merge them into the backports branch. Don't squash the commit logs during the PR to make it easier to backtrack!

## Step 2: Bump the point release
 
Update the version in the repo to the next point-release.  If the changes are merely bug-fixes without any interface changes or new features, increment the `Halide_VERSION_PATCH` number.  If the changes are significant and alter behavior or may be incompatible with a previous point release, increment the `Halide_VERSION_MINOR` and reset the `Halide_VERSION_PATCH` back to zero.

In the main repo, make sure `README.md` has the new version number. Make sure this has happened some time before the release commit.

Double check that the version number in `CMakeLists.txt` is correct, too ...

Open a pull request to merge these changes into the release branch (eg [#5734]). Don't squash the commit logs during the PR to make it easier to backtrack!

## Step 3: Update the buildbot master

The buildbot master currently has a hard-coded list of Halide and LLVM versions. These need to be updated for the new release. See [halide/build_bot#191] for an example. Get that merged and restart the build-master (currently only @steven-johnson can do this).

It might be necessary to force-schedule the packaging builds.

## Step 4: Write a change-log for the release

Look through the git history for a list of changes and write a change-log while you wait for the buildbots to run.

A useful command is:

```
$ git log --no-merges --oneline ${PREVIOUS_RELEASE}..${COMMIT}
```

## Step 5: Get the binaries from the buildbots

Some time after updating the buildbot master, there should be new binaries ready for Halide. You should expect to see:

```
Halide-${Halide_VERSION}-arm-32-linux-${COMMIT}
Halide-${Halide_VERSION}-arm-64-linux-${COMMIT}
Halide-${Halide_VERSION}-arm-64-osx-${COMMIT}
Halide-${Halide_VERSION}-x86-32-linux-${COMMIT}
Halide-${Halide_VERSION}-x86-32-windows-${COMMIT}
Halide-${Halide_VERSION}-x86-64-linux-${COMMIT}
Halide-${Halide_VERSION}-x86-64-osx-${COMMIT}
Halide-${Halide_VERSION}-x86-64-windows-${COMMIT}
```

Download these via

```
$ wget -nd --directory-prefix="${COMMIT}" -r --no-parent --no-clobber -A "*${COMMIT}*" https://buildbot.halide-lang.org/
```

This will save all eight archives to a directory named `$COMMIT`.

## Step 6: Create a new GitHub release

Begin drafting a new release here: https://github.com/halide/Halide/releases/new

The tag should be `v${Halide_VERSION}`. Paste in the change-log you wrote in Step 4 and upload the binaries you got in Step 5. Now you're set!

## Step 7: Let people know!

Send an email to `halide-dev@lists.csail.mit.edu`. Also let our package maintainer partners know about the changes. We keep an open issue tracking this here: [#4660]

[#4660]: https://github.com/halide/Halide/issues/4660
[#5734]: https://github.com/halide/Halide/pull/5734
[#6040]: https://github.com/halide/Halide/issues/6040
[halide/build_bot#191]: https://github.com/halide/build_bot/issues/191