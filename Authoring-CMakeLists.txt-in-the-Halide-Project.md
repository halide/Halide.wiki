# CMake
Halide uses CMake version 3.14. Therefore, you should prefer to use as modern CMake code as you can to implement new features in the build.

## General Guidelines

- Don't read the build directory at generation time.
- Generally prefer generator expressions to conditional execution of commands.
- Don't use `CMAKE_SOURCE_DIR` and `CMAKE_BINARY_DIR` to refer to the root of Halide's source/build directories. Prefer `Halide_SOURCE_DIR` and `Halide_BINARY_DIR`, which are created by the top-level project() call.
- Don't use directory-level commands like `add_definitions`. Prefer eg. `add_target_definitions`.
- Set the appropriate visibility for target properties. Most properties should not be `PUBLIC`.
- Don't use the no-visibility version of `target_link_libraries`. It works differently from any of the three visibility options and is generally broken.

## Resources for modern CMake
- (Free, Talk) [CppCon 2019: Craig Scott “Deep CMake for Library Authors”](https://youtu.be/m0DwB4OvDXk)
- (Free, Talk) [More Modern CMake - Deniz Bahadir - Meeting C++ 2018](https://youtu.be/y7ndUhdQuU8)
- (Free, Talk) [Oh No! More Modern CMake - Deniz Bahadir - Meeting C++ 2019](https://youtu.be/y9kSr5enrSk)
- (Free, Docs) [CMake 3.14 documentation](https://cmake.org/cmake/help/v3.14/index.html)
- (Paid, Book) [Professional CMake: A Practical Guide](https://crascit.com/professional-cmake/) by Craig Scott