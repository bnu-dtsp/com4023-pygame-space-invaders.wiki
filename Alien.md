> First added \
> Source code: [LINK](url)

## Description
PLACEHOLDER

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