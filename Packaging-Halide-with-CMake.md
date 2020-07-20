# Linux

On Linux, build a release-mode LLVM as follows. This is using the `llvmorg-10.0.0` tag.

```
$ cd /path/to/workdir
$ git clone https://github.com/llvm/llvm-project.git
$ cd llvm-project
$ git checkout llvmorg-10.0.0
$ cd ..
$ mkdir llvm-build
$ cd llvm-build
$ cmake -G "Ninja Multi-Config" -DLLVM_ENABLE_PROJECTS="clang;lld;clang-tools-extra" -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_ENABLE_EH=ON -DLLVM_ENABLE_RTTI=ON ../llvm-project/llvm
$ cmake --build . --config Release
$ cmake --install . --config Release --prefix ../llvm-install
$ export LLVM_DIR=$(readlink -f ../llvm-install/lib/cmake/llvm)
$ export Clang_DIR=$(readlink -f ../llvm-install/lib/cmake/clang)
```

LLVM <12 has a build bug with some combinations of recent Ninja versions, CMake 3.18, and the plain "Ninja" generator. For whatever reason, NMC works with 10.0.0+

Then build a few build trees for Halide:

```
$ git clone https://github.com/halide/Halide.git
$ mkdir -p Halide-build/shared
$ mkdir -p Halide-build/static
$ cd Halide-build/shared
$ cmake -G "Ninja Multi-Config" -DLLVM_DIR=$LLVM_DIR -DClang_DIR=$Clang_DIR -DWITH_TESTS=NO -DWITH_APPS=NO -DWITH_TUTORIALS=NO -DWITH_DOCS=YES -DWITH_UTILS=NO ../../Halide
$ cmake --build . --config Debug
$ cmake --build . --config Release
$ cd ../static
$ cmake -G "Ninja Multi-Config" -DLLVM_DIR=$LLVM_DIR -DClang_DIR=$Clang_DIR -DBUILD_SHARED_LIBS=NO -DWITH_TESTS=NO -DWITH_APPS=NO -DWITH_TUTORIALS=NO -DWITH_DOCS=YES -DWITH_UTILS=NO ../../Halide
$ cmake --build . --config Debug
$ cmake --build . --config Release
```

That builds `{Static, Shared} x {Debug, Release}` variants

# Windows 

# macOS