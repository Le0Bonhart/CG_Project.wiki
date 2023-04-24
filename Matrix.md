# Overview
Matrix class inherits abstract class DataTable, implements classic linear algebra matrix operations.
# Constructors
* `Matrix(int rows, int cols)`
> Generates a zero matrix with the specified size.
*  `Matrix(int n)`
> Generates an identity matrix with n rows and n columns.
* `Matrix(float[,] data)`
> Generates a matrix based on basic 2D array.
# Methods

* `float BilinearForm(Vector vector1, Vector vector2)`
> Returns a float value of bilinear form, defined by matrix, with vector1 and vector2 as inputs.

* `Matrix Minor(int row, int col)`
> Returns a matrix created by deleting the i row and the j column from the current matrix. 

* `float GetCofactor(int row, int col)`
> For a square matrix returns the cofactor of an element in specified row and column.

* `float Determinant()`
> For a square matrix returns it's determinant.

* `Matrix Inverse()`
> For a square matrix with non-zero determinant returns it's inverse.

## Static methods
* `Matrix RotationX(float angle)`
> Returns a matrix which represents the rotation in 3D around X axis at a specified angle (in degrees). 

* `Matrix RotationY(float angle)`
> Returns a matrix which represents the rotation in 3D around Y axis at a specified angle (in degrees). 

* `Matrix RotationZ(float angle)`
> Returns a matrix which represents the rotation in 3D around Z axis at a specified angle (in degrees). 

* `Matrix Rotation(float x, float y, float z)`
> Returns a matrix which represents the rotation in 3D around all axes equal to consecutive rotations around axis X at **x** degrees, axis Y at **y** degrees and axis Z at **z** degrees.

* `Matrix GeneralRotation(int dim, int axisInd1, int axisInd2, float angle)`
> Returns a matrix which represents the rotation in N dimensional space in the plane, determined by two axes (starting from zero), at a specified angle (in degrees).

* `Matrix Gram(params Vector[] vectors)`
> Returns a Gram matrix for a given array of vectors.

* `Matrix Sum(Matrix matrix1, Matrix matrix2)`
> Element-wise sum of matrices.

* `Matrix ScalarMult(float scalar, Matrix matrix)`
> Element-wise multiplication of a matrix and a scalar of float type.

* `Matrix MatrixMult(Matrix matrix1, Matrix matrix2)`
> Standart matrix multiplication.

* `Matrix ConvFromVector(Vector vector)`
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

