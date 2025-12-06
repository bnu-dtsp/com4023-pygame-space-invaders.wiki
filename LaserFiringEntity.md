> Introduced in [#31](https://github.com/Addy010/Pygame-Space-Invaders/pull/31)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/helpers/entity_protocols.py#18)\
> Author: [@Addy010](https://github.com/Addy010)

## Description
The `LaserFiringEntity` protocol is used to establish any sprite that can fire a laser. This protocol is used to ensure that all sprites that can fire lasers have a consistent implementation.
> Note:
> See [[Laser]] documentation for details on how to instantiate and use the laser class.

## Implementation
To implement `LaserFiringEntity` there are a couple of requirements. First it needs to be inherited by the class like below:
```python
class Alien(LaserFiringEntity):
```
Next, the `fire_laser(angle: float) -> None` method must be defined. This method needs to have the same signature (so same parameters and return type) as in the protocol otherwise it will raise an exception, the code within however can be different. Usually this would be instantiating a `Laser` object but could include other actions like sound effects etc. For example, this is the implementation for the `Alien` class:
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
> Note: for details on why the `Player` and `Shield` classes are imported at runtime in this method, see [here](https://github.com/Addy010/Pygame-Space-Invaders/wiki/Laser#circular-import-issue)

Once this is implemented, the entity should now be able to fire a laser whenever this method is called.