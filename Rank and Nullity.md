#linear-algebra 

For a [[Matrix|matrix]] $A \in \mathbb{R}^{m\times n}$,

rank($A$) = number of pivots (in echelon form) = number of LI rows = number of LI columns = dimension of [[Matrix#Column Space|column space]] = dimension of [[Matrix#Row Space|row space]] = size of the largest non-zero minor.

nullity($A$) = number of free variables = dimension of [[Matrix#Null Space|null space]].

- rank($A$) = rank($A^T$) = rank($A^TA$) = rank($AA^T$)
- rank($A$) $\le$ min($m,n$)
- rank($A+B$) $\le$ rank($A$) + rank($B$)
- rank($AB$) $\le$ min(rank($A$), rank($B$))
- **Sylvester:** rank($A$) + rank($B$) - n $\le$ rank($AB$) for $A \in \mathbb{R}^{m \times n}, B \in \mathbb{R}^{n \times p}$

> rank is unchanged by multiplying with an invertible matrix.
> rank of a diagonal matrix is the number of non-zero diagonal entries.

> For an $n\times n$ matrix $A$: rank $A=n\iff$ [[Determinant|det]] $A \ne 0\iff$ $A$ is invertible $\iff Ax = 0$ has only the trivial solution $\iff 0$ is not an [[Eigenvalues & Eigenvectors|eigenvalue]].

## Rank-Nullity Theorem

**rank + nullity = total no. of columns**
$dim(\text{Col}(A)) + dim(\text{Null}(A)) = n$
