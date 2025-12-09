> Implemented in [#10](https://github.com/Addy010/Pygame-Space-Invaders/pull/10)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/gui/background.py)\
> Code Author: [@ElectroSpirit](https://github.com/ElectroSpirit)

## Description
PLACEHOLDER

## Class Diagram
```mermaid
classDiagram
  Background --> GameScreen
  Background --> PauseScreen
  Background --> SettingsScreen
  Background --> StartScreen
  Background --> FailScreen
  Background --> SuccessScreen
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
  class PauseScreen{
    -resume_game()
    -restart_game()
    -quit_game()
  }
  class SettingsScreen{
    +ChoiceButtonGroup mode_choices

    -choice_selected()
    -main_menu()
  }
  class StartScreen{
    -start_game()
    -nav_settings()
    -quit_game()
  }
  class FailScreen{
    -restart_game()
    -quit_game()
  }
  class SuccessScreen{
    -restart_game()
    -quit_game()
  }
```

## Usage
PLACEHOLDER