> Introduced in [#17](https://github.com/Addy010/Pygame-Space-Invaders/pull/17)\
> Source code: [LINK](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/app_context.py)\
> Code author: [@Addy010](https://github.com/Addy010)

## Description
This is the central class for the whole application. It stores global variables as well as manages app run state and registers event listeners. The class should be instantiated once at the beginning of the program and passed throughout the application to ensure all objects are kept in sync.

## Class Diagram
```mermaid
classDiagram
  class AppContext {
    +str title
    +int width
    +int height
    +bool running
    +Clock clock
    +pygame.Surface surface
    +list[list[Alien]] aliens
    +float alien_move_speed
    +float alien_move_speed_queue
    +int max_alien_lasers
    +ScreenOption current_screen
    +GameScreen game_screen
    +PauseScreen pause_screen
    +SettingsScreen settings_screen
    +GameMode game_mode
    -dict[ScreenOption, dict[int, list[Callable[[pygame.event.Event, "AppContext"], None]]]] event_handlers

    +get_current_screen()
    +set_current_screen()
    +start()
    +stop()
    +add_listener()
    +clear_listeners()
    +handle_event()
    -setup_event_handlers()
  }
```

## Usage

#### App Setup
The app constructor is below:
```python
def __init__(
    self, 
    title: str, 
    width: int, 
    height: int
):
```
To setup and start the app use the code below:
```python
app = AppContext("Space Invaders", 1350, 750)
app.start()
```

#### Starting and Stopping
To start the application use the following method:
```python
app.start()
# OR
app.running = True
```
This should only be called once per execution of the program. To end the program and break the run loop use the following method:
```python
app.stop()
# OR
app.running = False
```

#### Event Listeners
Event listeners (e.g. key pressed) should be added using the app context. To do this you use the `addListener` method
and include the event type and callback function as parameters. For example, the following snippet will quit the 
game when the escape key is pressed:

```python
import pygame
from app_context import AppContext

# Callback function, must have both parameters even if not used
def keydownCallbackFunction(event: pygame.event.Event, app: AppContext):
    if event.key == pygame.K_ESCAPE:
        app.stop()

# App setup (in main.py)
app = AppContext("Demo App", 200, 100)
app.add_listener(pygame.KEYDOWN, keydownCallbackFunction)
app.start()

# Main game loop
while app.running:
    for event in pygame.event.get():
        app.handle_event(event)
```
To clear event listeners for an event type, the method `clearListeners` can be used. For example, the following snippet
will clear all listeners which act on a key press:
```python
app.clearListeners(pygame.KEYDOWN)
```