Welcome to the scc wiki! This is a fork of [mcmfb/scc](https://github.com/mcmfb/scc).

Update: Not working since of commit c1dddf4, because of changes made to makeRenderer (now returns void instead of Renderer). Will update as soon as I figure out how the new API works.

# What is this thing?

This is an endeavor to modernize the C-compatible SDL API and introduce C++ classes, and a couple other useful C++ features.

This is *not* an endeavor to abstract away the underlying workings of SDL, and the standard SDL API may still be used. See [mcmfb/scc](https://github.com/mcmfb/scc) to have a look at the origin of this project. Anything written in this Wiki will be my own interpretation of their work, unless I add to or modify it in some way.

# How do I get started?

First off, ensure you have a way to build the project. This project requires SDL 2.0 or greater, and a working C++ compiler supporting C++11 or later. Given those two, it should work on any system, but has currently only been tested on Linux.

Currently, the only way to get an understanding of how to work with the API is to read the source code. However, I will provide you with a sample program to get you started:

## helloworld.cpp

```cpp
// This displays a white screen and closes the window when the user presses quit.

// NOTE: SDL.h and any other SDL headers must be included before including scc.hpp
#include <SDL2/SDL.h> // This may be different on your system - maybe just <SDL.h>
#include <scc.hpp>    // This includes all the other classes you may need

int main() {
    // I found that I didn't need to call SDL_Init, but maybe it's better to. At
    // any rate, this compiles.
    SDL::Window window("Hello world");
    SDL::Renderer renderer = window.makeRenderer();

    // loop variables
    bool running = true;
    SDL_Event e;
    
    while (running) {
        // go through events in the queue
        while(SDL_PollEvent(&e) != 0 ) {
            if (e.type == SDL_QUIT) {
                running = false;
            }
        }

        // display a white background
        renderer.setDrawColor(0xff, 0xff, 0xff);
        renderer.clear();
        renderer.present();
    }
}
```
### Compilation

I use something equivalent to the following command on my system. Whatever you need on your system may be different, but this is a starting point.

```
g++ -g -Wall -std=c++11 -Ipath/to/scc/include/ helloworld.cpp  -lSDL2 -o helloworld
```

# What now?

I plan to flesh out the Wiki as I myself come to understand the workings of the API. In the meantime, you can check out the project yourself if you can't wait, or you can go to [Lazy Foo's tutorial](http://lazyfoo.net/tutorials/SDL/) on SDL2 in order to get a better understanding of how to use SDL2 in general, which may be useful.

So long!