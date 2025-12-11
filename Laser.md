> Introduced in [#31](https://github.com/Addy010/Pygame-Space-Invaders/pull/31)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/laser.py)\
> Code author: [@Addy010](https://github.com/Addy010), [@ElectroSpirit](https://github.com/ElectroSpirit)

## Description
The `Laser` class represents the laser shot from either an alien or the player. This laser travels in the direction given until it hits an entity that satisfies both of the below:
* Conforms to the [[DamageableEntity]] protocol
* Is an instance (or child class) of any class in the `filter` list parameter

> Note:
> Please see documentation for [[DamageableEntity]] and [[LaserFiringEntity]] as these protocol implementations are required for entities that can be damaged by lasers and can fire lasers respectively

## Class Diagram
```mermaid
classDiagram
    pygame.sprite.Sprite --> AnimatedEntity
    AnimatedEntity --> Laser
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
      +pygame.Mask mask
      +Position position
      -int current_index
      -int frame_counter
      
      +load_images()
      +update_image()
    }
    class Laser{
      +AppContext app
      +int damage
      +float angle
      +Position position
      -LaserFiringEntity source
      -int speed 
      -list[type] entity_filter
      -tuple[float, float] diff_vector
      -Position base_position
      -bool dying
      
      +check_collision()
      +explode()
      -rotate_entity()
      -check_border_collision()
      -check_entity_collision()
    }
      
```

## Usage
The `Laser` class has the following parameters:
```python
def __init__(
    self,
    app: AppContext,
    source: LaserFiringEntity,  # The entity that fired the laser
    position: Position,  # The starting position of the laser (make sure to use position.copy() as passed by reference)
    damage: int,  # The amount of damage dealt by the laser
    angle: float,  # The angle measured in radians where up is 0
    speed: int,  # The amount of vertical pixels the laser moves per game tick
    entity_filter: list[type],  # The list of entities that can be damaged by the laser
    *groups: pygame.sprite.Group
):
```

#### Angle Info
The angle parameter is used to set the initial angle in radians of the laser. Also, this attribute has a public setter (below) which means the angle can be set retroactively. This could be used for example to implement homing lasers in further levels etc. For vertical only travel, pass `0` for up and `math.pi` for down.
```python
@angle.setter
def angle(self, angle):
    two_pi = 2 * math.pi
    if angle < 0:
        angle -= -two_pi * (angle // -two_pi)
        angle += two_pi
    elif angle > two_pi:
        angle -= two_pi * (angle // two_pi)
    self._angle = angle
```

#### Filter Info
The `filter` parameter should be used to define a list of entities that can be damaged by the laser. This allows the laser to pass through entities that shouldn't be damaged, even if they implement the [[DamageableEntity]] protocol. For example, when an alien fires a laser, it shouldn't damage an alien on a row further down. The `filter` type annotation is `list[type]`, this means that it should contain the classes for the entities that should be damaged, for example `[Alien, Shield]`.

#### Circular Import Issue 
A common error that is caused by this is to do with circular imports. For example, the alien lasers should be able to damage players and so the `Player` type is imported in the `alien.py` file as follows:
```python
from entities.player import Player
```
Also the player laser should be able to damage aliens, so the `Alien` type is imported in the `player.py` file as follows:
```python
from entities.aliens.alien import Alien
```
When the code is then run an exception is raised due to a circular import issue. This is due to the way python handles imports and it essentially follows these steps:
1. Python reads the `alien.py` file and sees that the `Player` class is imported
2. Starts running the `player.py` file and sees that the `Alien` class is imported
3. Would start reading the `alien.py` file again and end up in an infinite loop if Python didn't catch this and raise an exception

Unfortunately there is no real way to avoid this and so instead (although not usually best practice) the class typing should be imported at runtime in the `fire_laser()` method. Take the `Alien` class implementation below as an example:
```python
def fire_laser(self, angle: float) -> None:
    """
    Fires a laser from 25px below the alien's position.
    :param angle: float - the angle of the laser in radians
    :return:
    """
    from entities.player import Player
    from entities.shield import Shield
    new_pos = self.position.copy()
    new_pos.y += 25
    Laser(self.app, self, new_pos, self.damage, angle, 5, [Player, Shield])
```
As the classes are imported at runtime rather than in the initial file read by the interpreter, this circular import issue does not occur.

#### Fire Rate Limiting
Another issue that can arise is the rate at which lasers can be fired, especially if fired by the player. Without further restrictions a laser can be fired every frame (so 30 times a second). One way to restrict this is a cooldown counter. When a laser is fired, this cooldown counter would be set to the number of frames you want to wait until another laser can be fired. So for example, if you wanted a maximum of one laser per second, you would set the cooldown counter to 30. This cooldown counter would then be decremented to 0 each time the `update` method of the entity firing the laser is executed. Finally, when firing a laser, a check would be carried out to ensure that the cooldown was at 0 before allowing the action to continue. An example implementation of this is below:
```python
class Player(pygame.sprite.Sprite, LaserFiringEntity):
    def __init__(self, ...):
        ...
        self.laser_cooldown = 0  # Initialise cooldown attribute
    
    def fire_laser(self, angle):
        if self.laser_cooldown <= 0:  # Ensure cooldown is 0 before firing
            from entities.aliens.alien import Alien
            from entities.shield import Shield
            new_pos = self.position.copy()
            Laser(self.app, self, new_pos, self.damage, angle, 5, [Alien, Shield])
            self.laser_cooldown = 30  # Start cooldown period

    def update(self, dt):
        if self.laser_cooldown > 0:
            self.laser_cooldown -= 1  # Decrement cooldown counter
        keys = pygame.keys.get_pressed()
        if keys[pygame.K_SPACE]:
            self.fire_laser(0)  # Fire laser straight up on space bar pressed