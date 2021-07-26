# Matrix 
A matrix is a rectangular arrangement of numbers into rows and/or columns, these numbers in a matrix are referred to as an element. This arrangement is also known as an array. A matrix is usually represented by a capital letter such as A or B and so on. The elements of a matrix are represented by a lowercase letter with a subscript of row and column. A sample 2d matrix of dimension (4,3) is given as 

<img src="https://latex.codecogs.com/svg.image?\begin{bmatrix}a11&space;&a12&space;&space;&a13&space;&a14&space;\\&space;b11&space;&b12&space;&space;&b13&space;&b14&space;\\&space;c11&space;&c12&space;&space;&c13&space;&c14\end{bmatrix}"/>

In math, 1-indexed matrix version is common whereas in programming it is 0-indexed matrices.

A matrix is used to represent the coefficients in a system of linear equations. Common operations such as addition, subtraction and can be performed with arrays.
|---|---|---|
|---|---|---|
| Addition | Add the corresponding elements- the two matrices must be  the same dimension i.e. rows must match and columns must match too. | A[2,3] + B[2,3] |
| Subtraction | Similar to addition instead use a minus operation. It is also referred to as addition of negative matrix i.e. A+ (-B) | A[2,3] - B[2,3] |
| Scalar multiplication | The matrix is multiplied by a scalar constant | n . A[2,3] |
| Matrix multiplication | a.k.a. dot product of rows and columns.  It is not commutative whereas it is associative | A[1,2] . B [2,3] = C[1,3] |
| Transpose a matrix | Swap the rows and columns | Transpose (A[2,3]) is  A<sup>T</sup>[3,2]) |

## Matrix properties
Rank of a matrix indicates the number of rows that are independent of each other (same for columns). If the rank equals the number of variables, there exists a unique solution and the rows (or columns) are linearly independent. For a non-zero matrix the rank is at least 1.

### Inverse of a matrix
* It must be a square matrix - and inverse is referred to as A<sup>-1</sup>


### Using Identity Matrix (aka Unit matrix)
* Identity Matrix is always a square matrix with 1s on the main diagonal elements and 0s on all the other elements. 
* The order of an identity matrix is always n, i.e. dimension nxn. 
* Identity matrix is the only idempotent matrix with non-zero determinant.  An idempotent matrix is a matrix which, when multiplied by itself, yields itself.

* a matrix, multiplied by its inverse, if it’s defined, will always result in an Identity Matrix. When identity matrix is the product of two square matrices, the two matrices are said to be the inverse of each other e.g. A . A<sup>-1</sup>  = I    
* Matrices without an inverse are “singular” or “degenerate”
* An identity matrix is equal to its own transpose i.e. I = I<sup>T</sup>  




