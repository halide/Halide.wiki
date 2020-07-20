# Linux

On Linux, build a release-mode LLVM as follows. This is using the `llvmorg-10.0.0` tag.

```
$ cmake -G "Ninja Multi-Config" -DLLVM_ENABLE_PROJECTS="clang;lld;clang-tools-extra" -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_ENABLE_EH=ON -DLLVM_ENABLE_RTTI=ON ../llvm-project/llvm
$ cmake --build . --config Release
$ cmake --install . --config Release --prefix ../llvm-install
```

LLVM <12 has a build bug with some combinations of recent Ninja versions, CMake 3.18, and the plain "Ninja" generator. For whatever reason, NMC works with 10.0.0+


# Windows 

# macOS