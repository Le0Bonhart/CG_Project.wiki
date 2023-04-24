# Overview
Class of dictionary with ids as keys and Entity as values

# Constructors
* `EntityDict()`
> Creates an empty EntityDict

# Properties
## Indexator
You can access entity by it's key, using `dict[]` where dict is an EntityDict object

# Methods
* `void Add(Entity entity)`
> Adds Entity to dictionary

* `void Remove(string key)`
> Removes an entity from dictionary by entity id

* `Entity Get(string key)`
> Gets an entity by it's id

* `void Exec(Action<Entity> executable)`
> Applies `executable` to every entity in the dictionary 