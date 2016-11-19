Nostalgi2D is designed with IOC (Inversion of control) as its core fundamental pattern.
This allow for the engine to be easily extended and make it easier to write unit tests.

In short IOC is a pattern where all dependencies are tied to interfaces instead of concrete classes and implementations.
A class is not responsible for creating an instance of a dependency on it's own. Instead it relies on the client code to provide the class with a implementation of the interface that that it requires. either through setter or contructor injection.

When writing games using Nostalgi2D it is highly recomended that you do not break this pattern. Go the extra mile to think about your game code and design it in a way where you never have any tight coupled dependencies and no push all "new" keywords as high up the call chain as possible.

If you are not familiar with the pattern and the concept at first this will be quite an obsticle cause you have think about how you are designing your code. 


