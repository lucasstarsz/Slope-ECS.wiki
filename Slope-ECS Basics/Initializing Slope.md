# Setup & Initialization

All parts of Slope's library revolve around a single `World` class -- the world in which all the entities, components, and systems live in. Upon creating that world, we can then initialize it with the maximum amount of entities that will be in the world at a given time.

```java
World world = new World();
world.init(10); // leaving that parameter blank would set a default maximum of 1000 entities.
```

We can then get into what you're really here for -- entities, components, and systems.

<div align="center">

#### [« Homepage][Previous-Link][&ensp;|&ensp;][Home-Link][Entities »][Entities-Link]
</div>


[Previous-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Home "Slope Wiki Homepage"
[Home-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Home "Slope Wiki Homepage"
[Entities-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Entities "Entities in Slope-ECS"