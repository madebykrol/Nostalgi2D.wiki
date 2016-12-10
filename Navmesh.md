
A nav mesh is a set of connected polygons that together outlines the area that a path finder is able to find it's way.
The center point of each triangle in the mesh will be represented by a waypoint, refered to as a node in the navigation system, that the path finder will use to figure out the best possible way from point A -> B.

Each triangle may define which floor it belongs to by adding a Custom property to it in the editor.
Elevators and stairs typically belongs to atleast two floors. By setting such points to both of the floors that it connects the path finder will be able to find it's way across different floors and layers in your level.

## How to design your navmesh.
Path nodes are added to the graph as a neighbor to another for each triangle that shares atleast two vertices with the another.

By this rule you have to design your nav mesh in a way that all polygons are connected by atleast two vertices with one other polygon for it to be a part of any path.

<div style="border-radius: 25px; background: #73AD21;padding: 20px; width: 400px; height: 300px;">
<img src="http://i.imgur.com/0oIWpqU.png" style="float: left; display: block;">
<div style="float: left; display: block; clear:both;"><i>Example of a complexe part of a navmesh</i></div>
</div>
<div style="border-radius: 25px; background: #73AD21;padding: 20px; width: 400px; height: 300px;">
<img src="http://i.imgur.com/6lBxnN7.png" style="float: left; display: block;">
<div style="float: left; display: block; clear:both;"><i>Example where the waypoints will force the path finder to take a hard turn for the stairs instead of barging in to a wall.</i></div>
</div>

## Editor nav mesh layer.
For the Nostalgi Engine to recognize your nav mesh for your level, you must design it in a Object Layer called "NavMesh" in the editor.

## Whats next?
See more about path finding [here](Navigation and pathfinding)