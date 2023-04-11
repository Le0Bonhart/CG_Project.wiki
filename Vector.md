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
# Operators
* `vector1 + vector2`
> Returns Vector by element-wise addition of vector1 and vector2.
* `vector1 - vector2`
> Returns Vector by element-wise substraction of vector1 and vector2.
* `vector * scalar`
> Element-wise vector on float type scalar multiplication (commutative).
* `vector / scalar`
> Element-wise vector on float type scalar division.
* `vector1 % vector2`
> Orthogonal scalar product.
* `vector1 ^ vector2`
> Vector product (For 3 dimensional vectors only)


