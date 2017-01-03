There are a couple of ways to handle timing inside of a game.
One way is to use the frame delta also refered to as dTime throughout the engine. This value is especially usefull if you wish to keep track of how much time was spent rendering the last frame and by that value get how much "actual" time has passed inside your games world.

An other way is to set a starttime inside 