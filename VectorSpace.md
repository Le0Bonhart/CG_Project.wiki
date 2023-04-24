# Overview
VectorSpace class contains info about basis and methods to operate with vectors and points that are in that basis.
# Constructors
* `VectorSpace(params Vector[] basis)`
> Generates VectorSpace with specified vectors as basis.
# Properties
* Basis (Read only)
> Array of vectors that is considered as basis.
# Methods
* `float ScalarProduct(Vector vector1, Vector vector2)`
> Returns scalar product in VectorSpace basis.

* `Vector VectorProduct(Vector vector1, Vector vector2)`
> Returns Vector product in VectorSpace basis.

* `float Length(Vector vector)`
> Returns the length of the vector in VectorSpace basis.

* `Vector AsVector(Point point)`
> Returns the vector that is correspondant to the specified point in VectorSpace basis.