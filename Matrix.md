#linear-algebra 

# Four Fundamental [[Vector Spaces#Subspace|Subspaces]]
## Column Space
$Col(A)$ is the span of all column vectors in $A$

**For any arbitrary matrix $A$ and $B$,**
1. $Col(AB) \subseteq Col(A)$ and $Col(AB) = Col(A)$ if $B$ is invertible
2. $Col(A^TA)=Col(A^T)$, $A^TA$ is a [[Symmetric Matrix|real symmetric matrix]]
*Proof:*
## Null Space
$Null(A)$ is the space of vectors that map to a zero output in $Ax=0$

**For any arbitrary matrix $A$ and $B$,**
1. $Null(B) \subseteq Null(AB)$ and $Null(B) = Null(AB)$ if $A$ is invertible
2. $Null(A^TA)=Null(A)$, $A^TA$ is a [[Symmetric Matrix|real symmetric matrix]]
*Proof:*

> If columns of $A$ are linearly independent, then $Null(A)=\{0\}$, the null space is a subspace of dimension 1 or more otherwise.

> If $b$ is in $Col(A)$, then $Ax=b$ has a solution.
> If $Null(A)$ is just the zero vector, then a unique solution exists. Infinite solutions exist otherwise.

> Elementary row operations change the column space but not the null space (linear dependency between the columns is preserved).
## Row Space
$Row(A)=Col(A^T)$ is the span of all row vectors in $A$

> Elementary row operations do not alter the span of rows.
> The columns of an echelon form and the original columns obey the same relations, but they have different column spaces.
## Left null Space
$Leftnull(A) = Null(A^T)$ is the space of vectors that map to a zero output in $A^Ty = 0$

> All vectors in basis of the **null space** are orthogonal to all vectors in the basis of **row space**.
> $Row(A) \perp Null(A)$
> $Col(A) \perp Leftnull(A)$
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
