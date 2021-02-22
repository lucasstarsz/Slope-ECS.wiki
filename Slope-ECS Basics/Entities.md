# Entities

Entities in Slope are just integer IDs -- nothing more, nothing less. Rather than create a proprietary class and forcing it upon you to use, Slope sticks to just integers to represent entities.

As for creating an entity...

```java
int entity = world.createEntity();
```

...as you can see, it's not a very tough task. Destroying an entity isn't too tough either:

```java
world.destroyEntity(entity);
```

That's all there is to the basics of entities, but what can we do with this knowledge? [Well...][Components-Link]


[Components-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Components "Components in Slope-ECS"
