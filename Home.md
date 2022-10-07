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
  * I looked for various options to get anti-aliased lines and edges. But feels like currently there is no simple, integrated solution to SDL. There were some in the past such as SDL_gfx. But those projects are not active anymore.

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

## Game States

I wanted to make "full games". Not just a single page prototype, not a single level. It should have an intro, title menu, ability to pause, a game over screen etc. For that purpose I implemented a state machine.

A state is an abstract base class with following virtual functions to be implemented by each state.

```cpp
virtual void handleEvent(const SDL_Event& e) = 0; // for keyboard inputs etc.
virtual State* update(uint32_t deltaTime) = 0;    // for game logic computations
virtual void render() = 0;                        // for visualization of the game state
```

* Game begins in `MenuState`. This is for starting the game, adjusting some settings, reading help, and quitting. Only successor is `PlayingState` through "start button"
* `PlayingState` is the actual game. If I hadn't went for a "complete game" with menus and stuff, that part would be the only part. Takes control inputs, updates the game objects every tick, renders the game field. ESC goes to `PauseState` and game ending conditions goes to `GameOverState`.
* Pause can go back to playing state or can go back to title menu.
* Game over goes back to title menu after any key press.
* StateManager for selecting states via auto-complete and for states to be able to manipulate each other
  * It's a simple struct with all public members each of which is a `unique_ptr` to a state.
  * I'm not sure about this design but with this I can auto-complete the states in the IDE
  * Each state is given a reference to the StateManager using which they can refer to each other. This is for example for menu state to change game parameters when settings changed. Might be a better way to do it.

```cpp
class StateManager {
  std::unique_ptr<MenuState> menuState;
  std::unique_ptr<PlayingState> playingState;
  ...
};
```

## Widgets

For menu system I needed widgets and a menu abstraction.

* A `Menu` is just a stack of `MenuPage`s. 
  * MenuState has a menu which starts with MainMenuPage. If on the title menu user triggers Settings button it puts the SettingsMenuPage on top of the stack.
  * `Menu::render()` just calls the `MenuPage::render()` of the top page
* `MenuPage` is the abstraction that creates, holds and owns the `Widget`s.
  * It has factory methods for creating a widget, for now only `addButton` and `addSelector` for interactive items and `addTextTexture` for static text.
  * Widgets are stored in `std::vector<std::unique_ptr<Widget>> widgets;`. As an example `addButton` first creates and stores a `Button` via `widgets.push_back(std::make_unique<Button>(text));`. Then gets a reference of that button `Button& w = static_cast<Button&>(*widgets.back());` and returns it, so that the developer can manipulate the button further (such as adding a callback function etc)
  * `MenuPage` is responsible of the layout of the menu. The cursor holds the position to place next Widget and it moves down by "line height" after the addition of each Widget.
  * While rendering, it first loops over the widgets and renders them. It also keeps track of active/selected widget and draws an indicator next to it.
  * Player pressing Up/Down arrows move the indicator up/down
  * Player pressing Enter triggers the Widget
* `Widget` is an abstract base class that has a position member and `render()` and `trigger()` pure virtual functions.
  * `Button` is given a text, and a callback function. When triggered by user callback is run. This can be used to change states or stacking MenuPages
  * `Selector` is given a label, a list of options. When triggered it cycles through options. It can be used to change game settings.

## Snake Game

For this game specifically, I've a simple Cell class, which is basically a 2D integer point/vector. An enum for direction. a helper that tells `deltaCell` from direction. `isAtGridWalls` that tells whether a cell is on outside grid boundary. `isSameAs` whether two cells are at the same location. `addCell` adds coordinates of two cells into a new cell.

`Snake` is basically a vector of cells. It has a direction and `move` command moves 0th snake-cell in the deltaCell direction and all the rest to the `n-1`th cell's position. `elongate` inserts cell in front of the head into 0th index. This is not an efficient data structure for sure. But at the moment this is a single player game that runs on a desktop PC and I didn't want to optimize prematurely. A linked list structure might have worked better. Snake can also check whether it is biting itself. 

PlayingState waits for left/right arrow keys that'll turn the snake to its left or right (not screen's left of right). It's a two button game. AFAI remember this was the case with Nokia snake game. There can be a "{2, 4} button controls" option in settings.

The ending condition happens either `Snake::willBiteItself()` or `Snake::getHead()::isAtGridWalls()` returns true. The reason is provided to GameOver state so that it displays "Game Over: snake bit itself" or "Game Over: snake hit the wall". This was another example of a state affecting another one, Playing changing GameOver state.

