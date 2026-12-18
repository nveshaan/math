#linear-algebra 

# Four Fundamental [[Vector Spaces#Subspace|Subspaces]]
## Column Space
$Col(A)$ is the span of all column vectors in $A$

**For any arbitrary matrix $A$ and $B$,**
1. $Col(AB) \subseteq Col(A)$ and $Col(AB) = Col(A)$ if $B$ is invertible
2. $Col(A^TA)=Col(A^T)$, $A^TA$ is a [[Symmetric Matrix|real symmetric matrix]]
*Proof:*

> Elementary row operations change the column space (and the left null space). Linear dependency between the columns is preserved).

> The columns of an echelon form and the original columns obey the same relations, but they have different column spaces.

## Null Space
$Null(A)$ is the space of vectors that map to a zero output in $Ax=0$

**For any arbitrary matrix $A$ and $B$,**
1. $Null(B) \subseteq Null(AB)$ and $Null(B) = Null(AB)$ if $A$ is invertible
2. $Null(A^TA)=Null(A)$, $A^TA$ is a [[Symmetric Matrix|real symmetric matrix]]
*Proof:*

> If columns of $A$ are linearly independent, then $Null(A)=\{0\}$, the null space is a subspace of dimension 1 or more otherwise.

> If $b$ is in $Col(A)$, then $Ax=b$ has a solution.
> If $Null(A)$ is just the zero vector, then a unique solution exists. Infinite solutions exist otherwise.

## Row Space
$Row(A)=Col(A^T)$ is the span of all row vectors in $A$

> Elementary row operations do not alter the span of rows (and of null space).

## Left null Space
$Leftnull(A) = Null(A^T)$ is the space of vectors that map to a zero output in $A^Ty = 0$

> All vectors in basis of the **null space** are orthogonal to all vectors in the basis of **row space**.
> $Row(A) \perp Null(A)$
> $Col(A) \perp Leftnull(A)$

### $A\mathbf{x}=b$
Every $\mathbf{x} = \mathbf{x}_r + \mathbf{x}_n$ with $\mathbf{x}_r \in$ row space, $\mathbf{x}_n \in \text{null}(A)$. The two parts are orthogonal. $A\mathbf{x}_r=\mathbf{b}, A\mathbf{x}_n=0$. If nullity = 0, then $\mathbf{x} = \mathbf{x}_r$.

# Rank-Nullity Theorem

**Rank + Nullity = Total no. of columns**
$dim(Null(A)) + dim(col(A)) = n$

> $dim(Null(A))$ = Nullity = no. of free variables
> $dim(Col(A))$ = Rank = no. of pivots

**For a $m$ x $n$ matrix A,**
1. $dim(Col(A)) = r$
2. $dim(Null(A)) = n-r$
3. $dim(Row(A)) = r$
4. $dim(Leftnull(A)) = m-r$

> $Rank(AB) \le min(Rank(A), Rank(B))$

# Special Matrices

1. [[Symmetric Matrix]]
2. [[Orthogonal Matrix]]
3. [[Positive Definite Matrix]]
4. [[Projections#Projection Matrix|Projection Matrix]]
5. [[Idempotent Matrix]]
6. [[Nilpotent Matrix]]
7. [[Involuntary Matrix]]
8. [[Diagonal Matrix]]
9. [[Hermitian Matrix]]
10. [[Eigenvalues & Eigenvectors#Similar Matrices|Similar Matrices]]
