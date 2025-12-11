> Author: [@Addy010](https://github.com/Addy010)

## Requirement
_"The full invaders array should include the three types of aliens. These should move from side to side, and fire at the player at random. Their speed of movement should increase as the invaders are reduced in number (from being shot)."_

## Implementation Process
To track the progress of my requirement I created one base issue ([#9](https://github.com/Addy010/Pygame-Space-Invaders/issues/9)) for the whole requirement, and then created sub-issues stemming from that. These sub-issues were separated in such a way that each issue was an individual task and so it helped me to ensure that PRs for these issues didn't include too many separate changes.

#### Sub issues
I created these sub issues to be followed in chronological order, building on the existing code to get closer to meeting, and exceeding the requirement. The sub issues are as follows:
* Create alien base class
* Create alien sub classes
* Create bullet/laser class
* Add sound effects to alien classes (Closed as not planned, see below)
* Add alien health bars
* Add alien shooting logic

Each issue constituted a separate pull request to help separate the code changes into self contained chunks that had a specific purpose. This also allowed me to follow an agile-esque methodology, as each pull request iterated on the last and they all contained fully working code.

#### Failures
Unfortunately, due to time constraints I did have to cancel plans to add sound effects to the aliens. My plan was to have sounds registered for certain events such as taking damage, dying, and shooting a laser. However, I had to prioritise more important parts of the implementation and to ensure they were built to a high enough quality, I decided to close this issue as not planned. 

## Helper Classes
As part of my requirement I created the following entities, helper classes and protocols. These had a variety of uses, many were useful throughout the project while some were specifically for my requirement. The details on each of these and their implementation is below.
#### Entities
- [[Alien]]
- [[HealthBar]]
- [[Laser]]

#### Classes
- [[AppContext]]
- [[AlienDistributor]]
- [[AnimatedEntity]]
- [[Position]]

#### Protocols
> Note: although python does not have defined protocols like in other languages, versions from [Python 3.8](https://docs.python.org/3/whatsnew/3.8.html#typing) onwards can make classes that mimic protocols using new typing implementations
- [[DamageableEntity]]
- [[LaserFiringEntity]]

#### Enums
> Note: although python does not have defined enumerations like in other languages, versions from [Python 3.4](https://docs.python.org/3/library/enum.html) onwards can make classes that mimic enums using new typing implementations
- [[GameMode]]
- [[ScreenOption]]