Nostalgi2D comes bundled with Boxlight2D, and there are a couple of different ways to light up your world.
<li>Ambient light</li>
<li>Point light</li>
<li>Cone light</li>
<li>Directional light</li>
<li>Chain light</li>

## Ambient light
The ambient light is natural lighting of your world, as given by an infinite distant sun. 
It can have color and intensity defined by a RGB and Alpha value on a gdx.graphics.Color instance.
**To set the ambient light use this example**
``` Java
// Colorless ambient light, with 100% light strength - World is completely light up.
getWorld().getLightingSystem().updateAmbientLight(new Color(0.00f, 0.00f, 0.00f, 1f));
```

## Light actors
### Point light
### Cone light
### Directional light
### Chain light

**To spawn a light in your world use the following example.**
``` Java
// Spawns a point light into the world.
world.spawnActor<PointLightActor>(...);
```
