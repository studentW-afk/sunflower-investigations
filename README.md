# Sunflower Investigations

*Student W · December 2026*

How large can a family of sets of the same size be if it contains no sunflower of a prescribed number of petals? A sunflower consists of distinct sets whose pairwise intersections are all equal.

## I. Coordinate deletion in sunflower-free word families

**What can one deletion destroy?**

Take three words:

```
0 0 0
0 1 1
1 2 2
```

In a three-word sunflower, the symbols in each column are either all equal or all distinct. These words are not a sunflower: the first column has exactly two equal symbols. Delete that column and we obtain `00`, `11`, `22`. The words remain distinct, but now they form a sunflower.

Can we always choose a coordinate to delete and retain a fixed positive fraction of the original family? The paper constructs families of exactly $2^R$ words of length $R$ for which every deletion is injective, yet even the best coordinate permits only a vanishing fraction to be retained without a three-petal sunflower. It also determines when such vanishing retention is possible as the alphabet size grows.

[Read paper (PDF)](Paper_I.pdf)

## II. Sharp intersection bounds for spread laws of bounded VC dimension

**How much can two independent random sets share?**

Consider two lotteries. In the first, choose one of two singletons with equal probability. In the second, choose one of four pairs with equal probability:

| Lottery A | Lottery B |
| :--- | :--- |
| {a}, {b} | {a, a₁}, {a, a₂}, {b, b₁}, {b, b₂} |
| Expected intersection: 0.50 | Expected intersection: 0.75 |

Both laws are 1/2-spread and have VC dimension one. The first has two marginal probabilities of 1/2; the second has two of 1/2 and four of 1/4. The expected intersection is the sum of their squares. Adding a level to the lottery increases the overlap without changing either constraint.

How large can the overlap become? The paper establishes a sharp dimension-uniform asymptotic, the order of the correction at every fixed dimension, and the sharp arithmetic-dependent first-order coefficient in dimension one. In dimension two, a construction refutes the proposed coefficient 3/2; the sharp coefficient remains open.

[Read paper (PDF)](Paper_II.pdf)

## III. Reconstructing the sunflower bound from planar tensor prices

**How do independent choices become a shared choice?**

Return to the three words `000`, `011`, `122`. Let three groups independently choose one word each. There are 27 ordered choices. Keep a choice only if every column is all equal or all distinct.

Only three choices survive: all three groups choose `000`, all choose `011`, or all choose `122`. The three distinct words fail in the first column; a tuple with exactly two equal words fails wherever the third word differs.

The surviving choices share a word. What does it cost to enforce this relation through local algebraic operations? Conditional on OpenAI's simultaneous planar spectral existence theorem, the paper reconstructs the fixed-petal exponential sunflower bound using geometric placements and exact algebraic tests.

[Read paper (PDF)](Paper_III.pdf)

## Historical Exposition — In search of the sunflower bound: A mathematical chronicle

**Six points, twenty triples.**

Choose triples from six labeled points. There are twenty possible triples. For example, the three triples {1, 2, 3}, {1, 4, 5}, {2, 4, 6} are not a sunflower: their pairwise intersections are {1}, {2} and {4}. How many triples can we keep without creating a sunflower of three members?

I began investigating such questions in January 2026. The chronicle follows the journey through finite extremal problems, degree and matching constraints, disjointness graphs, additive constructions, spread laws and tensor restrictions, including approaches that did not work. It ends with Week 45 (1 December 2026); subsequent results appear in the research papers. Some historical computational exclusions remain conditional.

[Read the historical exposition (PDF)](Historical_Exposition.pdf)

---

Please cite the individual manuscript title, Student W and the edition consulted.

The original manuscript text is available under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), to the extent Student W holds the relevant rights.
