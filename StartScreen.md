> Implemented in [#48](https://github.com/Addy010/Pygame-Space-Invaders/pull/48)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/gui/start_screen.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
The `StartScreen` is the first screen that appears when opening the application. This screen provides a nice entry point for the user and gives three options: 
* **Start Game** - launches the `GameScreen`
* **Settings** - launches the `SettingsScreen`
* **Quit Game** - calls app.stop() and ends execution of the program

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
