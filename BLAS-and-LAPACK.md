BLAS and LAPACK are libraries that were written many years ago (in Fortran) to perform common linear algebra operations. Much of the code in this project, specifically the matrix library, depends on BLAS and LAPACK.

Documentation for BLAS and LAPACK consists mostly of the documentation for each function. For any given BLAS/LAPACK function, you will want to reference two documents:

1. The Fortran source file http://www.netlib.org/blas/ http://www.netlib.org/lapack/single/
2. The cblas/lapacke header http://www.netlib.org/blas/cblas.h http://www.netlib.org/lapack/lapacke.h

The Fortran source provides documentation for function parameters, and the C headers show how to call BLAS and LAPACK functions from C code.