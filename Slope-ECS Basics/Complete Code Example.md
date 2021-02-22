# Complete Example Code

Now that you have a handle on how Slope-ECS works, here's a complete example based on what we went over. Make sure to check back with the rest of the wiki for anything you don't understand.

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

        // call our system's update method, and watch the magic of the entity:
        positionSystem.update();
    }
}
```
---

`Position.java`

```java
import io.github.lucasstarsz.slopeecs.component.IComponent;

public class Position implements IComponent {
    public int x;
    public int y;
}
```
---

`PositionSystem.java`

```java
import io.github.lucasstarsz.slopeecs.system.ECSSystem;

public class PositionSystem extends ECSSystem {
    public void update() {
        System.out.println("Entity count: " + getEntityCount());

        for (int entity : entities) {
            Position entityPosition = world.getComponent(entity, Position.class);

            System.out.println(
                "Entity with id: " + entity + System.lineSeparator() +
                "Position: (" + entityPosition.x + "," + entityPosition.y + ")"
            );

            entityPosition.x += 3;
            entityPosition.y -= 2;
        }
    }
}
```

## What's Next

Now that you have a solid understanding of Slope, there's a few things you could do:
- Continue reading, and learn of the extra topics in Slope (most of which you'll probably need to know in order to utilise Slope properly).
- check out [Slope's example programs][Examples-Link].

<div align="center">

#### [« Systems][Systems-Link][&ensp;|&ensp;][Home-Link][Extra Concepts: Multiple Components »][Extra-Concepts-Link]
</div>


[Home-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Home "Slope Wiki Homepage"
[Systems-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Systems "Systems in Slope-ECS"
[Extra-Concepts-Link]: https://github.com/lucasstarsz/Slope-ECS/wiki/Multiple-Components "Extra Concepts: Multiple Components in Slope-ECS"

[Examples-Link]: https://github.com/lucasstarsz/Slope-ECS/blob/main/src/examples "Slope-ECS Example Programs"
