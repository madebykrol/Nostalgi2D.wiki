Characters are actors within your game that is controlled by a controller, either a player controller or a AI controller.
## Movement
Characters in contrast to basic actors has methods to handle movement, such as jumping, running or walking.

**Example of path finding, and movement along path (excerpt from ExampleRPGControllers tick method)**
``` Java
ICharacter currentPossessedCharacter = this.getCurrentPossessedCharacter();

if (currentPossessedCharacter != null) {
    // If we still have nodes in our path
    if(path != null && !path.isEmpty()) {
        // Get next node.
        IPathNode nextNode = this.getWorld().getNavigationSystem().getNextWayPoint(path,
                currentPossessedCharacter.getPhysicsBody().getWorldCenter());
        // If we have a new node.
        if(nextNode != null) {
            // Look at (rotate character towards vector)
            currentPossessedCharacter.lookAt(nextNode.getPosition());
            // Manage speed relative to stamina.
            float speed = 5;
            if(ps.getStamina() < 30) {
                speed  = 1;
            }
            // Move forward, which is in the direction of which we are facing.
            currentPossessedCharacter.moveForward(speed);
        } else {
            // We have finished our path. Stop movement.
            currentPossessedCharacter.stop();
        }
    }
}
```

## Possession
Another key part that differs characters and actors is that characters can be possessed by a controller.
This enables the player or an AI to take controll over a characters movement in the world. Normally this translates to input from the player either by touching the display or using a mouse or keyboard.
Or in other cases it's a behavior tree from a AIController that sends input to the character moving it around and acting in the world.

** Example of character possession. **
``` Java
    @Override
    public boolean touchDown(int screenX, int screenY, int pointer, int button) {
        IWorld world = getWorld();
        Vector2 worldPos2D = world.unproject(new Vector2(screenX, screenY));

        ArrayList<IActor> actors = world.actorsCloseToLocation(worldPos2D, 0f);
        if(!actors.isEmpty()) {
            IActor topActor = actors.get(0);
            if(topActor == this.getCurrentPossessedCharacter()) {
               // ... Do somthing if we touched our current possessed character.
            } else {
                // If we touched another character.
                if(topActor instanceof ICharacter) {
                    // Possess the other character to gain controll.
                    this.possessCharacter((ICharacter) topActor);
                } else {
                    // Focus on the character.
                    focus = topActor;
                    // Look at it.
                    this.getCurrentPossessedCharacter().lookAt(topActor.getPhysicsBody().getWorldCenter());
                }
            }
        }

        return false;
    }
```