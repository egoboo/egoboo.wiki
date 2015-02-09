# Main Game Loop
The GameEngine class contains the entry point of the game (the main function). There it creates an instance of the GameEngine which handles all level stuff like updating game logic, reading input, handling GameStates and rendering frames.

The game is split into two update loops, UPS (logic updates per second) and FPS (graphics updates per second). UPS needs to run at 50 for normal game speed. Any slower and the game will feel sluggish, animations move slowly and whole game experience will be bad (this happens even if you have high FPS, because it will just render the same things over and over again).

> Egoboo uses a _decoupled_ game loop, meaning that updating game logic (movement, collisions, AI, networking) is done completely separately from drawing to the screen. Drawing and updating should preferably **not** be mixed in the same loop. This will make it easier to decouple further by multi-threading and utilize todays multi-core processors better.

Instead Egoboo prioritizes the game logic updates over the render updates, so that even when the game drops heavily in FPS, the game will not slow down or lag behind. Illustration below shows how this works:
![Game Loop Image](https://files.gitter.im/egoboo/egoboo/EzLH/game-loop-fixed.png)

The game is state based where every screen in the game (menu, in-game, options screen) is handled as a GameState. A GameState receives input and forwards these to any GUIComponents it contains. GUIComponents are always rendered last so that they appear above the container itself (background, scene rendering, etc.)

The progam flow of GameStates is handled by the GameEngine in a Stack, where if a GameState ends, the previous GameState on the stack (will default back to MainMenuState if the stack is empty). Each GameState should be contained and handle any resource allocation and freeing it needs through it constructor and deconstructor.