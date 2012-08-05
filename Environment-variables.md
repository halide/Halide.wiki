`HL_TARGET`
------------
Valid targets:

- `x86_64`
- `armv7l`
- `ptx`

If unset, defaults to inferring from host platform.

`HL_BACKEND`
-------------
Defaults to LLVM codegen, which emits LLVM bitcode specialized to x86-64, ARM, and PTX.

May be set `=c` to use the new (_experimental_) C backend.

`HL_TRACE`
----------
Enables tracing in generated functions. This can be useful for debugging, and for understanding what is happening with a schedule.

- Defaults to level 0 (no tracing).
- Level 1 enables coarse tracing.
- Level 2 enables fine tracing (including all values computed at all points). _This adds significant overhead to generated code execution_.

We are working on tools which parse traces to provide richer analysis, visualization, and other debugging and optimization help. The traces are plain text and easy to understand, so writing scripts of your own is also quite easy.

`HL_PSEUDOJIT`
---------------
Defaults off. If `=1`, it bypasses the LLVM JIT and instead simulates JIT functionality by compiling to a file, linking the emitted object into a shared object, and `dlopen`ing the generated entrypoint from that object. This is useful on platforms which do not support the LLVM JIT (e.g. ARM Linux), or for using the JIT compiler together with the C backend.

`HL_PSEUDOJIT_LOAD_PRECOMPILED`
--------------------------------
Defaults to false. If `=1`, this causes the pseudojit path to re-run with an existing SO from a previous run (or built by hand), rather than freshly compiling it every run. Only relevant for debugging.

`HL_NUMTHREADS`
--------------
Defaults to 8. This specifies the number of threads to use in the thread pool when you're parallelizing on a CPU target. You should set it to be equal to the number of processors you have (though in some cases you might want more or fewer).

