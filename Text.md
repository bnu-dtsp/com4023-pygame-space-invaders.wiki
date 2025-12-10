> Implemented in [#48](https://github.com/Addy010/Pygame-Space-Invaders/pull/48)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/gui/widgets/text.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
The `Text` class allows for a text box to be placed on the screen. The purpose of the class is to simplify the process of creating and rendering the font, placing it on a surface and displaying it as a sprite.

## Class Diagram
```mermaid
classDiagram
  class Text{
    +AppContext app
    +str text
    +tuple[int, int, int] colour
    +Position pos
    +pygame.font.Font font
    +pygame.Surface image
    +pygame.Rect rect
  }
```

## Usage
This class should be instatiated by using the following constructor...
```python
def __init__(self, app, text: str, font_size: int, colour: tuple[int, int, int], pos: Position):
```
Once instatiated, a reference to the object does not need to be stored as a reference is automatically stored in the current screen's sprite group. Note the `pos` argument relates to the center of the text box.
<img width="603" height="115" alt="image" src="https://github.com/user-attachments/assets/672b2af0-84d3-48de-a795-15cc00b02248" />

