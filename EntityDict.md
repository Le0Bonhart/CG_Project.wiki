# Overview
Class of dictionary with ids as keys and Entity as values

# Constructors
* `EntityList()`
> Creates an empty EntityList

# Properties
## Indexator
You can access Entity by it's Identifier, using indexator (Read only)
`list[identifier]'

# Methods
* `void Add(Entity entity)`
> Adds Entity to dictionary

* `void Remove(Identifier key)`
> Removes an entity from dictionary by entity Identifier

* `void Remove(Entity entity)`
> Removes an entity from dictionary

* `Entity Get(string key)`
> Gets an entity by it's Identifier

* `void Exec(Action<Entity> executable)`
> Applies `executable` to every entity in the dictionary 