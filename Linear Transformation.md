#linear-algebra 

$T$ is linear iff $T(\mathbf{u}+\mathbf{v})=T(\mathbf{u})+T(\mathbf{v})$ and $T(c\mathbf{u}) = cT(\mathbf{u})$. Hence, $T(0)=0$ as $T(c0)=c\ T(0)$.

- Every linear transformation is just a [[Matrix|matrix]] multiplication. $T(x) = Ax$, $A = [T(e_1)\ ...\ T(e_n)]$
- $T$ is linear iff each entry of the output is a linear function of the entries of the input, with no constant terms
- If $T: \mathbb{R}^n \rightarrow \mathbf{R}^m$ is a linear transformation, then the zero vector must be a solution to the equation $T(x) = 0$.

> $T$ is one-to-one iff $A$ has pivot in every column.
> $T$ is onto iff $A$ has pivot in every row.

## Linear Transformation w.r.t a [[Change of Basis|basis]]
$$
[v]_{B_2} = [T(x)]_{B_2} = M[x]_{B_1}
$$
$v=B_2[v]_{B_2}$
$x=B_1[x]_{B_1}$

$v = T(x) = Ax$

$$
[v]_{B_2} = B^{-1}_2v = B_2^{-1}Ax = B_2^{-1}AB_1[x]_{B_1}
$$
$M = [T]^{B_2}_{B_1} = B_2^{-1}AB_1$

*Ex:*
