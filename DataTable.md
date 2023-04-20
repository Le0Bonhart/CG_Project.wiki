# Overview
Basic abstract class for 2D tables of float type data.
# Properties
* Rows 
> Read only property which returns amount of rows in a table.
* Cols 
> Read only property which returns amount of columns in a table. 
## Indexator
> Access to elements is implemented as indexator where first index is a row and second is a column. (Indexation starts from 0)
* Getting a value from first row and second column of the table:
 `float x = table[0, 1];`
* Setting a value:
 `table[0, 1] = x;`
# Methods
* `dynamic Transposed()`
> Returns transposed version of DataTable derived type object, result type is equal to the type of current object.  
* `void Transpose()`
> Inplace transposing a table.
* `bool IsTransposed()`
> Returns true if table is transposed, false otherwise.
*  `string ToString()`
> Returns string representation of the table. (Cannot be overridden)