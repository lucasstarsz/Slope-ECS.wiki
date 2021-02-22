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

## Entities
Entities in Slope are just integer IDs -- nothing more, nothing less. Rather than create a proprietary class and
forcing it upon you to use, Slope sticks to just integers to represent entities.

As for creating an entity...
```java
int entity = world.createEntity();
```
...as you can see, it's not a very tough task. Destroying an entity isn't too tough either:
```java
world.destroyEntity(entity);
```

That's all there is to the basics of entities, but what can we do with this knowledge? Well...

## Components
Components are another integral part of Slope -- they allow you to give entities data that define
what the entity is, and what that entity has.

However, working with components is slightly more difficult. In order to add a component to an entity, 
you need to first add the component's class to the `World` object we created earlier.

Why? In short, this is to notify the `World` to allocate a component array for the component class. This is what
enables components of that class to be added to the `World` -- and as a result, to entities.

Now that we've gone through the theory, let's get to code implementation. A component in Slope must implement the
`IComponent` interface:
```java
public class Position implements IComponent {
    public int x;
    public int y;
}
```
This component can then be registered in the `World`:
```java
world.registerComponent(Position.class);
```
And with that, we can add, get, or remove the component from our entity freely!
```java
Position positionComponent = new Position();
// add component to entity
world.addComponent(entity, positionComponent);
// get component from entity
Position posComponent = world.getComponent(entity, Position.class);
// remove component
world.removeComponent(entity, Position.class);
// destroying the entity removes the component auto-magically
```
You might be wondering about that `IComponent` interface, and why I'm not following normal rules for Java classes for our Position class. Well...

The `IComponent` interface, as is specified in its [documentation][IComponent-Docs], groups all components under one branch, allowing for generics to work as intended. It does not contain any code -- it is purely to unite all components under one roof. Secondly, components need to follow the rules of Plain Old Data structures, or [PODs][POD-Link]. While it is not completely possible to achieve PODs in Java 15, it is possible to mimic them.

In short, components in Slope must follow these rules:
    - All members must be `public`, and not `static`.
    - No user-defined constructors
    - No user-defined methods

Beyond that, you're free to do as you wish with components.

## Systems
You've also probably noticed that while we have entities, and they have data through components, but we haven't really _done_ anything with that yet. That's where systems come in. Systems in Slope-ECS are where and how you control the component data -- they are where you get to modify the components as you please.

Working with systems isn't too difficult. As for creating a system, there is a bit of work you need to go through. All Systems in Slope must extend the `ECSSystem` class, and... that's it for its rules.
```java
public class PositionSystem extends ECSSystem {
}
```
In order to use the system, it must first be registered in our `world`:
```java
PositionSystem positionSystem = new ECSSystemBuilder(world, PositionSystem.class)
            .withComponent(Position.class)
            .build();
```
This seems a bit complicated, but it's not too bad. The `ECSSystemBuilder` class is a helper class that simplifies the creation of systems in Slope. It hides all the extra bits of making a system behind the scenes, leaving you with a simple way of creating systems.

Without it, we'd be creating systems like this:
```java
PositionSystem positionSystem = world.registerSystem(PositionSystem.class);

BitSet positionSystemSignature = new Bitset();
positionSystemSignature.set(world.getComponentType(Position.class));
world.setSystemSignature(PositionSystem.class, positionSystemSignature);
```
If you ask me, manually setting the bit signature is a lot more error-prone than using the more intuitive system builder. Do note, however, that either way works fine -- if you want to avoid the builder, then power to you! ~~Just stay away from me and my code, thank you very much.~~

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
Just a bit more to explain! All classes that extend `ECSSystem` inherit (_eww_, not DOD) a few things:
    - `entities` - a `Set` of entities to be iterated over.
    - `world` - the entities specific to the `ECSSystem`.
    - `getEntityCount()` - a method that gets the amount of entities in the system.
    - A few things are omitted from this list, but they can be found in the [documentation][ECSSystem-Docs].

And that's it! That's (nearly) all there is to using Slope-ECS.

## Complete Example Code
`Main.java`
```java
import io.github.lucasstarsz.slopeecs.World;
import io.github.lucasstarsz.slopeecs.system.ECSSystemBuilder;

public class Main {
    public static void main(String[] args) {
        // initialize the world
        World world = new World();
        world.init(10); // leaving that parameter blank would set a default maximum of 1000 entities.

        // register components
        world.registerComponent(Position.class);

        // add entity
        int entity = world.createEntity();

        // add component
        Position positionComponent = new Position();
        world.addComponent(entity, positionComponent);

        // add system
        PositionSystem positionSystem = new ECSSystemBuilder(world, PositionSystem.class)
                    .withComponent(Position.class)
                    .build();

        // call our system's update method, and watch the magic:
        positionSystem.update();
    }
}
```
`Position.java`
```java
import io.github.lucasstarsz.slopeecs.component.IComponent;

public class Position implements IComponent {
    public int x;
    public int y;
}
```
`PositionSystem.java`
```java
import io.github.lucasstarsz.slopeecs.system.ECSSystem;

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

## What's Next
Now that you have a solid understanding of Slope, check out [the examples][Examples-Link].


[Requirements]: https://github.com/lucasstarsz/Slope-ECS/blob/main/README.md#Requirements "Requirements for Slope-ECS"
[IComponent-Docs]: https://javadoc.io/doc/io.github.lucasstarsz.slopeecs/slope-ecs/latest/slope.ecs/io/github/lucasstarsz/slopeecs/component/IComponent.html "IComponent documentation in Slope-ECS"
[ECSSystem-Docs]: https://javadoc.io/doc/io.github.lucasstarsz.slopeecs/slope-ecs/latest/slope.ecs/io/github/lucasstarsz/slopeecs/system/ECSSystem.html "ECSSystem documentation in Slope-ECS"
[POD-Link]: https://en.wikipedia.org/wiki/Passive_data_structure "Plain Old Data structures on Wikipedia"
[Examples-Link]: https://github.com/lucasstarsz/Slope-ECS/blob/main/src/examples
