> Introduced in [#15](https://github.com/Addy010/Pygame-Space-Invaders/issues/15)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/player.py)\
> Code author: [@ElectroSpirit](https://github.com/ElectroSpirit)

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
