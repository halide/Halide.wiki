First, you'll need gcc 4.6 or newer, because Halide uses a bunch of C++11 features. Next, grab a binary distribution of the Halide compiler from the downloads page. Right now we support OS X >10.7 and 64-bit ubuntu linux.

For linux: https://github.com/downloads/halide/Halide/halide-linux64.tgz
For os x: https://github.com/downloads/halide/Halide/halide-osx.tgz

These files contain the halide library (libHalide.a) and a header file (Halide.h). Unpack these in a scratch directory:

    $ tar xvzf halide-linux64.tgz 
    halide/
    halide/libHalide.a
    halide/Halide.h

Next we'll write a minimal program that uses Halide. Open an editor and enter the following code:

    #include "halide/Halide.h"
    #include <stdio.h>
    
    using namespace Halide;
    
    int main(int argc, char **argv) {
        
        // Define a halide function representing a linear ramp
        Func f;
        Var x;
        
        f(x) = x*2;
        
        // JIT-compile and run the halide pipeline, evaluating f over the range [0, 9]
        Image<int> im = f.realize(10);
        
        // Check we got the output we expected
        for (int i = 0; i < 10; i++) {
            if (im(i) != i*2) {
                printf("Uh oh!, im(%d) should have been %d but instead it's %d\n",
                       i, i*2, im(i));
            }
        }
        
        printf("Success!\n");
        
        return 0;
    }

Save it as `hello_halide.cpp`. This defines a very simple Halide pipeline, JIT compiles it, and runs it. To compile this:

    $ g++-4.6 -std=c++0x hello_halide.cpp -L halide -lHalide -ldl -lpthread -o hello_halide

Now run `./hello_halide`. If it prints "success", you're up and running!. For many more simple examples, look through our tests folder at https://github.com/halide/Halide/tree/master/test/cpp. 