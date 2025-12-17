> Author: [Lottie Oldroyd](https://github.com/lottieo)

# Requirement
The four green barriers should diminish every time they are shot by both the invaders and the defender/player.

## Development Process

I refer to the barrier as a 'Shield' throughout the project, as this is what they are named in the original Space Invaders game.

To approach my requirement, I split the requirement into the following individual components:

* Creating a green shield
  - alter the shield size depending on how easy the game mode is
* Initialise 4 instances of the shields
* Diminish the shield when the laser collides

### Relevant Classes
[Shield](https://github.com/Addy010/Pygame-Space-Invaders/wiki/Shield)  
[GameScreen](https://github.com/Addy010/Pygame-Space-Invaders/wiki/GameScreen)  
[DamageableEntity](https://github.com/Addy010/Pygame-Space-Invaders/wiki/DamageableEntity)  
[Alien subclasses](https://github.com/Addy010/Pygame-Space-Invaders/wiki/Alien)


### Relevant Commits
[c21f2c7](https://github.com/Addy010/Pygame-Space-Invaders/commit/c21f2c771ccd0e9bf8a28009bbd9d6ca14f0f430) Add three shields  
[abaad6f](https://github.com/Addy010/Pygame-Space-Invaders/commit/abaad6f5ab8470439ba9095dae3736fbee6eea2e) Merge pull request [#21](https://github.com/Addy010/Pygame-Space-Invaders/pull/21)  
[d091c3a](https://github.com/Addy010/Pygame-Space-Invaders/commit/d091c3a5641f3aa4400b5dfae461921741882b6e) add ability for shield to take damage  
[86dcd48](https://github.com/Addy010/Pygame-Space-Invaders/commit/86dcd48218148d072496f8ad5cf26201c96df828) remove unused imports  
[6e061c6](https://github.com/Addy010/Pygame-Space-Invaders/commit/6e061c67c46e2d45b96fa36fef5ea53768ee1bb9#diff-debd792dcfdce8cf2901bcb7891471f3805ea160b744780b00672b8b46499e2e) Merge branch 'main' into add-barrier-take-damage  
[1c690ce](https://github.com/Addy010/Pygame-Space-Invaders/commit/1c690ceceba5f63d3d83d740cfa0aa25cb4848bc) Merge branch 'main' into add-barrier-take-damage  
[52ac4a8](https://github.com/Addy010/Pygame-Space-Invaders/commit/52ac4a81550c8aa3958ae7bb2675ef44fa05e974) Update shield to use masking  
[2669ec4](https://github.com/Addy010/Pygame-Space-Invaders/commit/2669ec407a7ccc58dbe0105bdf30ed9406629655) Change shield damage radius  
[08eca0a](https://github.com/Addy010/Pygame-Space-Invaders/commit/08eca0a9a480be69725b5f2d75cca9d9d5926daf) Merge pull request [#52](https://github.com/Addy010/Pygame-Space-Invaders/pull/52)  
[7078f62](https://github.com/Addy010/Pygame-Space-Invaders/commit/7078f625fbc9b615709a4e5ec82a3159672982df) Clean up comments and alter damage circle to enable tunnelling  
[8363422](https://github.com/Addy010/Pygame-Space-Invaders/commit/836342231531883b9cf29086beae5319e88fdfe9) Add variation to shield size depending on game mode  
[0725b29](https://github.com/Addy010/Pygame-Space-Invaders/commit/0725b291815a873dc7a37a3a49b9c2290c16158e) Cleanup shield  
[15e16e6](https://github.com/Addy010/Pygame-Space-Invaders/commit/15e16e6fef397196dd7f625b18df98aad182496d) Meet requirement of 4 shields




