> Introduced in [#15](https://github.com/Addy010/Pygame-Space-Invaders/issues/15)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/player.py)\
> Code author: [@ElectroSpirit](https://github.com/ElectroSpirit)

## Description
The `Player` class represents each player entity and is the base class for all three of the subclasses `LightShip`, `MediumShip`, `HeavyShip`. By creating player instances, a fully functioning player with attributes will be available which can then be controlled on screen by the end user, or used in unit tests.

## Class Diagram
```mermaid
classDiagram
    %% RELATIONSHIPS

    pygame.sprite.Sprite --> Player
    DamageableEntity --> Player
    LaserFiringEntity --> Player

    Player --> LightShip : "instance"
    Player --> MediumShip : "instance"
    Player --> HeavyShip : "instance"
    Player o-- HealthBar : "creates & owns"
    Player --> Laser : "fires"
    Player --> Position : "uses for laser origin"
    Player --> ScreenOption : "switches screen"
    Player --> Alien : "laser target"
    Player --> Shield : "laser target"
    
    %% INTERFACES USED

    class DamageableEntity {
      <<protocol>>
      +take_damage()
    }
    class LaserFiringEntity {
      <<protocol>>
      +fire_laser()
    }

    %% PLAYER CLASS
    class Player{

-_speed: int                       
-_health: int                      
-_lives: int                       
-_damage: int                      
-_sprite_img: str                  
-_laser_cooldown: int 
                                    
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

    %% RELATED CLASSES
    class HealthBar {
        + health: int
        + update_pos(position)
        + kill()
    }

    class Laser {
        + Laser(app, owner, position, damage, angle, speed, valid_targets)
    }

    class Position {
        + x: float
        + y: float
    }

    class Alien {
        <<DamageableEntity>>
    }

    class Shield {
        <<DamageableEntity>>
    }
```

## Player Functionality
The player class is responsible for:
- Handling keyboard input and updating the player’s position
- Restricting the player to the playable screen area
- Managing player health and lives, including health bar
- Firing lasers at enemies and taking damage
- Playing sound effects for shooting and damage

## Key Methods
`update()`
- Reads keyboard input.
- Moves the player left/right.
- Enforces screen boundaries.
- Handles laser firing logic and cooldown.
- Updates health bar position.

`fire_laser()`
- Spawns a new Laser instance slightly above the ship.
- Sets cooldown (20 frames).
- Plays sound effect.

`take_damage()`
- Reduces player health.
- Plays hit sound.
If health reaches zero:
- Lose a life
- Reset health
- Plays death sound
- If out of lives, switch to FAIL screen

`play_sound()`
- Loads and plays a sound effect

`kill()`
- Removes player from game
- Destroys health bar

## Creating an Instance of Player
To create an instance of player, call the Player class and set values. An example is given below.
```
my_player = Player(
    app=app,
    speed=5,
    health=20,
    lives=3,
    damage=10,
    sprite_img="my_ship_image.png"
)
```

## Future Features
- Add animations for movement or damage.
- Allow diagonal movement.
- Background music dependant on which Player instance (ship type) was chosen