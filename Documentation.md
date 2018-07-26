## General

Following the documentation style of Boost.uBLAS, the tensor code documentation can be found in the [documentation](https://github.com/BoostGSoC18/tensor/tree/tensor/doc) folder and more specifically in the [tensor](https://github.com/BoostGSoC18/tensor/tree/tensor/doc/tensor) documentation folder. However, this page shall provide an overview.

## Overview of Tensor Math Operations

### Entrywise Operations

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

### Functions

| Operations                 |Operators    | Example                    |
| ---------------------------|:-----------:|----------------------------|
| Tensor Transposition       | `trans()`   |`auto Z = trans(X,{4,3,2})` |
| k-mode Tensor-Times-Vector | `prod()`    |`auto Z = prod(X,v,2);`     |

