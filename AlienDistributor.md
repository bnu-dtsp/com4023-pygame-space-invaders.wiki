> Introduced in [#23](https://github.com/Addy010/Pygame-Space-Invaders/pull/23)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/helpers/alien_distributor.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
The `AlienDistributor` class is used to lay out the [[Alien]] entities on the main window. It allows the three alien types (`AlienWeak`, `AlienMedium` and `AlienStrong`), to be laid out using a given ratio. These are laid out with weaker aliens at the bottom, moving up to stronger aliens at the top, with placement beginning from the outer edges of each row.

## Class Diagram
```mermaid
classDiagram
  class AlienDistributor {
    +AppContext app
    +int rows
    +int cols
    -int strong_aliens
    -int medium_aliens
    -int weak_aliens
    -int padding_top
    -int padding_sides
    -int horizontal_gap

    +distribute()
    +place_alien()
  }
```

## Usage
The constructor for this class is below:
```python
def __init__(
    self, 
    app: AppContext, 
    rows: int, 
    cols: int, 
    padding_top: int, 
    padding_sides: int
):
```
To distribute the aliens, the distributor first needs to be instantiated. Then the `distribute` method can be called passing the ratio of weak : medium : strong aliens as parameters. For example, below is the implementation for 3 rows of 10 aliens with 100px of padding along the top and 150px of padding on each side. The aliens are then distributed in the ratio 14 : 12 : 4.
```python
alien_distributor = AlienDistributor(app, 3, 10, 100, 150)
app.aliens = alien_distributor.distribute(14, 12, 4)
```
The `distribute()` method returns a 2D array `list[list[Alien]]` to fulfil the specification laid out in the assessment brief.