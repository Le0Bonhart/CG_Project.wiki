# Overview
Point class inherits DataTable, implementing basic operations on points.
> Note: By default (without transposition) point coordinates are stored as a column, so data-wise N dimensional Point is equivalent to a DataTable with N by 1 dimensions.
# Constructors
* `Point(int N)`
> Generates an N dimensional point where every coordinate equals zero.
* `Point(params float[] data)`
> Generates a point where every coordinate is equal to the corresponding value of the array.
# Properties
## Indexator
* `this[i]`
> Since Point inherits DataTable, `this[i]` is the same as `this[i, 0]`
# Methods
* `Point PointVectorSum(Point point, Vector vector)`
> Element-wise addition.
# Operators
* `point + vector`
> `PointVectorSum(point, vector)`
* `point - vector`
> `PointVectorSum(point, -1 * vector)`