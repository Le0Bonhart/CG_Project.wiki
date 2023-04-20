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
* `BilinearForm(Vector vector1, Vector vector2)`
> Returns float value of bilinear form, defined by matrix, with vector1 and vector2 as inputs.
* `Matrix Minor(int row, int col)`
> Returns Matrix constructed by deleting i row and j column from current Matrix. 
* `GetCofactor(int row, int col)`
> For square matrix returns cofactor of element in specified row and column.
* `Determinant()`
> For square matrix returns it's determinant.
* `Inverse()`
> For square matrix with non zero determinant returns it's inverse.
## Static methods
* `RotationX(float angle)`
> Returns matrix witch represent a rotation in 3D around X axis at specified angle (in degrees). 
* `RotationY(float angle)`
> Returns matrix witch represent a rotation in 3D around Y axis at specified angle (in degrees). 
* `RotationZ(float angle)`
> Returns matrix witch represent a rotation in 3D around Z axis at specified angle (in degrees). 
* `Rotation(float x, float y, float z)`
> Returns matrix witch represent a rotation in 3D around all axises equal to consecutive rotations around axis X at **x** degrees, axis Y at **y** degrees and axis Z at **z** degrees .
* `GeneralRotation(int dim, int axisInd1, int axisInd2, float angle)`
> Returns matrix witch represent a rotation in N dimensional space in the plane, determined by two axises (starting from zero), at specified angle (in degrees).
* `Gram(params Vector[] vectors)`
> Returns Gram matrix for a given array of vectors.
# Operators
* `matrix1 + matrix2`
> Element-wise sum of matrices.
* `matrix1 - matrix2`
> Element-wise difference of matrices.
* `matrix * scalar`
> Element-wise matrix on float type scalar multiplication (commutative).
* `matrix / scalar`
> Element-wise matrix on float type scalar division.
* `matrix1 * matrix2`
> Standart matrix multiplication.
* `matrix1 / matrix2`
> Equivalent to multiplication of matrix1 on inverse of matrix2.
* `vector * matrix2`
> Converts vector to matrix and returns matrix * matrix2
* `matrix1 * vector`
> Converts vector to matrix and returns matrix1 * matrix
## Conversion
* `(Matrix)vector`
> explicit conversion from Vector to Matrix

