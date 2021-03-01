## Detailed Description

The ahead-of-time (AOT) compilation in Halide currently generates either C/C++ libraries, Python extensions, or llvm bitcode. In this project, we want to make it generate headers and libraries for more languages, including [Swift](https://developer.apple.com/swift/), [Rust](https://www.rust-lang.org/), [Julia](https://julialang.org/), and [.NET](https://dotnet.microsoft.com/learn/dotnet/what-is-dotnet-framework). A good starting point is to modify our [PyTorch wrapper](https://github.com/halide/Halide/blob/master/src/CodeGen_PyTorch.cpp), which generates gluing code for a PyTorch operator, to instead generate function interfaces for the corresponding languages.

## Expected Outcomes

Add code generation for at least one language above.

Optional stretch goal(s):
- More languages.
- Make the generated function interfaces consumes the language's native multidimensional arrays (useful for Julia and .NET).

## Skills

C++ experience is required. Some familiarities with the target language is preferred.

## Difficulty level

Medium

## Mentors

* [@zvookin](https://github.com/zvookin) (Zalman Stern)
* [@rootjalex](https://github.com/rootjalex) (Alexander Root)
* [@BachiLi](https://github.com/BachiLi) (Tzu-Mao Li)
* [@alexreinking](https://github.com/alexreinking) (Alex Reinking, .NET only)