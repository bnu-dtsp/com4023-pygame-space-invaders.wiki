> Implemented in [#12](https://github.com/Addy010/Pygame-Space-Invaders/pull/12)\
> Source Code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/helpers/position.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
This helper is used to keep consistency for coordinates throughout the application. It also means that positions can be passed by reference to other objects, rather than by value. This allows different entities and helpers to keep positions in sync without repeatedly passing the data between them.

## Class Diagram
```mermaid
classDiagram
   class Position {
     +int: x
     +int: y
     
     +to_tuple()
     +copy()
     +\_\_sub\_\_()
     +\_\_add\_\_()
     +\_\_eq\_\_()
    }
```

## Usage
To define a `Position` object, call the constructor with the x and y values as below:
```python
# Position object with x: 50, y: 100
pos = Position(50, 100)
```
For when passing a position by value is needed instead, the `copy()` method can be used. This method returns a duplicate of the current position so that changes to the new position does not effect the existing position.
```python
pos2 = pos.copy()
```
Position objects can also be used in the following mathematical operations and comparisons:
```python
pos1 = Position(50, 100)
pos2 = Position(100, 200)
posSum = pos1 + pos2 # Position(150, 300)
posSub = pos2 - pos1 # Position(50, 100)
pos1 == posSub # True
```