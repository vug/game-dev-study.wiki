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

## My own SDL wrappers/abstractions

Over SDL I prepared some basic wrappers. I don't like what I've done but things can be improved later and API frictions become more evident with further use in next games.

* An `Sdl` class that keeps the name of the app, width, height of the window, has a `SDL_Renderer*` and `SDL_Window*`. 
  * For now the only renderer functionality it wraps is `renderPresent`. For the rest, raw pointer is publicly accessible. Not good, but wanted write a game not another SDL wrapper library.
  * Later I can bring the rectangle drawing functionality here.
  * The worst thing about this `Sdl` wrapper is that it's declared as a global variable in the library header file via `extern Sdl sdl;` [ref](https://github.com/vug/game-dev-study/blob/a214547b746982aa999502dbc7a5518e20e9b5ce/games/lib/gds.h#L41). At the top of the `main.cpp` it has to be constructed `gds::Sdl gds::sdl = gds::Sdl("Snake", SIZE, SIZE);`. 
  * this allows `gds::sdl` global variable to be used anywhere in the code without being need to provide a reference to `sdl` (and hence its renderer) to every other SDL function through various means of dependency injection. I think for complex projects only a selected few objects should be allowed to be accessed from anywhere.
  * But, I'm not sure about the correct API for this setup. Nothing forces the library user to assign this variable. I could have used a singleton pattern instead. 
  * Also as my wrapper covers more of SDL, I won't need to get references to raw SDL_Renderer and need less injection.
  * Or, as I said above, after certain point I can just switch to an existing wrapper library.
* `Font` class for wrapping `SDL_Font`, loading, styling, and destroying them.
* Most importantly a `Texture` class that holds an `SDL_Texture*` and all of its query-able properties.
  * For no clear reasons, I kept the SDL texture as raw pointer. I deleted default copy constructor and assignment functions. Wrote my own custom move constructor and assignment functions. I destroy the texture at the destructor.
  * alternative 1: could store the SDL texture in a unique pointer and provide a `Deleter` so that I don't have to explicitly destroy it in the destructor. Which is not a big advantage over current version, still cannot have copy operations with unique_ptr members.
  * alternative 2: `using TexturePtr = std::shared_ptr<SDL_Texture, Deleter>`. This is a thinner wrapper. I can have "factory functions" to generate various `TexturePtr` such as "from text" or "empty with given size" or "from image"
  * In usage, I paid extra attention to keep `Texture`s on stack and not do any copies when constructing them.
* `TextTexture` is derived from `Texture`. For now, it's the only usage for `Texture`. 
  * `Texture` constructor from `SDL_Texture*` is protected. Not visible to user of the library.
  * As further use cases emerge for `Texture` I'll add more derived classes. First probably will be for image loading. And second will be for procedural texture generation.
  * `TextTexture` has a static method `makeTexture()` that wraps SDL functionality to create an SDL_Texture from an input text. Using which we can call the protected base class constructor from the initialization list of derived class constructor, i.e. `Texture(makeTexture(text, font, color))`. And also we can update the texture if we change the text via `setText` method.

```cpp
class Texture {
protected:
  SDL_Texture* sdlTexture = nullptr;
  Texture(SDL_Texture* tex);
};

class TextTexture : public Texture {
private:
  static SDL_Texture* makeTexture(const std::string& text, const Font& font, const SDL_Color& color);
public:
  TextTexture(const std::string& text, Font& font, const SDL_Color& color);
  void setText(const std::string& text);
  ...
}

SDL_Texture* TextTexture::makeTexture(const std::string& text, const Font& font, const SDL_Color& color) {
  SDL_Surface* textSurface = TTF_RenderText_Blended_Wrapped(font.get(), text.c_str(), color, 0);
  return SDL_CreateTextureFromSurface(gds::sdl.renderer, textSurface);
}

TextTexture::TextTexture(const std::string& text, Font& font, const SDL_Color& color)
  : text(text), font(font), color(color), Texture(makeTexture(text, font, color)) {}
```

## Widgets

## Game States

