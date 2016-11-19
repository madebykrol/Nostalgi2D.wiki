An actor is an object that is placed in with a location and rotation.
Actors can be spawned (created) and despawned in your level and they are what brings your game to life.

Nostalgi2Ds rendering system is design around a concept of floors on each level.
so each actor can be rendered on a different layer. Nostalgi2D supports 4 different layers of rendering (floors)

## Types of actors
<ul>
<li>
<strong>Trigger Actor</strong>
<p>Derp</p>
</li>
<li>Trigger Actor</li>
</ul>

## Create an actor

## Ticking
On each frame every actor in has a chance to update its state. This is done by letting the actor tick.
An actor must explicit tell the engine that it is allowed to tick. This is so that the engine will not do unnecessary calls each frame.
