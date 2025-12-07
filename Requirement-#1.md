> Author: [@Addy010](https://github.com/Addy010)

## Implementation Process
To track the progress of my requirement I created one base issue ([#9](https://github.com/Addy010/Pygame-Space-Invaders/issues/9)) for the whole requirement, and then created sub-issues stemming from that. These sub-issues were separated in such a way that each issue was an individual task and so it helped me to ensure that PRs for these issues didn't include too many separate changes.

## Helper Classes
As part of my requirement I created the following entities, helper classes and protocols. These had a variety of uses, many were useful throughout the project while some were specifically for my requirement. The details on each of these and their implementation is below.
#### Entities
- [[Alien]]
- [[AlienHealthBar]]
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