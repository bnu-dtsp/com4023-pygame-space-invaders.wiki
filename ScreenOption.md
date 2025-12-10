> Introduced in [#48](https://github.com/Addy010/Pygame-Space-Invaders/pull/48)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/gui/helpers/screen_option.py)\
> Author: [@Addy010](https://github.com/Addy010)

## Description
The `ScreenOption` enumeration is used to define which of the screens is currently active. This enum is used primarily by the app context with public methods to `get_current_screen()` and `set_current_screen()` to get and set the current screen respectively. Using an enum for this means that you can save time writing safety checks to ensure that the difficulty is a valid type, and instead only have to check which of the three types it is. When the game starts, the default screen is `START` which brings you to the [[StartScreen]].

## Enum
```python
class ScreenOption(Enum):
    """
    This enum defines the possible screens that can be displayed within the app
    """
    GAME = 0
    PAUSE = 1
    SETTINGS = 2
    START = 3
    FAIL = 4
    SUCCESS = 5
```

## Usage
#### Set Current Screen
As mentioned before this enum is primarily used to set the current screen. For example below is the implementation to set the current screen to the [[GameScreen]]...
```python
app.set_current_screen(ScreenOption.GAME)
```
The `set_current_screen()` method automatically takes care of setting up the screen or not depending on whether it has already been setup, but this setup behaviour can be forced by passing True for the force parameter, like below...
```python
app.set_current_screen(ScreenOption.GAME, True)
```

#### Get Current Screen
The `get_current_screen()` method also makes use of this enum, however it returns the actual screen object rather than an instance of the enum. For example if you were in the settings screen, the method would return the following...
```python
screen = app.get_current_screen()
print(type(screen))
# <class 'gui.settings_screen.SettingsScreen'>