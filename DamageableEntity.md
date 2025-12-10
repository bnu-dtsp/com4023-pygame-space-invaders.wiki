> Introduced in [#31](https://github.com/Addy010/Pygame-Space-Invaders/pull/31)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/helpers/entity_protocols.py#L12)\
> Author: [@Addy010](https://github.com/Addy010)

## Description
The `DamageableEntity` protocol is used to establish any sprite that can take damage from a collision with a laser. This protocol is used to ensure that all sprites that can take damage have a consistent implementation to avoid errors in the collision logic of the laser.

## Implementation
To implement `DamageableEntity` there are a few requirements. First it needs to be inherited by the class like below:
```python
class Alien(DamageableEntity):
```
Next, the object needs to be added the `damageableEntities` group in the `AppContext`. This can be done in the initialiser in the same way that all objects are added the `app.sprites` group...
```python
groups += (app.sprites, app.damageableEntities)
super().__init__(*groups)
# OR
app.damageableEntities.add(self)
```
The last requirement is that the `take_damage(damage: int, laser: Laser) -> None` method is defined. This method needs to have the same signature (so same parameters and return type) as in the protocol otherwise it will raise an exception, but the implementation of the actual code within the method can be anything. Usually this would be decreasing a `health` attribute by the `damage` value, but extra actions like running a method when heath reaches 0 etc can also be added here. For example, this is the implementation for the alien class:
```python
def take_damage(self, damage: int, laser: Laser):
    """
    Reduces the alien's health by the given amount.
    :param damage: int - The amount to reduce the alien's health by
    """
    self.health -= damage
    if self.health <= 0:
        self._is_alive = False
        self.kill()
```
Once this is implemented, the entity should now take damage whenever a laser hits it.