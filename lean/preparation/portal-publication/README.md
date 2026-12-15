# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős Problem 699 on a common prime divisor of two binomial coefficients

## Original statement

    For every admissible triple, does there exist a prime $p\ge i$ that satisfies the following divisibility condition?
    $$
    p\mid\gcd\!\left(\binom{n}{i},\binom{n}{j}\right)
    $$

## Source or original work

    Paul Erdős and George Szekeres, Some number theoretic problems on binomial coefficients, Australian Mathematical Society Gazette 5, no. 3 (1978), pp. 97–99. Printed p. 97, Conjecture 1, equation (4).

## Definitions and assumptions

    Let $n,i,j$ be natural numbers with $1\le i<j\le n/2$. The two binomial coefficients are taken from row $n$.

## Source attribution

Authors: Paul Erdős, George Szekeres

Location: Printed p. 97, Conjecture 1, equation (4).

Erdős and Szekeres posed the conjecture and proved the gcd bound in equation (3). Paul Lee registered a formal proof in the range where the square of the larger lower index is strictly less than the row index. Liam Price’s proof claim, produced with GPT 5.6 Sol Pro, gives two further restricted ranges.

Previous manuscript commit: `2a2d3a106b32d577aae9d6b904f02be43f38b1f5`

## 中文题名

Erdős 第 699 题关于同行两个二项式系数的公素因子

## 中文题面

对每个符合条件的三元组，是否存在素数 $p\ge i$，满足下列整除条件？
$$
p\mid\gcd\!\left(\binom{n}{i},\binom{n}{j}\right)
$$

## 中文假设

令 $n,i,j$ 为自然数，满足 $1\le i<j\le n/2$。两个二项式系数取自第 $n$ 行。

## 中文来源说明

Paul Erdős 与 George Szekeres，《二项式系数的若干数论问题》，Australian Mathematical Society Gazette 第 5 卷第 3 期（1978），第 97–99 页。印刷第 97 页，猜想 1，式（4）。
