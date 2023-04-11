# Overview
VectorSpace class contains info about basis and methods to operate with vectors and points as if they are in that basis.
# Constructors
* `VectorSpace(params Vector[] basis)`
> Generates VectorSpace with specified vectors as basis.
# Fields
* `Vector[] _basis`
> Array of vectors that is considered as basis.
# Methods
* `ScalarProduct(Vector vector1, Vector vector2)`
> Returns float value of scalar product in VectorSpace basis.
* `Length(Vector vector)`
> Returns float length of the vector in VectorSpace basis.
* `AsVector(Point point)`
> Returns vector that is corresponding to specified point in VectorSpace basis.