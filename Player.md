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

- _speed: int                       
- _health: int                      
- _lives: int                       
- _damage: int                      
- _sprite_img: str                  
- _laser_cooldown: int 
                                    
+ app: App                          
+ image: Surface                    
+ rect: Rect                        
+ mask: Mask                        
+ health_bar: HealthBar             
+ laser_cooldown: int               
+ full_health: int  
      
      +update()
      +play_sound()
      +take_damage()
      +fire_laser()
      +kill()
    }
    class LightShip {
    }
    class MediumShip {
    }
    class HeavyShip {
    }
```
