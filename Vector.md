# Overview
Vector inherits Point and implements implements classic geometry operations with vectors.
# Constructors
* `Vector(int dim)`
> Generates N dimensional vector with every coordinate equal to zero.
* `Vector(params float[] data)`
> Generates vector with every coordinate equal to corresponding value of the array.
# Methods
* `Length()`
> Returns orthogonal length of vector.

* `float ScalarProduct(Vector vector)`
> Orthogonal scalar product.

* `Vector VectorProduct(Vector vector)`
> Orthogonal 3D vector product.

## Static methods
* `Vector Sum(Vector vector1, Vector vector2)`
> Element-wise vector sum.

* `Vector ScalarMult(Vector vector, float scalar)`
> Element-wise vector on scalar multiplication.

* Vector ConvFromMatrix(Matrix matrix)
> Converting Matrix Nx1 into N dimensional Vector.

# Operators
* `vector1 + vector2`
> `Sum(vector1, vector2)`
* `vector1 - vector2`
> `Sum(vector1, ScalarMult(vector2, -1))`
* `vector * scalar` or `scalar * vector`
> `ScalarMult(vector, scalar)`
* `vector / scalar`
> `ScalarMult(vector, 1/scalar)`
* `vector1 % vector2`
> `ScalarProduct(vector1, vector2)`
* `vector1 ^ vector2`
> `VectorProduct(vector1, vector2)`


