# Overview
Basic abstract class for 2D tables of float type data.
# Properties
* Rows (Read only) 
> Amount of rows in a table.
* Cols (Read only)
> Amount of columns in a table.
* Size (Read only)
> Total amount of elements
## Indexator
> Access to elements is implemented as an indexator where the first index is a row and the second is a column. (Indexation starts from 0)
* Getting a value from first row and second column of the table:
 `float x = table[0, 1];`
* Setting a value:
 `table[0, 1] = x;`
# Methods
* `dynamic Transposed()`
> Returns transposed version of DataTable derived type object, result type is equal to the type of given object.  
* `void Transpose()`
> Inplace transposition of a table.
* `bool IsTransposed()`
> Returns true if table is transposed, otherwise return false.
*  `string ToString()`
> Returns string representation of the table. (Cannot be overridden)