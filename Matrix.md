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
> Returns matrix witch represent a rotation in N dimensional space in the plane, determined by two axises, at specified angle (in degrees).
* `Gram(params Vector[] vectors)`
> Returns Gram matrix for a given array of vectors.
