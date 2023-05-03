# Overview
Class for entities of any type

# Entity properties
*  `enum EntityProps`
> Enum containing various types of entity parameters

# Constructors
> `Entity(CoordinateSystem coordinateSystem)`
> Generates an entity in a given coordinate system

# Properties
* ID
> Entity id

* CoordinateSystem
> Entity CoordinateSystem

## Indexator
Access to entity properties(parameters) can be done by an indexator
> `entity[EnumProps prop]`

# Methods
* `void PropAdd(EntityProps prop, int val)`
> Adds an entity property

* `void PropRemove(EntityProps prop)`
> Removes an entity property

* `int GetProp(EntityProps prop)`
> Returns a property value

* `void SetProp(EntityProps prop, int val)`
> Sets a property value

* `KeyCollection ExistingProps()`
> Returns a collection of existing properties
