# Complete Example Code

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



[Examples-Link]: https://github.com/lucasstarsz/Slope-ECS/blob/main/src/examples