For apple placement I do another inefficient algorithm. First loop over whole grid and store each cell that is not `Snake::hasCell()` in a vector `std::vector<Cell> availableCells;`. If the size of the vector is 0 then it means the snake filled the whole grid! It's a winning GameOver condition! Otherwise, it uses `std::sample()` to sample a random item from `availableCells`.

Playing mode renders everything using solid colored squares on a solid gray background. Snake cells are black and apple is red. There is a lot room to improve the UI.

PlayingState update checks how much time passed since the last call. If it's longer than the `period` it means the game should evolve another step. Snake game evolves in discrete time steps. (A continuous version can be a variation). If it's a new step it calls `snake.turnLeft()` or `snake.right()` based on the pressed keys, which just change snake's direction. If no keys pressed, direction remains the same. 

Then nextCell (where its head is going to be) is calculated via `snake.getNextCell()`. Now we check for 3 cases
* `nextCell.isAtGridWalls(gridSize)` means hit the wall -> GameOver
* `snake.willBiteItself(nextCell)` means bit itself -> GameOver
* `nextCell.isSameAs(apple)` means grow -> `snake.elongate()` and `placeApple()` and `score++`. (Score is displayed at the top, indicating how many apples were eaten).

If none of the above happens snake just moves, `snake.move()`.

## Ideas to Explore

### Controls

- 4 keys (turn up, right, down, left) vs. 2 keys (turn left, turn right)
    - 4 keys variation: opposite direction kills snake
- Python or C++ binding to control the snake. Discrete time only. Every step get an input (turn left, turn right or remain forward)
    - keep track of the game (fields, decisions, score etc)
    - visualize
    - AI training
- Advanced inputs
    - move sequences (Ex: 2 forward, 1 left) and assign key shortcut
    - advanced moves
        - go forward until obstacle (wall, or snake) then turn L/R
    - queue up various moves (also remove from the queue)
    - Maybe a simple parseable language to describe these sequences and queues. Have loops etc.
    - somehow visualize these advanced inputs as ghost snake (so that user can change their mind)

### Visualization

- Snake skins
    - Squares
        - various color palettes
        - dotted patterns
        - bloom post-processing
    - Textured snake. Circles or diamonds… textures can be generated.
    - Snake with round corners
- Snake that slides instead of jumps
    - Sliding via “tanh function”

### Gameplay

- Various apples
    - makes it faster
    - slows down time
    - changes direction
    - shortens snake
    - multiple apples
    - timed apples
    - multiple cell elongation
- 2.5D snake
    - There can be 3 layers, snake can go upper, middle and lower levels
    - (3D snake would be too complex, I remember playing 3D tetris, and it was confusing)
- Multiplayer
    - AI vs Player on same machine
    - Player vs Player on same machine
    - 3 players on same machine :-)
    - N AI, M players on network
    - AI tournaments over network ← this doesn’t make sense. AI can use bindings
- Constantly growing snake mode (Tron game?)

## References

* [libsdl\-org/SDL](https://github.com/libsdl-org/SDL)
* [libsdl\-org/SDL\_ttf](https://github.com/libsdl-org/SDL_ttf)

## Next

* Link to debug version of SDL to have debugging symbols. (Might need to build the library myself, or should find a distribution with symbols)
* Bring Blend2D for high quality 2D visual generation. (Might also bring another library specifically for SVG rendering and have vector assets)
* Improve Sdl wrapper
  * wrap every original SDL function that is used by any game. (Or just use an existing C++ wrapper and build my abstractions on top of them)
  * Improve main sdl class (singleton or any other way of dependency injection)
  * Improve renderer. It should be renderer that creates textures etc
  * Better way of indicating window size
* Improve state machine
  * Put it into gds library
  * Better mechanism for setting the next state.
* Save/Load system
* Buttons with images

# Further Game ideas

* Tic-Tac-Toe (w/ AI)
* Asteroids (with procedural asteroids, vector graphics, bloom post processing effect)
* Something Four
* Minesweeper
* Flappy Birds
* Lunar landing
* Chess
* Pong with angle adjustable paddle
* Tetris
* Arkanoid/Breakout
* Gorillas (projectile throwing game)
* A platformer
* A top-down car racing game
* Lotus style fake 3D car racing game
* A Crimson Lands clone
* A management game (X Tycoon)
* An idle game (better to be done via HTML/JS?)
* Billiard with future prediction (?)
* Soccer ball bouncing (Civan did one on palm)