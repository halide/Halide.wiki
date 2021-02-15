This document describes how to do a new binary release of Halide. It is intended for the Halide devs rather than Halide users. Please update this page each time you do a binary release to keep the instructions current. These instructions assume you're working on Ubuntu.

1. Halide uses [_semantic versioning_](https://semver.org), which means that for any release, either the MAJOR, MINOR, or PATCH version will be updated. 

1. Determine the new semantic version. Ideally, we cut new major versions on the same schedule as LLVM, so the major version should match the bundled LLVM version. Call this version "$VERSION" with components $MAJOR, $MINOR, $PATCH

2. Find commit for release. Commits that are quickly followed by another don’t get a full set of builds, so pick the last commit of the day, or check https://buildbot.halide-lang.org/ to see what exists. export COMMIT="a28f877f133655075fd21538ad13f5cdefdf4515" (for instance)

3. Download all stuff for a Halide release:

```
wget -nd --directory-prefix="${COMMIT}" -r --no-parent --no-clobber -A "*${COMMIT}*" https://buildbot.halide-lang.org/
```

The platforms we support are linux-32, linux-64, arm32, arm64, mac-64, win-32 and win-64. You want the most recent llvm release version for each platform, or failing that, trunk. For windows you only want the ones tagged “distro”. So go ahead and delete the others. This should leave you with 7 tgz/zip files (one per platform). 

4. Create a branch named "release/$MAJOR.x" pointing to $COMMIT. If we are drafting a new minor version, create a branch named "release/$MAJOR.$MINOR.x", pointing to $COMMIT.

5. Draft new release, tag with new version in form "v$VERSION", target "recent commit" and use $COMMIT, title "Halide $VERSION"

6. Draft release notes, use git log --no-merges --oneline ${PREVIOUS_RELEASE}..${COMMIT} to help jog memory, or use https://github.com/halide/Halide/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aclose+closed:>YYYY-MM-DD  to see landed pull requests since last release

7. Save as draft, ask Halide peeps with write access to review

8. Publish

9. In Halide, sync to COMMIT, then:

```
make distrib -j32 && cd tutorial/figures && bash ./generate_output_snippets.sh
```

This script requires that gdb be installed, so running on a Linux is much easier than OSX. Also note you must have functioning opencl installed.

10. in halide.github.com:

```
cd tutorials/ && bash ./gen_tutorials.sh `ls ~/my_halide_dir/tutorial/*.{cpp,sh}`
``` 

Again, this is likely to require running from a Linux box. You must have “highlight” installed.

11. Update docs. In a halide.github.com checkout do:

```
git rm -r docs
make -C path_to_halide doc 
cp -r path_to_halide/doc docs
git add docs
```

12. Sanity check the docs and tutorials by opening docs/index.html and tutorials/tutorial_introduction.html in a browser

13. Open a PR on https://github.com/halide/Halide
