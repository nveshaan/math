#linear-algebra 

An **inner product** on a [[Vector Spaces|vector space]] assigns a number
$$
\langle \mathbf{u}, \mathbf{v}\rangle
$$
to each pair of vectors, generalizing the *dot product*.

- **Symmetry:** $\langle \mathbf{u}, \mathbf{v}\rangle = \langle \mathbf{v}, \mathbf{u}\rangle$
- **Linearity:** $\langle a\mathbf{u}+b\mathbf{w}, \mathbf{v}\rangle = a\langle \mathbf{u}, \mathbf{v}\rangle + b\langle \mathbf{w}, \mathbf{v}\rangle$
- **Positivity:** $\langle \mathbf{u}, \mathbf{u}\rangle \ge 0$, and $\langle \mathbf{u}, \mathbf{u}\rangle = 0$ iff $\mathbf{u}=\mathbf{0}$

# Weighted Inner Product
$$
\langle \mathbf{u}, \mathbf{v}\rangle_M = \mathbf{u}^TM\mathbf{v}
$$
