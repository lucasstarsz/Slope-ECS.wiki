# Systems

You've also probably noticed that while we have entities, and they have data through components, but we haven't really _done_ anything with that yet. That's where systems come in. Systems in Slope-ECS are where and how you control the component data -- they are where you get to modify the components as you please.

Working with systems isn't too difficult. As for creating a system, there is a bit of work you need to go through. All Systems in Slope must extend the `ECSSystem` class, and... that's it for its rules. As a result, we can make this class:

```java
public class PositionSystem extends ECSSystem {
}
```

In order to use the system, it must first be registered in our `world`:
<a name="ECSSystemBuilder">

```java
PositionSystem positionSystem = new ECSSystemBuilder<>(world, PositionSystem.class)
        .withComponent(Position.class)
        .build();
```
</a>

This seems a bit complicated, but it's not too bad. The `ECSSystemBuilder` class is a helper class that simplifies the creation of systems in Slope. It hides all the extra bits of making a system behind the scenes, leaving you with a simple way of creating systems.

Without it, we'd be creating systems like this:
<a name="Manual System Creation">

```java
PositionSystem positionSystem = world.registerSystem(PositionSystem.class);

BitSet positionSystemSignature = new Bitset();
positionSystemSignature.set(world.getComponentType(Position.class));
world.setSystemSignature(PositionSystem.class, positionSystemSignature);
```
</a>

If you ask me, manually setting the bit signature is a lot more error-prone than using the more intuitive system builder. Do note, however, that either way works fine -- if you want to avoid the builder, then power to you!

~~Just, stay away from me and my Java code base, thank you very much.~~

Now that we have our system set up in the `World`, we can use it to iterate over all our entities. Let's add a bit of code to our `PositionSystem`:

```java
public class PositionSystem extends ECSSystem {
    public void update() {
        System.out.println("Entity count: " + getEntityCount());
        for (int entity : entities) {
            Position entityPosition = world.getComponent(entity, Position.class);
            entityPosition.x += 3;
            entityPosition.y -= 2;
        }
    }
}
```
Note that we're able to call `getComponent` on all the `entities` (this is a part of `ECSSystem`, which we'll get to later) without causing an exception. This is because of the way Systems work: they will _only_ contain entities that have at least the components it has registered.

If we didn't register the `Position` component for the `PositionSystem` class in our code implementation, it would receive entities that don't have that component, and the code would throw an `IllegalStateException`, stating that the problematic entity does not have the component requested.

## The ECSSystem class
Just a bit more to explain! All classes that extend `ECSSystem` get to inherit (_eww_, not DOD) a few things:
- `entities` - a `Set` of entities to be iterated over.
    - <a name="Allusion-To-Multiple-Components">**IMPORTANT**:</a> Systems only contain the entities that have all the components the system has.
- `world` - the entities specific to the `ECSSystem`.
- `getEntityCount()` - a method that gets the amount of entities in the system.
- A few things are omitted from this list, but they can be found in the [documentation][ECSSystem-Docs].

## For Java Module Users
If your code uses Java 9's [modules][Modules-Link], you may have realized that you get an exception upon trying to add systems. Something along the lines of:
```java
Exception in thread "main" java.lang.IllegalStateException: java.lang.IllegalAccessException: class io.github.lucasstarsz.slopeecs.system.ECSSystemManager (in module slope.ecs) cannot access class packagepathto.yoursystems.YourSystem (in module your.module) because module your.module does not export packagepathto.yoursystems to module slope.ecs
	at slope.ecs/io.github.lucasstarsz.slopeecs.system.ECSSystemManager.registerSystem(ECSSystemManager.java:81)
	at slope.ecs/io.github.lucasstarsz.slopeecs.World.registerSystem(World.java:183)
```
Well, that's because the `ECSSystemManager` instantiates systems using reflection -- there isn't a way to achieve generics in Slope without it (as far as I know, anyways). As a result, any packages that have system classes in them have to be opened to the module:
```java
module your.module {
    opens packagepathto.yoursystems to slope.ecs;
}
```
If you have any other questions related to this, make sure to [open an issue][Issue-Link].

<br/><br/>And that's it! That's (nearly) all there is to using Slope-ECS.


<div align="center">

#### [« Components][Components-Link][&ensp;|&ensp;][Home-Link][Complete Code Example »][Complete-Code-Example-Link]
</div>


[Components-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Components "Components in Slope-ECS"
[Home-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Home "Slope Wiki Homepage"
[Complete-Code-Example-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Complete-Code-Example "Slope-ECS Complete Code Example"

[ECSSystem-Docs]: https://javadoc.io/doc/io.github.lucasstarsz.slopeecs/slope-ecs/latest/slope.ecs/io/github/lucasstarsz/slopeecs/system/ECSSystem.html "ECSSystem documentation in Slope-ECS"
[Modules-Link]: https://www.baeldung.com/java-9-modularity "Java 9+ Modules"
[Issue-Link]: https://github.com/lucasstarsz/Slope-ECS/issues/
