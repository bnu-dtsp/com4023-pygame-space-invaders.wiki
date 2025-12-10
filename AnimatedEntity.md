> Introduced in [#23](https://github.com/Addy010/Pygame-Space-Invaders/pull/23)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/helpers/animated_entity.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
This helper class inherits from `pygame.sprite.Sprite` and includes added functionality to play a series of images in a given directory as an animated entity. This class should not be instantiated directly and instead should be inherited by another class to define additional configuration.

## Class Diagram
```mermaid
classDiagram
    pygame.sprite.Sprite --> AnimatedEntity
    class pygame.sprite.Sprite{
      +pygame.Surface image
      +pygame.Rect rect
      +pygame.Mask mask
      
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
```

## Usage
The `AnimatedEntity` class has the following parameters in its constructor:
```python
def __init__(
    self, 
    images: list[str], 
    size: tuple[float, float], 
    angle: float, 
    interval: int, 
    gap: int, 
    position: Position, 
    *groups: pygame.sprite.Group
):
```

#### Animation Configuration
There are two parameters which configure the animation timings. First is the `interval`. This parameter sets how many ticks to wait between each animation frame. In our app, the tick speed is 30 per second so if you want to set an animation that repeats every second for example, you would need to divide 30 by the number of frames in the animation. Worth noting is that the `interval` value needs to be an integer so the result of this calculation would need to be rounded to a whole number. 

The other option is the `gap`. This parameter specifies the number of frames to wait before restarting the animation cycle. For a continuous animation set this to 0. The example process below configures an animation to take 10 ticks per frame, and wait 20 frames between cycles.

```mermaid
flowchart LR
    A(Frame 1) -->|Wait 10 ticks| B
    B(Frame 2) -->|Wait 10 ticks| C
    C(Frame 3) -->|Wait 10 ticks| D
    D(Wait 20 ticks) --> A
```

#### Image Loading
When calling the constructor, a list of image paths must be passed in, these paths must be relative from the `assets/sprites` directory. For example, if an image was at `PROJECT_ROOT/assets/sprites/aliens/alien.png`, it should be in the list as `aliens/alien.png`. Also worth noting that images are played in the order they are passed in the list. This method will pre-load each image at the correct size and rotation so that the file aren't being re-read every time the animation completes.

If there is a requirement to change the animation frames in runtime, the `load_images()` method should be called. This method takes the following parameters and replaces the existing pre-loaded images.
```python
def load_images(self, image_names: list[str], size: tuple[float, float], rotation: float = 0):
```
> **IMPORTANT**\
> After this method has been called, make sure the attribute `self.current_index` is set to 0, otherwise an index error could occur.
> The only exception to this rule is when you are sure that the existing number of frames is the same as the new ones, this functionality can be used to 'hotswap' the animation if needed (e.g. changing colour)