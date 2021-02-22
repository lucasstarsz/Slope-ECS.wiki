# Welcome to the Slope-ECS wiki!

This wiki is still under heavy development -- things are likely to break and change!

---

## Getting Started with Slope
Before continuing on, make sure you've read and satisfied Slope's [requirements list][Requirements].

## Setup & Initialization
All parts of Slope's library revolve around a single `World` class -- the world in which all the
entities, components, and systems live in. Upon creating that world, we can then initialize it with
the maximum amount of entities that will be in the world at a given time.
```java
World world = new World();
world.init(10); // leaving that parameter blank would set a default maximum of 1000 entities.
```
We can then get into what you're really here for -- entities, components, and systems.

[Next][Entities-Link]


[Requirements]: https://github.com/lucasstarsz/Slope-ECS/blob/main/README.md#Requirements "Requirements for Slope-ECS"
[Entities-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Entities "Entities in Slope-ECS"
