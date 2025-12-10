## Entrypoint
The entrypoint of the application is `main.py`. From here the environment in initialised and the `AppContext` is instantiated which should be propagated throughout the application to keep everything in sync. This main file should not contain any extra configuration for setting up sprites or other entities, this configuration should be placed in the respective screen's setup method. Read more [[here|Background]].

## Game Loop
The `main.py` file also houses the main game loop. This is the top most loop that runs the update methods across screens and entities, and controls the frame rate. The main game loop also checks for events and forwards them to the app context to be handled accordingly. Below is the flowchart to show the process of this main loop
```mermaid
flowchart TB
    A(["Start"]) --> B[["Init App"]]
    B --> C["Start app"]
    C --> D{"Is app running?"}
    D -- No --> E(["End"])
    D -- Yes --> F{"Event triggered?"}
    F -- No --> G["Update sprites"]
    G --> H["Update screen"]
    H --> I["Clear screen"]
    I --> J["Draw sprites"]
    J --> K["Run app queue"]
    K --> D
    F -- Yes --> L{"Is event quit?"}
    L -- No --> M{"Handle event"}
    M --> F
    L -- No --> N["Stop app"]
    N --> D

```
 
