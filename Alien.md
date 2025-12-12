> Introduced in [#12](https://github.com/Addy010/Pygame-Space-Invaders/pull/12)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/aliens/alien.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
The `Alien` class represents each alien entity and is the base class for all three of the subclasses `WeakAlien`, `MediumAlien`, `StrongAlien`. This base class is not meant to be instantiated itself and instead the three subclasses should be used. These subclasses predefine different parameters to ensure each type of alien has the correct configuration.

## Class Diagram
```mermaid
classDiagram
    pygame.sprite.Sprite --> AnimatedEntity
    AnimatedEntity --> Alien
    DamageableEntity --> Alien
    LaserFiringEntity --> Alien
    Alien --> WeakAlien
    Alien --> MediumAlien
    Alien --> StrongAlien
    class pygame.sprite.Sprite{
      +pygame.Surface image
      +pygame.Rect rect
      
      +update()
    }
    class AnimatedEntity{
      +list[pygame.Surface] images
      +int a_interval
      +bool a_wait
      +int a_gap
      +Position position
      +pygame.Mask mask
      -int current_index
      -int frame_counter
      
      +load_images()
      +update_image()
    }
    class DamageableEntity {
      <<protocol>>
      +take_damage()
    }
    class LaserFiringEntity {
      <<protocol>>
      +fire_laser()
    }
    class Alien{
      +AppContext app
      +Position base_position
      +Position position
      +AlienHealthBar health_bar
      +float fire_prob
      -int health
      -int damage 
      -bool is_alive
      -bool moving_right
      -int move_limit
      -int move_speed
      
      +take_damage()
      +fire_laser()
      +can_fire()
    }
    class WeakAlien {
    }
    class MediumAlien {
    }
    class StrongAlien {
    }
```

## Usage
This entity has been turned into a package, this means despite each alien type being in a different file, they can be imported with one statement as detailed later. As mentioned above this class should be used as a base for child classes defining types of alien. The initialiser for the base class is below:
```python
def __init__(
    self,
    app: AppContext,
    health: int,  # The health value of the alien
    damage: int,  # The amount of damage each laser inflicts
    fire_prob: float,  # The probability that a laser is fired each tick (between 0 and 1)
    image_dir: str,  # The directory containing the animation frames
    a_gap: int,  # The gap between each animation cycle
    position: Position,  # The base position of the alien
    moving_right: bool,  # Initial movement direction
    array_pos: tuple[int, int]  # The position of the alien in the app.aliens array (row, column)
    *groups: pygame.sprite.Group
):
```
Many of these attributes can be defined per subclass easing the instantiation of each individual alien. For example, the initialiser for the `WeakAlien` class is below and `health`, `damage`, `fire_prob`, `image_dir` and `a_gap` attributes have been passed by the subclass.
```python
def __init__(self, app: AppContext, position: Position, moving_right: bool, array_pos: tuple[int, int], *groups: pygame.sprite.Group):
    super().__init__(app, 40, 5, 0.004, "weak", 0, position, moving_right, array_pos, *groups)
```

#### Laser Firing
The laser firing used random timing. Only the bottom layer of aliens can fire, and the stronger aliens have a higher probability of firing lasers. There is also a modifier applied to this probability so as the number of aliens decreases (from being killed), the probability of firing also increases. This means that the game becomes steadily harder as you progress. The `fire_laser()` method for the aliens is below...

```python
def fire_laser(self, angle: float) -> None:
    """
    Fires a laser from 25px below the alien's position.
    :param angle: float - the angle of the laser in radians
    :return:
    """
    # Use cooldown to only allow firing a laser to a maximum of once every second
    if self._laser_cooldown <= 0:
        from entities.player import Player
        from entities.shield import Shield
        new_pos = self.position.copy()
        new_pos.y += 25
        laser = Laser(self.app, self, new_pos, self.damage, angle, 10, [Player, Shield])
        self.app.game_screen.alien_lasers.add(laser)
        self._laser_cooldown = 30
```

#### Package Details
The alien classes have been turned into a package by placing an `__init__.py` file in the `aliens` directory. This file also defines the weak, medium and strong alien classes so that these can be imported all as part of the `aliens` package. For example, this syntax can import all 3 alien types...
```python
from entities import aliens
# Instantiation:
# aliens.Weak(...)
# aliens.Medium(...)
# aliens.Strong(...)
```
As opposed to this syntax...
```python
from entities.aliens.alien_weak import AlienWeak
from entities.aliens.alien_medium import AlienMedium
from entities.aliens.alien_strong import AlienStrong
# Instantiation:
# AlienWeak(...)
# AlienMedium(...)
# AlienStrong(...)
```

As a result of this structure, aliens can be defined like below:
```python
from entities import aliens 

# Weak alien at position (50, 100) with movement beginning in the right direction
aliens.Weak(self.app, Position(50, 100), True, (0, 0))
```