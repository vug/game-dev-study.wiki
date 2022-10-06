# Games

## Why simple games?

Watching Carmack's interview with Friedman inspired me. He talked about his time where he was constantly writing games, mostly ports of existing game to new platforms and how much he learned in that process. 

I want to have a game engine-independent C++ development setup. This repo is the result of that workstream. My goal is to have an environment where I can reimplement a classic video game in a day or so.

If I need more advanced features for a 2D project, such as wider selection of assets, an ECS system etc. I'll use Unity. And for 3D projects I'll use Unreal. This is for simple projects that can be done via Processing.

# First Game - Snake

Chose Snake as the first game. It has very basic mechanics and requires minimal visuals. Just the ability of drawing squares and text is enough.

## Why SDL (vs. SFML)?

First important decision was the choice of library. I was in between SFML and SDL. I wanted to choose SFML because it's a C++ library, whereas SDL is a C library. However, I read about SDL supported by Valve, and more serious projects always use or later switch to SDL, SDL executables being smaller, I decided to go with SDL. This brought the issue of using a C API in a C++ project. 

I didn't even try to build SDL myself. I just downloaded binary distribution DLLs in developer versions [SDL2-devel-2.24.0-VC.zip](https://github.com/libsdl-org/SDL/releases/download/release-2.24.0/SDL2-devel-2.24.0-VC.zip) and [SDL2_ttf-devel-2.20.1-VC.zip](https://github.com/libsdl-org/SDL_ttf/releases/download/release-2.20.1/SDL2_ttf-devel-2.20.1-VC.zip). These archives come with headers files to include and DLLs to dynamically link.

Later I can use a C++ wrapper such as [libSDL2pp](https://github.com/libSDL2pp/libSDL2pp) or [centurion](https://github.com/albin-johansson/centurion). But initially I made my own wrappers to learn the original API better myself.

## Project Structure

Went with my usual project structure

```
* root/
  * assets/                 All common assets shared by multiple games will come here. They can be copied to compiled binary folder or symlink can be created
    * images/
    * models/
    * fonts/
    * ...
  * games/                  A CMake file per game to bring libraries, and to generate IDE projects
    * 01-snake/
      * CMakeLists.txt
    * ...
  * dependencies/           Libraries will accumulate here either via downloading DLLs + headers, or as git submodules
    * SDL/
    * SDL_ttf/
    * ...
    * CmakeLists.txt
  * scripts/                Scripts to setup the project, e.g. download dependency libraries
    * setup.bat
  * CMakeLists.txt          Every game is under single project. Any setup commands for dependency libraries are here. one `add_subdirectory()` per game.
```

## Visual Studio solution preparation

I used VS Code a lot in my other project [graphics-stuff](https://github.com/vug/graphics-stuff), therefore this time I just wanted to use Visual Studio to simplify my setup and ease-of-use with C++. One can just 

* create a `build/` folder under root, and from there call `cmake ..` and generate VS project files. This generates ALL_BUILDS, ZERO_SOMETHING projects in the same solution.
* or probably the better option is to create a CMake project directly from Visual Studio via New Project > Open folder. I guess this method of VS Solution creation is supported by Microsoft, whereas previous one was reverse-engineered by CMake creators.

## SDL concepts

Some basic SDL concepts I understood:
* Handles of SDL objects are raw pointers.
* Need to provide an `SDL_Renderer*` for nearly every functionality. For that, first init every SDL library (`SDL_Init()`, `TTF_Init()`) Create a window `SDL_CreateWindow()`, Get a renderer for that window `SDL_CreateRenderer()`. [ref](https://github.com/vug/game-dev-study/blob/a214547b746982aa999502dbc7a5518e20e9b5ce/games/lib/gds.cpp#L23-L34)
* In the main loop 
  * one issues the draw commands [ref](https://github.com/vug/game-dev-study/blob/a214547b746982aa999502dbc7a5518e20e9b5ce/games/01-snake/main.cpp#L41-L44). and calls `SDL_RenderPresent()` at the end, which does the double buffering behind the scenes. 
  * Can process every event via `SDL_PollEvent()` at the beginning of the loop [ref](https://github.com/vug/game-dev-study/blob/a214547b746982aa999502dbc7a5518e20e9b5ce/games/01-snake/main.cpp#L46).
* For basic point, line, and rectangle rendering SDL provides commands. `SDL_SetRenderDrawColor()` to set the color, and `SDL_RenderFillRectF` for rectangle drawing. 
  * For anything more complex one needs either extensions or write their own functionality.
* Surfaces are related to CPU rendering, and Textures are to GPU rendering. 
  * For drawing text. Load a font. Use a renderer and font to create a surface with provided text. then create a texture from that surface. blend that texture over current render target via `SDL_RenderCopy()`.
* `SDL_GetTicks()` to compute delta time between frames.
* There is no anti-aliased line, rectangle drawing. :-( It uses vendor provided anti-aliasing but that probably provides 1 pixel thick AA lines everywhere but anything thicker is not guaranteed.

These were enough for a snake game.

* 

