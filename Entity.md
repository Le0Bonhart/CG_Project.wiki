# Overview
Class for entities of any type

*  `enum EntityProps`
> Enum containing various types of entity parameters

# Constructors
> `Entity(CoordinateSystem coordinateSystem)`
> Generates entity in given coordinate system

# Properties
* ID
> Entity id

* CoordinateSystem
> Entity CoordinateSystem

## Indexator
Access to entity properties(parameters) can be done by indexator
> `entity[EnumProps prop]`

# Methods
* `void PropAdd(EntityProps prop, int val)`
> Adds entity property

* `void PropRemove(EntityProps prop)`
> Removes entity property

* `int GetProp(EntityProps prop)`
> Returns property value

* `void SetProp(EntityProps prop, int val)`
> Sets property value

* `KeyCollection ExistingProps()`
> Returns collection of existing properties
