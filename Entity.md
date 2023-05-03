# Overview
Class for entities of any type

# Entity properties
*  `enum EntityProps`
> Enum containing various types of entity parameters

# Constructors
> `Entity(CoordinateSystem coordinateSystem)`
> Generates an entity in a given coordinate system

# Properties
* Identifier
> Entity identifier

* CoordinateSystem
> Entity CoordinateSystem

## Indexator
Access to entity properties(parameters) can be done by an indexator
> `entity[EnumProps prop]`

# Methods
* `void RemoveProp(EntityProps prop)`
> Removes an entity property

* `int GetProp(EntityProps prop)`
> Returns a property value

* `void SetProp(EntityProps prop, object val)`
> Sets a property value(Can be used to add new property)

* `KeyCollection ExistingProps()`
> Returns a collection of existing properties
