Every game needs a implementation of IGameInstance and it's used to persist your game.
It handles the lifecycle of your game aswell as persisting the state of your game, one common implementation of this is to persist progression like character level and key items across game sessions.

You are able to save and load pretty much any kind of game related data that can be serialized to a string.

## Persisting game state
The BaseGameInstance abstract class has a dependency to a instance of IGameInstanceStore, This is because the BaseGameInstance does not have responsibility for handling different file and storage systems. Different games have different needs. So, if you are developing a game to run on both android, desktop and iOS you have to use implementations of IGameInstanceStore for these systems, or maybe you want to use a remote store and save and read from a webservice.

You are able to make these implementations straight into IGameInstance, but this not recommended, it is better to separate these concerns and responsibilities.

***

Loading and saving is done asynchronously so the main thread is not halted while calling these functions.

You can get all the available and used slots by calling
``` Java
myGameInstance.getSaveSlots();
```
### Save
``` Java
myGameInstance.save(slot, callback);
```
When calling the save method the onSave() method is called on your GameInstance implementation. This method returns a string which is your serialized instance object. This gives you the responsibility of serializing the data that needs to be stored.

### Load
And after picking one, load it into memory.
``` Java
myGameInstance.load(slot, callback);
```
When calling the load method the onLoad(String data) method is called on your GameInstance implementation.
This gives you the responsibility to deserialize the data and 
## Life cycle management
It is important to have a strategy for handling the life cycle of the game. From start to end through pause resume and stop.
Your game instance is able to react to these events by overriding any of the following methods
<ul>
<li>onStart</li>
<li>onPause</li>
<li>onStop</li>
<li>onResume</li>
<li>onEnd</li>
</ul>