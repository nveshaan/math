#linear-algebra 

$$
T(cu) = c\ T(u)\\
T(u+v)=T(u)+T(v)
$$
$T(0)=0$ as $T(c0)=c\ T(0)$

> $T$ is linear iff each entry of the output is a linear function of the entries of the input, with no constant terms

> Every linear transformation is just a [[Matrix|matrix]] multiplication

> If $T: \mathbb{R}^n \rightarrow $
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
