## Detailed Description

This project aims to integrate the Halide compiler with the [Compiler Explorer](https://godbolt.org/). Given a Halide program along with a schedule, we want to visualize the generated code, either in the loopnest form via [print_loop_nest](https://halide-lang.org/docs/class_halide_1_1_func.html#a03f839d9e13cae4b87a540aa618589ae), or in C via the C code generation, or in the target code such as llvm, x86, PTX, or OpenCL. This would be useful for exploring different schedules when writing Halide programs, for sharing and demonstrating different Halide features or issues, and for debugging the Halide compiler. See [#4712](https://github.com/halide/Halide/issues/4712) for more discussions.

## Expected Outcome

A pull request to the Compiler Explorer [repository](https://github.com/mattgodbolt/compiler-explorer) that adds Halide to the compiler list.

Stretch goal(s):
- Maps the generated code back to the original Halide program.

## Skills

C++ and web development experience (NodeJS, ES6) are required.

## Difficulty Level

Hard

## Application materials

When reaching out to apply for this project, please include the following:

1. Source code samples in C++, ie. links to a GitHub repo with clear contributions.
2. Source code samples in JavaScript (ES6), ie. links to a GitHub repo with clear contributions.

We might ask you, as part of your application, to complete a short coding challenge.

**Incomplete applications will not be considered.**

## Mentor

* [@alexreinking](https://github.com/alexreinking) (Alex Reinking)
* [@jrk](https://github.com/jrk) (Jonathan Ragan-Kelley)