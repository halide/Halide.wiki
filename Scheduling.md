This page demonstrates how to construct and optimize a multistage pipeline. We'll write the two-stage pipeline that blurs an image similar to the one on the front page.

We'll start by including Halide and some other things we'll need.

    #include "halide/Halide.h"
    #include <stdio.h>
    #include <stdlib.h>
    #include <time.h>
    
    using namespace Halide;
    
    int main(int argc, char **argv) {
        
First we'll need to acquire an image to blur. If you have image reading/writing code lying around you can use that. You can also grab our png-loading wrapper from http://github.com/halide/halide/tree/master/apps/png.h. For the code on this page, we'll just create a 16-bit image filled with random noise:

        Image<uint16_t> input(1024, 768);

        srand(time(NULL));
        for (int y = 0; y < input.height(); y++) {
            for (int x = 0; x < input.width(); x++) {
                input(x, y) = rand() % 1024;
            }
        }

We didn't use the full 16-bit range, and limited ourselves to numbers between 0 and 1023, because we don't want to have to worry about overflow for this example.