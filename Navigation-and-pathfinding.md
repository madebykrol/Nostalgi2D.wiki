Nostalgi has a built in A* navigation system which can be located from the implementation of IWorld.
The navigation system will find the fastest path between two points, on the currently active navigation mesh.
It can be called both in regular and async mode. It is recommended to use the async variant as the regular one will halt the main thread and your player will experiance potential frameloss depending on how complex the navigation mesh and path is.

Async
```java
world.getNavigationSystem().findPathAsync(getCurrentPossessedCharacter().getPhysicsBody().getWorldCenter(), worldPos2D, new IPathFoundCallback {
 void onPathFound(ArrayList<IPathNode> path) {}
});
```
Regular.
```java
ArrayList<IPathNode> path = world.getNavigationSystem().findPathAsync(getCurrentPossessedCharacter().getPhysicsBody().getWorldCenter(), worldPos2D);
```

## Walking along the path.
There are multiple ways for actors to follow a given path.
One example can be found in "[ExampleTopDownRPGController](https://github.com/madebykrol/Nostalgi2D/blob/master/core/src/com/nostalgi/game/Controllers/ExampleTopDownRPGController.java)"

``` java
@Override
public void tick(float dTime) {
```
...
``` java
IPathNode nextNode = this.getWorld().getNavigationSystem().getNextWayPoint(path, this.currentPossessedCharacter.getPhysicsBody().getWorldCenter());
if(nextNode != null) {
    this.getCurrentPossessedCharacter().lookAt(nextNode.getPosition());
    this.getCurrentPossessedCharacter().moveForward(5);
} else {
    this.getCurrentPossessedCharacter().stop();
}
```
...
``` java
}
```