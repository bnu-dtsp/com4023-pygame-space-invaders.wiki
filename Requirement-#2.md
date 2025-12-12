Author: Caitlin

## Requirement
The defender (player) should be able to shoot multiple bullets continuously. Implement collision detection so that invaders are destroyed when successfully shot by the player, and that the player loses a life and respawns (until run out of lives) when shot by an invader.

## Implementation Process
To track the progress of my requirement and collaborate with others, I created issues on the GitHub then worked on separate branches before merging into main. I also have created wiki pages to document and explain all of my code. In short, this includes: 
- [background file](https://github.com/Addy010/Pygame-Space-Invaders/wiki/Background)
- [star sprite file](https://github.com/Addy010/Pygame-Space-Invaders/wiki/Star)
- [player file](https://github.com/Addy010/Pygame-Space-Invaders/wiki/Player)
- edited general [test file](https://github.com/Addy010/Pygame-Space-Invaders/wiki/Testing) created by @Addy010 to include my player tests. 

## Issues:
**Completed issues**
- [Game Initialisation and Background](https://github.com/Addy010/Pygame-Space-Invaders/issues/6)
- [Create player class](https://github.com/Addy010/Pygame-Space-Invaders/issues/15)
- [Restricting Player Movement](https://github.com/Addy010/Pygame-Space-Invaders/issues/29)
- [Player take damage](https://github.com/Addy010/Pygame-Space-Invaders/issues/41)
- [Alter player movement - fix](https://github.com/Addy010/Pygame-Space-Invaders/issues/42)
- [Player shooting sound affects](https://github.com/Addy010/Pygame-Space-Invaders/issues/45)
- [Add tests for player class](https://github.com/Addy010/Pygame-Space-Invaders/issues/56)

**Closed**

I closed creation of player laser, due to it being a duplicate issue. Due to time constraints, after working on the issue for some time, I decided to remove the feature which necessitated the player collision detection, so I closed the issue. I created the feature removal under 'alter player movement'. I planned to add heart graphics for tracking player lives, instead of a simple text option. However due to time constrains, I decided to remove this feature. Additionally, death graphics was a duplicate issue, as it was covered by the game menu issues.
- [Create player laser - duplicate issue](https://github.com/Addy010/Pygame-Space-Invaders/issues/19)
- [Player collision detection - removed feature](https://github.com/Addy010/Pygame-Space-Invaders/issues/40)
- [Player lives and death graphics - duplicate and removed feature](https://github.com/Addy010/Pygame-Space-Invaders/issues/51)


## Testing
**Unit Testing: Player Class**

This section documents the automated unit tests written for the Player class. All tests use Python’s built-in unittest framework..

Test File: test_player_objects.py

The test suite ensures that the Player class behaves correctly in terms of:
- data validation when creating a new instance / object construction integrity
- movement and firing behaviour
- health/lives management


**Test Setup**

Before each test, a clean application context is created:

> self.app = AppContext("Test Environment", 500, 200)
Default (“expected normal”) arguments for speed, health, lives, damage, and sprite image are also defined in setUp() for reuse across tests, which helps standardise results.


**Testing Constructor Validation**

> def test_invalid_constructor_args(self):
The Player class contains validation logic in its property setters to ensure that invalid values (negative numbers, overly high numbers) do not cause unstable behaviour. Invalid speed, health, lives, and damage values are tested.

Expected Behaviour: If a constructor receives invalid arguments, the Player object should automatically set the values to 0, as defined by the property setters.

_Example Test_

> speed1 = Player(self.app, -25, ...)
> self.assertEqual(speed1.speed, 0)
If speed is set to 0, test passes. Otherwise, test fails. This shows the setter is correctly validating data entry of negative numbers.


**Testing Player Initialization and Death Structure**

> def test_player_death(self):
This test currently verifies initial health assignment and lays groundwork for future tests involving loosing lives, resetting health, and switching to fail screen. Due to location reasons, full player death tests (ie, switching to death screen) is housed within the test_fail_screen.py file.

_Example Test_

> player = Player(self.app, self.dSpeed, self.dHealth, ...)
> self.assertEqual(player.health, self.dHealth)

**Testing Laser Firing and Cooldown**

> def test_player_fire_laser(self):
Ensures that the Player’s fire_laser() method successfully creates a laser, and also initiates the firing cooldown system. This prevents player from firing at every frame.

_Example Test (after instance creation)_

> player.fire_laser(1.5)
> self.assertGreater(player.laser_cooldown, 0)

**Testing Player Success**

> def test_success_case(self):
Tests player having killed all aliens, and success screen displaying.

_Example Test_
> for row in self.app.aliens:
>     for alien in row:
>         alien.kill()
>     self.update_screen()
>     self.assertEqual(ScreenOption.SUCCESS, self.app.current_screen)

**Testing Player Failure**

> def test_fail_case(self):
Tests if player dies when expected, and fail screen displays.

_Example Test_

> self.app.game_screen.player._lives = 0
> self.app.game_screen.player.take_damage(100, None)
> self.update_screen()
> self.assertEqual(ScreenOption.FAIL, self.app.current_screen)


## Player implementation
For the player, I created a player base class. From this I created three sub-classes for different ship types, which would become game modes. This maximised customisability, while reduced code repetition. Additionally, it sorted the code into a more readable format.

Player met requirements as it could move, detect laser collisions with self and aliens, shoot laser, die, and respawn. Additionally, sound affects were added for player shooting laser, player taking hit, and player dying. Additionally, both health degeneration and life degeneration was added, so only at zero health would a life be lost. Finally, three subclasses of player were added, which allows player choice for ship, which contains different attributes relating to game mode difficulty (easy, medium, hard). 

My general implementation plan for player was as follows:
- Create parent class for the player
- Create three subclasses for the player, representing difficulty modes / ship options
- Add player movement
- Restrict player movement to width of alien movement only
- Allow player to take damage and deal damage
- Add health and life degeneration
- Respawn / reset health and lives
- Add sound affects


## Challenges
Initially, I implemented mulit-directional movement for the player, including normalising speed for diagonal movement. This consumed time, especially when trying to factor in player to barrier collision. This was working, however, I faced issues with preventing player movement past the shield in one direction only. I implemented both collision detection with information of which side of shield was hit by making a new Rect of the intersection, and also based on direction of prior player movement. I could stop player moving, however the most successful option required a large rebound effect, which caused too glitchy an appearance. Other methods attempted caused unexpected player movement. I decided to make the player move only along the x axis, as is in the traditional space invaders game, both due to time constrains and to make the game more authentic to the original. Given as we created code from scratch rather than from a codebase, this decision allowed me more time to work on other features, such as adding sound affects to the player.

I personally faced a few challenges, because although I had prior experience with Python and some with pygame, I have no professional or team based experience of best software development practises. As the group members have experience working in a software development team, they were happy to introduce certain features which were new to me. However with their assistance and conducting personal research, I was able to understand more what is included in best practise, and work with some of the features implemented.


## Files I worked on

I created the original initialisation and background page, which included randomised star generation background for the game. This was later was edited by everyone as our programme and programme requirements grew. This is currently split between the [background file](gui/background.py), and the [star sprite file](entities/star.py).

I created the [player file](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/player.py), containing information for player class, and the [ship file](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/ship.py), containing the three subclasses for player. 

For player unit tests, I created the [test_player_objects file](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/tests/test_player_objects.py). Additionally, player failure and player success tests I created within the [test_game_screen file](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/tests/test_game_screen.py), as setting screen is what indicates a player death or success, so was the most relevant and meant the least code repetition to put in this file. 

For laser code related to my requirement, specifically collision detection from player to alien within the [laser file](https://github.com/Addy010/Pygame-Space-Invaders/blob/main/entities/laser.py), I worked in pair programming with Addy. I also created the function which plays sound files, which could be used elsewhere.


## Attributions
I used the following free, publicly available resources:

player1.png created by [smashicons](https://www.flaticon.com/free-icon/space-invaders_706026?term=space+invaders&page=1&position=5&origin=tag&related_id=706026)

Sound Effect for Laser Shooting by [Media_Man_UK](https://pixabay.com/users/media_man_uk-53122485/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=432285) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=432285)

Sound Effect for Player Death by <a href="https://pixabay.com/users/soundreality-31074404/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=343683">Jurij</a> from <a href="https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=343683">Pixabay</a>

Sound Effect by for Player Hit by <a href="https://pixabay.com/users/freesound_community-46691455/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=103779">freesound_community</a> from <a href="https://pixabay.com/sound-effects//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=103779">Pixabay</a>/