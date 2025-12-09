> Implemented in [#50](https://github.com/Addy010/Pygame-Space-Invaders/pull/50)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/gui/success_screen.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
The `SuccessScreen` is triggered when the player kills the final alien, winning the game. The screen consists of the player's score before they died, as well as a button to restart the game, and another to go back to the start screen.

## Class Diagram
```mermaid
classDiagram
  direction LR
  Background --> SuccessScreen
  class Background{
    +AppContext app
    +pygame.sprite.Group stars
    +pygame.sprite.Group sprites
    -bool screen_setup

    +setup()
    +update()
  }
  class SuccessScreen{
    -restart_game()
    -quit_game()
  }
```

## Usage
To initialise the class the only parameter that needs parsing in is the `AppContext`, the important thing to remember is to call the `SuccessScreen.setup()` method before displaying the screen. This behaviour should be handled automatically when using the [[ScreenOption]] enum in combination with the `.set_current_screen()` method. For the `SuccessScreen` however it is important it is always loaded with the force flag set to true, otherwise the latest score will not be drawn.
