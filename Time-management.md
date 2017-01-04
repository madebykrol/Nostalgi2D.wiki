There are a couple of ways to handle timing inside of a game.

## Tracking time
One way is to use the frame delta also refered to as dTime throughout the engine. This value is especially usefull if you wish to keep track of how much time was spent rendering the last frame and by that value get how much "actual" time has passed inside your games world.

An other way is to set a start time inside onStart() in your implementation of IGameInstance and track ellapsed gametime.

## Timers
You can set a timer to call a callback after a given time.

## Timelines
Timelines are used to make something happend on a regular interval for a certain period of time.
The default interval is to progress the timeline one keyframe each second.

Each frame is called with a curved value for x, where x is time passed in the timeline.
the curved value can be used to ease in and out a flickering light, or slide a door back and forth with a curved dampening.