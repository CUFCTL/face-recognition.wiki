Linear Algebra is a very broad and useful branch of mathematics which involves scalars, vectors, matrices, and even tensors! It is widely used throughout science and engineering, and it is especially useful for this project. If you have not yet encountered linear algebra, please refer to the resources on the main page of the wiki.

### BLAS and LAPACK

BLAS and LAPACK are libraries that were written many years ago (in Fortran) to perform common linear algebra operations. Much of the code in this project, specifically the matrix library, depends on BLAS and LAPACK. More information can be found here:

http://www.netlib.org/blas/
http://www.netlib.org/lapack/

Documentation for BLAS and LAPACK consists mostly of the documentation for each function. For any given BLAS/LAPACK function, you will want to reference two documents:

1. The Fortran source file http://www.netlib.org/blas/ http://www.netlib.org/lapack/single/
2. The cblas/lapacke header http://www.netlib.org/blas/cblas.h http://www.netlib.org/lapack/lapacke.h

The Fortran source provides documentation for function parameters, and the C headers show how to call BLAS and LAPACK functions from C code.

For example, to view the documentation for `sgemm` (matrix multiplication) in BLAS:

http://www.netlib.org/blas/sgemm.f

And `ssyev` (eigendecomposition of a symmetric matrix) in LAPACK:

http://netlib.org/lapack/single/ssyev.f

### cuBLAS

TODO

### MAGMA

TODO