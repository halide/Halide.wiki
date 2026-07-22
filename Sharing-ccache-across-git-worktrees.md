If you keep multiple `git worktree` checkouts side-by-side (e.g. `~/dev/Halide/main`, `~/dev/Halide/my-feature`), each gets its own build directory at a different absolute path. By default this defeats ccache: it hashes the absolute build/source paths into the cache key, so identical source compiled in two worktrees never hits. This guide sets up [direnv](https://direnv.net/) to fix that, scoped to just your worktree folder, without changing your global shell config.

### 1. Install tools

```bash
brew install ccache direnv
```

Add the direnv hook to your **interactive** shell rc (`~/.zshrc`, not `.zprofile`):

```bash
eval "$(direnv hook zsh)"
```

### 2. Create a `.envrc` at the root of your worktree folder

`~/dev/Halide/.envrc` (adjust the path to your setup):

```bash
export CMAKE_C_COMPILER_LAUNCHER="$(command -v ccache)"
export CMAKE_CXX_COMPILER_LAUNCHER="$(command -v ccache)"

export CCACHE_BASEDIR="$HOME/dev/Halide"
export CCACHE_NOHASHDIR=true
export CCACHE_SLOPPINESS=include_file_mtime,include_file_ctime,pch_defines,time_macros

export CFLAGS="-Xclang -fno-pch-timestamp"
export CXXFLAGS="-Xclang -fno-pch-timestamp"
```

Then run:

```bash
direnv allow ~/dev/Halide
```

**What each piece does:**
- `CCACHE_BASEDIR` + `CCACHE_NOHASHDIR` let ccache rewrite each worktree's absolute paths to paths *relative to the compiler's working directory* before hashing. Since every worktree has the same internal layout, `build/../src` resolves to the same relative string regardless of which worktree it's in — that's what makes cross-worktree hits possible.
- `-Xclang -fno-pch-timestamp` stops Clang's precompiled-header timestamp from busting the cache on every build (only relevant if you use PCH; harmless otherwise).

### 3. Configure from an environment where this is active

`CFLAGS`/`CXXFLAGS` only seed `CMAKE_CXX_FLAGS`/`CMAKE_C_FLAGS` once, at first configure — CMake bakes the value into the cache and never re-reads the env var on later reconfigures. Make sure whatever runs `cmake --preset ...` (your terminal, your IDE) inherits this environment, or the flags will silently end up empty for that build directory and cross-worktree sharing won't work for it. `CCACHE_BASEDIR`/`CCACHE_NOHASHDIR`, by contrast, are read live on every compile, so they aren't affected by this.

### 4. Validating it's actually working

Don't trust a single before/after build — a "hit" on the second worktree could just be it hitting its *own* newly-stored entry instead of the first worktree's. The reliable test: clear the cache entirely, build worktree A, clear only the *stats*, then build worktree B — any hits in B can only have come from A.

```bash
ccache -C                                 # clear cache
ccache -z; cmake --build A/build/preset   # populate; expect ~all misses
ccache -z; cmake --build B/build/preset   # expect hits, ideally ~100%
ccache -s
```
