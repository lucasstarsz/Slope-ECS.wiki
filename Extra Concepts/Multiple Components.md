# Multiple Components
_Hopefully you've at least got an understanding of Slope-ECS's [components][Components-Link] before reading this._

<sub>I mean, seriously. It'd be kinda hard to run without first learning how to walk, don't you think?</sub>

You may have noticed that I didn't use more than a single component class in the [Components][Components-Link] wiki. This was mostly done to simplify the process of getting into Slope.

...Also because it's important enough to have its own wiki page.

## How Systems sort Entities
Seems a bit of an off-topic title for a wiki meant to be about components, but it's relevant, I promise. Now, as I mentioned in the [systems][Systems-Allusion-Link] wiki page, systems contain only the entities that have all of that system's registered components.

When an entity's signature changes (when a component gets added or removed) the `World` tells the system manager to go through all the systems and check to see whether the entity can be a part of the system. An entity can be a part of a system if the entity contains all of the components the system has. This means that if a system has the components `SomeComponent` and `OtherComponent`:
- Only entities with at least both `SomeComponent` and `OtherComponent` will be added to that system.
- If an entity adds a new component to itself that is not one of the aforementioned components, that does **not** affect its place in the `SomeComponent/OtherComponent` system.
- As soon as an entity adds `SomeComponent` and `OtherComponent` to its components such that it contains both, it will be added to the `SomeComponent/OtherComponent` system.
- If an entity does not contain both `SomeComponent` and `OtherComponent`, then it will not be a part of the system.
- As soon as an entity removes any of the components required to be in the `SomeComponent/OtherComponent` system, it will **immediately** be removed from the system.

That's all there is to it.

## Implementation
Now, on to the fun part. Adding multiple components is relatively simple, so long as you keep these rules in mind:

### Add All Components to the World
No matter how you arrange the components for your systems, you must make sure that those components are known in the `World` in the first place. Remember, in the [components][Components-Link] wiki page, we need to add those components first.

### Register Components to Systems
When you create your systems (either [manually][Systems-Manual-System-Creation-Link], or by using the [`ECSSystemBuilder`][Systems-ECSSystemBuilder-Link]), you need to make sure the correct components are assigned to the systems you need.

If a system uses a lot of components, you might have something like this:
```java
CrazySystem crazySystem = new ECSSystemBuilder(world, CrazySystem.class)
        .withComponent(FooComponent.class)
        .withComponent(BarComponent.class)
        .withComponent(BasComponent.class)
        .withComponent(BazComponent.class)
        .withComponent(BatComponent.class)
        .withComponent(FoobarComponent.class)
        .build();
```

which I _still_ find nicer than doing this:
```java
CrazySystem crazySystem = world.registerSystem(CrazySystem.class);

BitSet crazySystemSignature = new BitSet();
crazySystemSignature.set(FooComponent.class);
crazySystemSignature.set(BarComponent.class);
crazySystemSignature.set(BasComponent.class);
crazySystemSignature.set(BazComponent.class);
crazySystemSignature.set(BatComponent.class);
crazySystemSignature.set(FoobarComponent.class);
world.setSystemSignature(CrazySystem.class, crazySystemSignature);
```

But again, either way works.

<div align="center">

#### [« Slope-ECS Basics: Complete Code Example&ensp;][Previous-Link]
</div>


[Previous-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Complete-Code-Example "Slope-ECS Complete Code Example"

[Components-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Components "Components in Slope-ECS"
[Systems-Allusion-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Systems#Allusion-To-Multiple-Components "Systems in Slope-ECS"
[Systems-Manual-System-Creation-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Systems#Manual-System-Creation
[Systems-ECSSystemBuilder-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Systems#ECSSystemBuilder