> Implemented in [#48](https://github.com/Addy010/Pygame-Space-Invaders/pull/48)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/gui/widgets/button.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
The `Button` class is the base to two sub classes, `TextButton`, `ImageButton` and `ChoiceButton`. The `Button` class simply sets up the relevant event listeners so that the sub classes can focus on visual implementation.

## Class Diagram
```mermaid
classDiagram
  Button --> TextButton
  Button --> ImageButton
  Button --> ChoiceButton
  class Button{
    +AppContext app
    +pygame.Surface surface
    +pygame.Rect rect
    +Callable[[pygame.event.Event, object], None] callback

    -button_clicked_handler()
  }
  class TextButton{
    +pygame.Surface button_surface
    +tuple[int, int] size
    +str text
    +pygame.font.Font font
    +tuple[int, int, int] colour
    +bool hovering

    -draw_button()
    -button_hover_handler()
  }
  class ImageButton{
  }
  class ChoiceButton{
    +pygame.Surface button_surface
    +pygame.Surface icon
    +tuple[int, int] size
    +str text
    +pygame.font.Font font
    +tuple[int, int, int] colour
    +bool hovering
    +Callable[[pygame.event.Event, object], None] proxied_callback
    +ChoiceButtonGroup choice_group
    -bool selected

    -draw_button()
    -button_hover_handler()
    -choice_selected_handler()
  }
```

## Usage
All of these buttons can be instantiated without saving a reference to the object, a link to the current screens sprite group is made automatically and so when the screen is refreshed, the connection is broken and the built in garbage collection algorithm will remove it from memory. This means a button could be defined as follows in a screen's setup method...
```python
def setup(self, force: bool = False):
    if super().setup(force):
        center_x = self.app.width / 2
        TextButton(self.app, "Resume", Position(center_x, 310), self._resume_game)
        TextButton(self.app, "Restart", Position(center_x, 390), self._restart_game)
        TextButton(self.app, "Back to Menu", Position(center_x, 470), self._quit_game)
```

The callback method works in the same way as the event listener callback methods described in [[AppContext]]. These methods will be called when the button is clicked.

#### TextButton
The text button is used to display text in a button with a grey border, which on hovering turns white. There are a few parameters with default values and these should not be overwritten unless there is a specific requirement as doing so will differentiate them from the rest of the design language.
```python
def __init__(
        self,
        app,
        text: str,
        pos: Position,
        callback: Callable[[pygame.event.Event, object], None],
        size: tuple[int, int] = (400, 60),
        font_size: int = 30,
        colour: tuple[int, int, int] = (255, 255, 255),
):
```

https://github.com/user-attachments/assets/7a17723c-2b31-4b88-99a7-7871123fb8c6

#### ImageButton
The image button does not include any additional methods or attributes and is instead a shortcut for the image loading logic which resides in the `ImageButton` constructor. This makes the code on the screen setup cleaner as all that is needed is the instantiation of the class rather than image loading logic for every button.

<img width="46" height="48" alt="Screenshot 2025-12-09 at 22 04 11" src="https://github.com/user-attachments/assets/97bec893-fa46-4fc1-b394-300f1c510ff7" />

#### ChoiceButton
The choice button works much like an HTML radial input type. It uses an additional helper class (`ChoiceButtonGroup`) to group a set of `ChoiceButton` objects together and only allows one to be selected at a time. The `ChoiceButtonGroup` is a child of the `pygame.sprite.Group` class and adds a restriction to ensure that only `ChoiceButton` entities can be added to the group, as well as adding an additional method to get the selected button. The class diagram for this is below.
```mermaid
classDiagram
  direction LR
  pygame.sprite.Group --> ChoiceButtonGroup
  class pygame.sprite.Group {
    +add()
  }
  class ChoiceButtonGroup {
    +get_selected()
  }
```
<img width="422" height="184" alt="Screenshot 2025-12-09 at 22 10 18" src="https://github.com/user-attachments/assets/1f21f3f2-d9ec-4baf-b29f-f2a006ed1a4d" />
