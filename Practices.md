## Inversion of control and Dependency Injection
Nostalgi2D is designed with IOC (Inversion of control) as its core fundamental pattern.
This allow for the engine to be easily extended and make it easier to write unit tests.

In short IOC is a pattern where all dependencies are tied to interfaces instead of concrete classes and implementations.
A class is not responsible for creating an instance of a dependency on it's own. Instead it relies on the client code to provide the class with a implementation of the interface that that it requires. either through setter or contructor injection.(1)

When writing games using Nostalgi2D it is highly recomended that you do not break this pattern. Go the extra mile to think about your game code and design it in a way where you never have any tight coupled dependencies and push all "new" keywords as high up the call chain as possible.

If you are not familiar with the pattern and the concept at first this will be quite an obsticle cause you have think about how you are designing your code. 

## Try not to alter Nostalgi2D's core code 
Unless you plan to contribute to the project or create your own flavor of the engine.
If you alter the core code for the engine we cannot offer you support on your issues and it will be a pain in the ass to merge your code with updates to the engine in the future if you wish to use them.

The engine is written in a way that you can substitute pretty much every part of the engine with your own implementations instead. So, create your own implemenation and set the engines dependencies to that instead.

## Avoiding global state.

## Corner cases and exceptions
With strict design comes uggly stupid exceptions. One of the biggest problems with exceptions to a strictly designed framework is that they tend to enable what is called "The broken windows theory". Defined in a programming context as - Where one developer sees one of these bad design choices then drops the ball and totally neglects the other 99.9% of the practices used. THe new developer starts to following this bad example because it's convenient and two or three feature edits and version merges down the line the whole code base is messy and ridden with the plague of bad design... This is the dredded _**BROKEN WINDOWS THEORY**_. (2)(3)

That said. Nostalgi2D is in no way a go to example of how you should design your code. But every part of the engine is developed with these things in mind and effort is always put into refactoring and redesigning parts that do not meet up our own standards.

Following are a list of parts where the engine falls flat on it's own principles and guide lines. And where development and refactoring will eventually introduce breaking changes. So use these features with care.

### IGameEngine.loadLevel()
One major designflaw in the current version of Nostalgi2D is the engines "loadLevel" function.
This function is essential for level travelling and basically your whole game. The problem with this function is that it is part of the IGameEngine interface, and there is currently no where to inject a dependency to this interface without creating a circular reference dependency chain which in itself is a bad design.
This is why NostalgiBaseEngine has a static reference of it's own, last instanciated, instance. 
_(Pay attention, this is not a singleton, as NostalgiBaseEngine has a public constructor)_


***
## References
(1) The clean coder ISBN-13: 978-0137081073, ISBN-10: 0137081073 <br/>
(2) the Pragmatic Programmer ISBN-13: 978-0201616224, ISBN-10: 020161622X <br />
(3) [CodingHorror](https://blog.codinghorror.com/the-broken-window-theory/)