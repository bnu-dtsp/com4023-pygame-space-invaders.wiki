> Implemented in [#48](https://github.com/Addy010/Pygame-Space-Invaders/pull/48)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/gui/settings_screen.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
The `SettingsScreen` allows the user to change the player ship between three modes, `easy`, `medium` and `hard`. These ships each have different healths and movement speeds and allows the user to have a more interactive experience.
<img width="1462" height="894" alt="Screenshot 2025-12-09 at 21 14 46" src="https://github.com/user-attachments/assets/422f7609-b424-447f-a20f-e00aa993de9d" />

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
  class SettingsScreen{
    +ChoiceButtonGroup mode_choices

    -choice_selected()
    -main_menu()
  }
```

## Usage
To initialise the class the only parameter that needs parsing in is the `AppContext`, the important thing to remember is to call the `SettingsScreen.setup()` method before displaying the screen. This behaviour should be handled automatically when using the [[ScreenOption]] enum in combination with the `.set_current_screen()` method.