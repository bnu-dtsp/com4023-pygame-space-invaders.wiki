> Introduced in [#48](https://github.com/Addy010/Pygame-Space-Invaders/pull/48)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/helpers/game_mode.py)\
> Author: [@Addy010](https://github.com/Addy010)

## Description
The `GameMode` enumeration is used to define which of the three difficulties (player types) the game runs with: easy, medium or hard. Using an enum for this means that you can save time writing safety checks to ensure that the difficulty is a valid type, and instead only have to check which of the three types it is. When the game starts, the default game mode is medium, this can then be changed in the [[SettingsScreen]].

## Enum
```python
class GameMode(Enum):
    """
    Represents the game mode.
    """
    EASY = 0
    MEDIUM = 1
    HARD = 2
```