#probability

| Situation                                           | Formula                                     | Note                                           |
| :-------------------------------------------------- | :------------------------------------------ | :--------------------------------------------- |
| Arrange $r$ of $n$ distinct objects                 | $P(n, r) = \frac{n!}{(n-r)!}$               | order matters                                  |
| Choose $r$ of $n$                                   | $\binom{n}{r} = \frac{n!}{r!(n-r)!}$        | order does not matter                          |
| Arrangements with repeats ($n_1, \dots, n_k$ alike) | $\frac{n!}{n_1! \, n_2! \cdots n_k!}$       | e.g. MISSISSIPPI: $\frac{11!}{4!4!2!} = 34650$ |
| Circular arrangements of $n$                        | $(n-1)!$                                    | $(n-1)!/2$ if reflections are identical        |
| Choose $r$ with repetition                          | $\binom{n+r-1}{r}$                          | multisets                                      |
| Non-negative solutions of $x_1 + \cdots + x_k = n$  | $\binom{n+k-1}{k-1}$                        | stars and bars                                 |
| Positive solutions of $x_1 + \cdots + x_k = n$      | $\binom{n-1}{k-1}$                          | each $x_i \ge 1$                               |
| Derangements of $n$                                 | $D_n = n! \sum_{i=0}^{n} \frac{(-1)^i}{i!}$ | $D_3 = 2, \; D_4 = 9, \; D_5 = 44$             |
### Useful identities

- $\binom{n}{r} = \binom{n}{n-r}$; $\binom{n}{r} = \binom{n-1}{r} + \binom{n-1}{r-1}$ (Pascal).
- $\sum_{r=0}^{n} \binom{n}{r} = 2^n$; $\sum_{r} (-1)^r \binom{n}{r} = 0$; $\sum_{r} r \binom{n}{r} = n 2^{n-1}$.
- Vandermonde: $\sum_{k} \binom{m}{k}\binom{n}{r-k} = \binom{m+n}{r}$.
- Binomial theorem: $(x+y)^n = \sum_{r=0}^{n} \binom{n}{r} x^{n-r} y^r$.
