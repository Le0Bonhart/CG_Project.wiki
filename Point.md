# Overview
Point class inherits DataTable, implementing basic operations on points.
> Note: By default (without transposition) point coordinates is stored as column, so data-wise N dimensional Point is equivalent to Nx1 dimensional DataTable
# Constructors
* `Point(int N)`
> Generates N dimensional point with every coordinate equal to zero.
* `Point(params float[] data)`
> Generates point with every coordinate equal to corresponding value of the array.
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