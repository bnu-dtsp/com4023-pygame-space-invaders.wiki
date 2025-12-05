> Introduced in [#12](https://github.com/Addy010/Pygame-Space-Invaders/pull/12)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/aliens/alien.py)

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
      -int health
      -int damage 
      -bool is_alive
      -bool moving_right
      -int move_limit
      -int move_speed
      
      +take_damage()
      +fire_laser()
    }
    class WeakAlien {
    }
    class MediumAlien {
    }
    class StrongAlien {
    }
```

## Usage
As mentioned above this class should be used as a base for child classes defining types of alien. The initialiser for the base class is below:
```python
def __init__(
    self,
    app: AppContext,
    health: int,  # The health value of the alien
    damage: int,  # The amount of damage each laser inflicts
    image_dir: str,  # The directory containing the animation frames
    a_gap: int,  # The gap between each animation cycle
    position: Position,  # The base position of the alien
    moving_right: bool,  # Initial movement direction
    *groups: pygame.sprite.Group
):
```
Many of these attributes can be defined per subclass easing the instantiation of each individual alien. For example, the initialiser for the `WeakAlien` class is below and `health`, `damage`, `image_dir` and `a_gap` attributes have been passed by the subclass.
```python
def __init__(self, app: AppContext, position: Position, moving_right: bool, *groups: pygame.sprite.Group):
    super().__init__(app, 40, 5, "weak", 0, position, moving_right, *groups)
```
As a result of this structure, aliens can be defined like below:
```python
# Weak alien at position (50, 100) with movement beginning in the right direction
WeakAlien(self.app, Position(50, 100), True)
```