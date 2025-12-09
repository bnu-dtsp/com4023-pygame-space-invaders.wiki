> Implemented in [#48](https://github.com/Addy010/Pygame-Space-Invaders/pull/48)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/gui/pause_screen.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
The `PauseScreen` allows the user to restart and exit the game during play, either by clicking the pause button in the upper right corner, or by pressing `esc`. It gives the following three options: 
* **Resume** - launches the [[GameScreen]]
* **Restart** - launches the [[GameScreen]] with the force flag (resetting the game)
* **Back to Menu** - launches the [[StartScreen]]

## Class Diagram
```mermaid
classDiagram
  direction LR
  Background --> SettingsScreen
  class Background{
    +AppContext app
    +pygame.sprite.Group stars
    +pygame.sprite.Group sprites
    -bool screen_setup

    +setup()
    +update()
  }
  class PauseScreen{
    -resume_game()
    -restart_game()
    -quit_game()
  }
```

## Usage
To initialise the class the only parameter that needs parsing in is the `AppContext`, the important thing to remember is to call the `PauseScreen.setup()` method before displaying the screen. This behaviour should be handled automatically when using the [[ScreenOption]] enum in combination with the `.set_current_screen()` method.
