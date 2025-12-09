> Introduced in [#36](https://github.com/Addy010/Pygame-Space-Invaders/pull/36)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/aliens/alien_health_bar.py)\
> Code Author: [@Addy010](https://github.com/Addy010)

## Description
The `AlienHealthBar` class is used to represent the health of the attached alien. It is designed to only appear when the health of the alien falls below 100% and is colour coded to show the level of health. The colour scale is as follows
| Health % | Colour |
| :------: | :----: |
|   <100%  | green  |
|   <50%   | orange |
|   <20%   |  red   |

An example of each stage can be seen below:

<img width="323" height="91" alt="Screenshot 2025-12-07 at 11 08 31 copy" src="https://github.com/user-attachments/assets/e1d0170f-2b58-4f09-8316-bfdb20cbc201" />

## Class Diagram
```mermaid
classDiagram
    pygame.sprite.Sprite --> AlienHealthBar
    class pygame.sprite.Sprite{
      +pygame.Surface image
      +pygame.Rect rect
      
      +update()
    }
    class AlienHealthBar{
      +AppContext app
      +int width
      +int height
      +tuple[int, int, int] health_color
      -Position alien_pos
      -int alien_health 
      -int max_health
      
      +update_pos()
      -draw_health_rect()
    }
```

## Usage
The `AlienHealthBar` class constructor has the following parameters:
```python
def __init__(
    self, 
    app: AppContext, 
    alien_pos: Position, 
    alien_width: int, 
    alien_height: int, 
    health: int, 
    max_health: int, 
    *groups: pygame.sprite.Group
):
```
Each alien has a single health bar attached to it assigned to the attribute `.health_bar`. When the health of the alien is updated, this should be reflected in the health bar entity by making the following changes to the `Alien` health property setter:
```python
@health.setter
def health(self, value):
    """Property setter for alien health"""
    self._health = value if value > 0 else 0
    self.health_bar.health = self.health  # <- Set health bar health here
```
This ensures the health value stays in sync across objects. The only other change required to the `Alien` class is to call the health bar `update_pos()` method within the `Alien.update()` method. One important thing to remember is that this call must happen **before** any position changes occur to the alien, this is due to the fact the aliens are drawn before the position changes and so the health bars should also be drawn before these changes, otherwise the two entities will be one pixel out of sync. This is an example of the start of the alien `update()` method:
```python
def update(self, dp):
    super().update(dp)
    self.health_bar.update_pos()
```