> Implemented in [#48](https://github.com/Addy010/Pygame-Space-Invaders/pull/48)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/gui/game_screen.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
The `GameScreen` is what houses the actual game entities and logic. This class also handles setup of the game including alien distribution and player selection, and so to restart the game it is as simple as parsing `force = True` into the `app.set_current_screen()` method as this will clear the existing entities and rebuild the game.

## Class Diagram
```mermaid
classDiagram
  direction LR
  Background --> GameScreen
  class Background{
    +AppContext app
    +pygame.sprite.Group stars
    +pygame.sprite.Group sprites
    -bool screen_setup

    +setup()
    +update()
  }
  class GameScreen{
    +pygame.sprite.Group alien_lasers
    +pygame.sprite.Group damageable_entities
    +Player player
    +list[Shield] shield
    +bool game_running
    +int alien_offset
    -int score
    -Text score_sprite
    -bool aliens_moving_right
    -int alien_move_limit

    +update_player()
    -move_aliens()
    -setup_gui()
    -draw_score()
    -pause_button_clicked_handler()
    -esc_clicked_handler()
  }
```

## Usage
To initialise the class the only parameter that needs parsing in is the `AppContext`, the important thing to remember is to call the `GameScreen.setup()` method before displaying the screen. This behaviour should be handled automatically when using the [[ScreenOption]] enum in combination with the `.set_current_screen()` method. One thing to note however is that to restart the game and redistribute the aliens etcetera, the force flag must be passed to the setup method or it will use the existing data to display the game effectively resuming it.

