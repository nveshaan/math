#linear-algebra 

It is a real [[Symmetric Matrix|symmetric matrix]] with all positive [[Eigenvalues & Eigenvectors|eigenvalues]].

> For symmetric matrices:
> 	signs of pivots = signs of eigenvalues

A symmetric matrix $A$ is positive definite if,
1. all the eigenvalues are positive, or
2. all the pivots are positive, or
3. all the $n$ upper left determinants are positive, or
4. $x^TAx>0 \ \forall \ x$ except $x=0$

# Positive Semi-Definite Matrix
1. all eigenvalues are non-negative
2. all pivots are non-negative
3. all $n$ upper left determinants are non-negative
4. $x^TAx \ge 0$

> Similarly, negative definite and negative semi-definite can be defined.
> It is not necessary for a matrix to be one of PD, PSD, ND, NSD. It can be neither of any above.
