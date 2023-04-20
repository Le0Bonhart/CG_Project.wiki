# Overview
Matrix class inherits abstract class DataTable, implements classic linear algebra matrix operations.
# Constructors
* `Matrix(int rows, int cols)`
> Generates zero matrix with specified size.
*  `Matrix(int n)`
> Generates identity matrix with n rows and n columns.
* `Matrix(float[,] data)`
> Generates matrix based on basic 2D array.
# Methods

* `float BilinearForm(Vector vector1, Vector vector2)`
> Returns float value of bilinear form, defined by matrix, with vector1 and vector2 as inputs.

* `Matrix Minor(int row, int col)`
> Returns Matrix constructed by deleting i row and j column from current Matrix. 

* `float GetCofactor(int row, int col)`
> For square matrix returns cofactor of element in specified row and column.

* `float Determinant()`
> For square matrix returns it's determinant.

* `Matrix Inverse()`
> For square matrix with non zero determinant returns it's inverse.

## Static methods
* `Matrix RotationX(float angle)`
> Returns matrix witch represent a rotation in 3D around X axis at specified angle (in degrees). 

* `Matrix RotationY(float angle)`
> Returns matrix witch represent a rotation in 3D around Y axis at specified angle (in degrees). 

* `Matrix RotationZ(float angle)`
> Returns matrix witch represent a rotation in 3D around Z axis at specified angle (in degrees). 

* `Matrix Rotation(float x, float y, float z)`
> Returns matrix witch represent a rotation in 3D around all axises equal to consecutive rotations around axis X at **x** degrees, axis Y at **y** degrees and axis Z at **z** degrees.

* `Matrix GeneralRotation(int dim, int axisInd1, int axisInd2, float angle)`
> Returns matrix witch represent a rotation in N dimensional space in the plane, determined by two axises (starting from zero), at specified angle (in degrees).

* `Matrix Gram(params Vector[] vectors)`
> Returns Gram matrix for a given array of vectors.

* `Matrix Sum(Matrix matrix1, Matrix matrix2)`
> Element-wise sum of matrices.

* `Matrix ScalarMult(float scalar, Matrix matrix)`
> Element-wise matrix on float type scalar multiplication

* `Matrix MatrixMult(Matrix matrix1, Matrix matrix2)`
> Standart matrix1 on matrix2 multiplication.

* `Matrix ConvFromVectror(Vector vector)`
> Rewrites vector data to matrix with the same dimensions.

# Operators
* `matrix1 + matrix2`
> `Sum(matrix1, matrix2)`

* `matrix1 - matrix2`
> `Sum(matrix1, ScalarMult(-1, matrix2))`

* `matrix * scalar` or 'scalar * matrix'
> `ScalarMult(scalar, matrix)`

* `matrix / scalar`
> `ScalarMult(1/scalar, matrix)`

* `matrix1 * matrix2`
> `MatrixMult(matrix1, matrix2)`

* `matrix1 / matrix2`
>  MatrixMult(matrix1, matrix2.Inverse())

* `vector * matrix` or `matrix * vector`
> `MatrixMult(ConvFromVector(vector), matrix)` 

## Conversion
* `(Matrix)vector`
> explicit conversion from Vector to Matrix

