### Direct WASM backend
It should be possible to generate web assembly directly from Halide Stmt IR. Combined with a fast WASM compiler (e.g., [cranelift](https://github.com/bytecodealliance/wasmtime/tree/master/cranelift)), this might provide a much faster codegen path than LLVM, e.g., for debugging or fast iteration.

### Codegen with subroutines and reuse
Halide's lowering process effectively inlines all functions, which can generate very large code size. It could greatly accelerate compilation to break code into multiple (LLVM) functions, and to reuse them for self-similar code. (This is made more difficult than it should otherwise be by the nature of the Halide front-end, which uses C++ metaprogramming to define reusable code templates which are repeatedly inlined, rather than having more traditional lambda abstraction and function application.)

### Add Einsum to Halide
especially the Python bindings.