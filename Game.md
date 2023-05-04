# Overview
Game process class.

# Constructors
* `Game(CoordinateSystem cs, EntityList entities)`
> Creates Game object with specified coordinate system, and list of active entities

# Properties
* `CoordinateSystem` (Read only)
> Returns current coordinate system

## Indexator
* `game[identifier]`
> Returns entity from active entities list by it's identifier

# Methods
* `void Push(Entity entity)`
> Adds entity to active entities list

* `void Remove(Identifier id)`
> Removes entity from active entities list

* `void Run()`
> Starts the game

* `void Update()`
> Updates state of the game

* `void Exit()`
> Stops the game






