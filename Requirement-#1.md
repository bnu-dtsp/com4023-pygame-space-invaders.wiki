> Author: [@Addy010](https://github.com/Addy010)

## Requirement
_"The full invaders array should include the three types of aliens. These should move from side to side, and fire at the player at random. Their speed of movement should increase as the invaders are reduced in number (from being shot)."_

## Implementation Process
To track the progress of my requirement I created one base issue ([#9](https://github.com/Addy010/Pygame-Space-Invaders/issues/9)) for the whole requirement, and then created sub-issues stemming from that. These sub-issues were separated so that each issue was an individual task, which helped me to ensure that PRs for these issues didn't include too many different changes.

#### Sub issues
I created these sub issues to be followed in chronological order, building on the existing code to get closer to meeting and exceeding the requirement. The sub issues are as follows:
* Create alien base class
* Create alien sub classes
* Create bullet/laser class
* Add sound effects to alien classes (Closed as not planned, see below)
* Add alien health bars
* Add alien shooting logic

Each issue constituted a separate pull request to help differentiate the code changes into self contained chunks that had a specific purpose. This followed an agile inspired methodology, as each pull request continued on from the last and they all contained functioning code.

#### Alien implementation
For the alien's, I decided to create a single base class which was the parent to three sub-classes for each alien type. This structure ensured very little code was repeated, while still providing customisability to each child class. For further details on the alien implementation, see [[here|Alien]].

#### Failures
Unfortunately, due to time constraints, I did have to cancel plans to add sound effects to the aliens. My plan was to have sounds registered for certain events such as taking damage, dying, and shooting a laser. However, I had to prioritise more important parts of the implementation, and to ensure they were built to a sufficient quality, I decided to close this issue as not planned.  

## Overcome Challenges
One of the major challenges we faced was that we decided to develop the application from scratch rather than starting from the existing code base. There were two central reasons driving this decision. The first being that we all had had some kind of prior experience in programming with Python, and so were happier to start without an initial project structure to support us. But as well as this, starting from scratch allowed us to design the game in a way that fit with the requirements we wanted to implement; it meant we could create everything with a strict object-oriented approach instead of having to design things to fit around the existing code base. This decision did present us with a higher workload, but we decided that the customisability benefits outweighed the drawbacks of using the pre-made codebase.

Working based on object-oriented principles, I was in charge of a lot of the classes that were used by the whole group. This meant I had quite a few issues with keeping within the object-oriented design language and best practices. Python is not the best language for creating apps in a completely object-oriented approach like this, and so these issues were not uncommon. One of the main ones was due to a circular import issue. This kept occurring as I was trying to import classes to add them as typing annotations. However, due to the way Python handles imports (it runs the script you import when it is imported), I often found that I had two classes importing each other, causing an exception to be raised. To rectify this I had to reconfigure the app, changing the import graph to be in a more tree-like structure - this resolved the majority of these issues.

## Helper Classes
As part of my requirement I created the following entities, helper classes and protocols. These had a variety of uses, many were beneficial throughout the project while some were specifically for my requirement. The details on each of these and their implementation is below.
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

## Attributions
As part of my requirement I used the following online resources:
* [Flat Icon](https://www.flaticon.com/icon-fonts-most-downloaded) - I got the pause icon from here
* [Sketchfab](https://www.google.com/url?sa=t&source=web&rct=j&url=https%3A%2F%2Fsketchfab.com%2F3d-models%2Fspace-invaders-extra-aliens-pixel-voxel-50da80cee498439eb9484fcf97227359&ved=0CBoQjhxqFwoTCNiO4oOBtpEDFQAAAAAdAAAAABAI&opi=89978449) - Although I made all of the alien animations myself by creating multiple frames in Adobe Illustrator, I got inspiration for the base designs from this model