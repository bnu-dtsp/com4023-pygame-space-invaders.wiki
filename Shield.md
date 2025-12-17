> Introduced in [#21](https://github.com/Addy010/Pygame-Space-Invaders/pull/21)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/shield.py)\
> Code author: [@lottieo](https://github.com/lottieo)

## Description
The `Shield` class represents one instance of a shield. The shield diminishes every time it is shot with a [`Laser`](https://github.com/Addy010/Pygame-Space-Invaders/wiki/Laser), from either the player or the aliens.

## Class Diagram
```mermaid
classDiagram
    pygame.sprite.Sprite --> Shield
    DamageableEntity --> Shield
    class pygame.sprite.Sprite{
      +pygame.Surface image
      +pygame.Rect rect
      
      +update()
    }
    class DamageableEntity {
      <<protocol>>
      +take_damage()
    }
    class Shield{
      +AppContext app
      +float x
      +float y
      +int width
      +int height

      +take_damage(radius: int, laser: Laser)
    }
```

## Usage
An instance of a `Shield` class has the following properties:
```python
# defines the dimensions of the shield
self.width = width
self.height = height
# creates a pygame surface that supports transparency
self.image = pygame.Surface((self.width, self.height), pygame.SRCALPHA)
# creates a rectangular boundary
self.rect = self.image.get_rect(x=x, y=y)
# creates a precise pixel collision mask
self.mask = pygame.mask.from_surface(self.image)
# using custom Position class to track shields coordinates
self.position = Position(x, y)
```

To initialise the class, the function `create_shields()` is called in the setup function of the [`GameScreen`](https://github.com/Addy010/Pygame-Space-Invaders/wiki/GameScreen) class.

### Creating shields
The `create_shields()` function is called to initialise a number of instances of a `Shield`. The function is outside of the `Shield` class as the class is focused on individual shield behaviours. This is a utility function. `create_shields()` has the following parameters:
```python
def create_shields(
    app, # The application context
    width: int = 200, # Width of a shield
    height: int = 100 # Height of a shield
):
```
#### Positioning Logic
The positioning logic ensures shields are evenly distributed according to the number of shields and the screen size. The number of instances of a Shield can be altered with the variable `num_shields`.
```python
screen_width = app.width
num_shields = 4

# Shield size is adapted depending on the game mode. Easy mode would use the dimension passed in.
if app.game_mode == GameMode.MEDIUM:
    height = 70
elif app.game_mode == GameMode.HARD:
    height = 50
    width = 150

# Positioning logic
spacing = (screen_width - (num_shields * width)) // (num_shields + 1)

shields = []
for i in range(num_shields):
    x = spacing + (i * (width + spacing))
    y = app.height - (app.height // 3)

    shield = Shield(app, x, y, width, height)
    shields.append(shield)

return shields
```

### Taking Damage 
The `take_damage()` function is responsible for visually representing damage when the laser collides with a shield. This is a required protocol as a `DamageableEntity`. The damage done is relative to the strength of the alien that fired the colliding laser, and is passed in as `radius`.

```python
def take_damage(self, radius: int, laser: Laser):
    """
    Creates circle of damage on the shield at position of Laser collision

    :param radius: int - (factor of) the circle of damage's radius
    :param laser: Laser - laser object causing damage
    """
    # Calculate the relative position of the lasers impact.
    damage_x = int(laser.position.x - self.position.x)
    damage_y = int(laser.position.y - self.position.y)
    
    # Error handling. Prevents out of range errors of the damage coordinates.
    damage_x = max(0, min(damage_x, self.width - 1))
    damage_y = max(0, min(damage_y, self.height - 1))

    # Create a transparent surface for damage to be drawn on to.
    mask = pygame.Surface((self.width, self.height), pygame.SRCALPHA)

    # Depending on if the laser is being fired by the alien or player, ensures the centre of damage is adjusted to occur at a visible impact point.
    if laser._speed > 0:
        damage_y += radius
    else:
        damage_y -= radius

    # An opaque circle is drawn onto the mask surface.
    pygame.draw.circle(mask, (0, 0, 0, 255), (damage_x, damage_y), radius * 2)

    # BLEND_RGBA_SUB is used to subtract the circle from the shield image.
    self.image.blit(mask, (0, 0), special_flags=pygame.BLEND_RGBA_SUB)

    # Collision mask is regenerated to reflect the new shield surface.
    self.mask = pygame.mask.from_surface(self.image)
``` 


