## General

Following the documentation style of Boost.uBLAS, the tensor code documentation can be found in the [documentation](https://github.com/BoostGSoC18/tensor/tree/tensor/doc) folder and more specifically in the [tensor](https://github.com/BoostGSoC18/tensor/tree/tensor/doc/tensor) documentation folder. Additionally, most functions and data structures are doxygen documented. This page shall provide an overview and demonstrate how uBLAS was extended with tensors.

## Overview of Tensor Math Operations

### Entrywise Operations

Entrywise tensor operations perform a binary or unary operations on tensor, matrix and vector elements with the same multi-index. The operators are overloaded and implemented in [operators_arithmetic.hpp](https://github.com/BoostGSoC18/tensor/blob/tensor/include/boost/numeric/ublas/tensor/operators_arithmetic.hpp).

| Operations                      |Operators         | Example       |
| --------------------------------|:----------------:|---------------|
| Binary Operations with Tensors  | `+,-,/,*`        |`auto Z = X*Y;`| 
| Binary Operations with Matrices | `+,-,/,*`        |`auto Z = X*A;`|
| Binary Operations with Vectors  | `+,-,/,*`        |`auto Z = X*v;`|
| Binary Operations with Scalars  | `+,-,/,*`        |`auto Z = 4*X;`|
| Unary Operations                | `+,-`            |`auto Z = -X;` |

### Computed Assignment

| Operations                    |Operators         | Example             |
| ------------------------------|:----------------:|---------------------|
| Operations with Tensors       | `+=,-=,/=,*=`    |`Z += X;`, `Z *= Y;` |
| Operations with Scalars       | `+=,-=,/=,*=`    |`Z += 4;`            |

### Free Functions

The following free tensor functions are implemented in [functions.hpp](https://github.com/BoostGSoC18/tensor/blob/tensor/include/boost/numeric/ublas/tensor/functions.hpp). Internally they call generic functions, defined in [multiplication.hpp](https://github.com/BoostGSoC18/tensor/blob/tensor/include/boost/numeric/ublas/tensor/multiplication.hpp) and [algorithms.hpp](https://github.com/BoostGSoC18/tensor/blob/tensor/include/boost/numeric/ublas/tensor/algorithms.hpp), that are implemented in terms of pointers, strides and offsets.

| Operations                 |Operators       | Example                    |
| ---------------------------|----------------|----------------------------|
| Tensor Transposition       | `trans()`      |`auto Z = trans(X,{4,3,2})` |
| k-mode Tensor-Times-Vector | `prod()`       |`auto Z = prod(X,v,2);`     |
| k-mode Tensor-Times-Matrix | `prod()`       |`auto Z = prod(X,A,2);`     |
| Tensor-Times-Tensor        | `prod()`       |`auto Z = prod(X,Y,{1,3});`, `auto Z = prod(X,Y,{1,3},{4,2});` |
| Inner Product              | `inner_prod()` |`auto a = inner_prod(X,Y);`|
| Outer Product              | `outer_prod()` |`auto Z = outer_prod(X,Y);`|

