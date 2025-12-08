> Introduced in [#](https://github.com/Addy010/Pygame-Space-Invaders/pull/12)\ ADD LINK AND NUMBER HERE
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/aliens/alien.py)\ SOURCE CODE LINK HERE
> Author: [@Addy010](https://github.com/Addy010) MY  LINK HERE

## Description
The `Player` class represents each player entity and is the base class for all three of the subclasses `LightShip`, `MediumShip`, `HeavyShip`.

## Class Diagram
```mermaid
classDiagram
    pygame.sprite.Sprite --> Player
    DamageableEntity --> Player
    LaserFiringEntity --> Player
    Player--> LightShip
    Player--> MediumShip
    Player--> HeavyShip

    class pygame.sprite.Sprite{
      +pygame.Surface image
      +pygame.Rect rect

      +update()
}
    class DamageableEntity {
      <<protocol>>
      +take_damage()
    }
    class LaserFiringEntity {
      <<protocol>>
      +fire_laser()
    }
    class Player{
I DUNNO CHECK THIS
      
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
