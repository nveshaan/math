#probability 

* **Joint**: $\mathbb{P}(A \cap B)$. **Marginal**: $\mathbb{P}(A) = \sum_B \mathbb{P}(A \cap B)$ (sum out the other variable).
* **Conditional**: $\mathbb{P}(A \mid B) = \frac{\mathbb{P}(A \cap B)}{\mathbb{P}(B)}$, $\mathbb{P}(B) > 0$.
* **Multiplication / chain rule**: $\mathbb{P}(A_1 \cap \cdots \cap A_n) = \mathbb{P}(A_1)\mathbb{P}(A_2 \mid A_1)\cdots\mathbb{P}(A_n \mid A_1 \cap \cdots \cap A_{n-1})$.
* **Conditional independence**: $A \perp\!\!\!\perp B \mid C$ iff $\mathbb{P}(A \cap B \mid C) = \mathbb{P}(A \mid C)\mathbb{P}(B \mid C)$.

* $\mathbb{P}(A \cap B) = \mathbb{P}(B)\mathbb{P}(A \mid B)$ is called the **factorization of the joint distribution**.
* $A$ and $B$ can be [[Sample Space, Events, Axioms#Mutually Exclusive vs. Independent|independent]], yet **dependent given** $C$ (and the reverse).

# Total Probability and Bayes’ Theorem

Let $B_1, \dots, B_n$ partition $\Omega$ (disjoint, exhaustive). Then

$$\mathbb{P}(A) = \sum_{i=1}^{n} \mathbb{P}(A \mid B_i)\mathbb{P}(B_i), \qquad \mathbb{P}(B_j \mid A) = \frac{\mathbb{P}(A \mid B_j)\mathbb{P}(B_j)}{\sum_i \mathbb{P}(A \mid B_i)\mathbb{P}(B_i)}.$$

Terminology: $\mathbb{P}(B_j)$ prior, $\mathbb{P}(A \mid B_j)$ likelihood, $\mathbb{P}(B_j \mid A)$ posterior.
