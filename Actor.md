An actor is an object that is placed in with a location and rotation.
Actors can be spawned (created) and despawned in your level and they are what brings your game to life.

Nostalgi2Ds rendering system is design around a concept of floors on each level.
so each actor can be rendered on a different layer. Nostalgi2D supports 4 different layers of rendering (floors)

## Examples of types of actors
<ul>
<li>
<strong>Trigger Actor</strong>
<p>Used to trigger events in the world</p>
</li>
<li>
<strong>Character</strong>
<p>Characters are Actors that can be possessed by a controller</p>
</li>
<li>
<strong>PlayerStartActor</strong>
<p>Used by the engine to figure out where a player would spawn when the level has started</p></li>
<li>
<strong>SoundActor</strong>
<p>A spatial sound source</p>
</li>
<li><strong>Light actors</strong></li>
<ul>
  <li>Point light</li>
  <li>Directional light</li>
  <li>Cone light</li>
  <li>Chain</li>
</ul>
</ul>

## Create an actor
Actors are created by spawning them into the world.
This is used by calling one of the spawnActor() methods on the IWorld implementation.
e.g.

```java
ICharacter playerCharacter = (ICharacter)world.spawnActor(this.world.getGameMode().getDefaultCharacterClass(), state.getPlayerName(), true, new Vector2(8, 53));
```
## Ticking
On each frame every actor in has a chance to update its state. This is done by letting the actor tick.
An actor must explicitly tell the engine that it is allowed to tick. This is so that the engine will not do unnecessary calls each frame.
Pay attention. Child actors are only allowed to tick if the its ancestors have ticked. This means that in the scene graph, child nodes can only tick if it's direct parent has ticked before it all the way up to the root node.

## Replication
