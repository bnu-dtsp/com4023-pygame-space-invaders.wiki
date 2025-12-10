> Introduced in [#36](https://github.com/Addy010/Pygame-Space-Invaders/pull/36)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/health_bar.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
The `HealthBar` class (named `AlienHealthBar` when introduced) is used to represent the health of the attached entity. It is designed to only appear when the health of the entity falls below 100% and is colour coded to show the level of health. The colour scale is as follows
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
    pygame.sprite.Sprite --> HealthBar
    class pygame.sprite.Sprite{
      +pygame.Surface image
      +pygame.Rect rect
      
      +update()
    }
    class HealthBar{
      +AppContext app
      +int width
      +int height
      +tuple[int, int, int] health_color
      -Position entity_pos
      -int entity_health 
      -int max_health
      -bool always_show
      
      +update_pos()
      -draw_health_rect()
    }
```

## Usage
The `HealthBar` class constructor has the following parameters:
```python
def __init__(
    self, 
    app: AppContext, 
    entity_pos: Position, 
    entity_width: int, 
    entity_height: int, 
    health: int, 
    max_health: int, 
    always_show: int
    *groups: pygame.sprite.Group
):
```
Each entity has a single health bar attached to it assigned to the attribute `.health_bar`. When the health of the entity is updated, this should be reflected in the health bar entity by making the following changes to its health property setter:
```python
@health.setter
def health(self, value):
    self._health = value if value > 0 else 0
    self.health_bar.health = self.health  # <- Set health bar health here
```
This ensures the health value stays in sync across objects. The only other change required to the entity's class is to call the health bar `update_pos()` method within the `.update()` method. One important thing to remember is that this call must happen **before** any position changes occur to the entity, this is due to the fact the entities are drawn before the position changes and so the health bars should also be drawn before these changes, otherwise the two entities will be one pixel out of sync. This is an example of the start of the alien `update()` method:
```python
def update(self, dp):
    super().update(dp)
    self.health_bar.update_pos()
```