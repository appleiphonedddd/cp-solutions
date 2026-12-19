# 791A - Bear and Big Brother: From Simulation to an Inequality Solution

Problem link: [Codeforces 791A](https://codeforces.com/problemset/problem/791/A)

The most direct way to solve this problem is simulation. In this post I want to show another angle: **turn the problem into an inequality and solve it directly with logarithms**, discuss the floating-point pitfalls that come with it, and compare the two approaches.

## Problem Summary

Limak and Bob weigh $a$ and $b$ respectively, with $a \le b$. Every year Limak's weight is tripled and Bob's weight is doubled. After how many years does Limak become **strictly** heavier than Bob? Constraints: $1 \le a \le b \le 10$.

## Approach 1: Brute-Force Simulation

Take Sample 2 ($a=4, b=9$) as an example:

| Year | Limak | Bob |
|:---:|:---:|:---:|
| 0 | 4 | 9 |
| 1 | 12 | 18 |
| 2 | 36 | 36 |
| 3 | 108 | 72 |

In year 2 the weights are equal, but the problem requires **strictly** greater, so we keep going. The answer is 3.

The loop simply continues while Limak $\le$ Bob. The worst case is $a=1, b=10$, which takes only 6 years, so the loop runs at most 6 times.

<details>
<summary>C solution (simulation)</summary>

```c
#include <stdio.h>

int main() {
    int a, b;
    scanf("%d %d", &a, &b);

    int years = 0;
    while (a <= b) {   // keep going until Limak is STRICTLY heavier
        a *= 3;
        b *= 2;
        years++;
    }

    printf("%d\n", years);
    return 0;
}
```

</details>

Note that the loop condition is `a <= b`, not `a < b`. This is exactly where "strictly greater" shows up in the code.

## Approach 2: Deriving an Inequality

After $n$ years, the weights are $a \cdot 3^n$ and $b \cdot 2^n$. We want the smallest integer $n$ such that

$$a \cdot 3^n > b \cdot 2^n$$

Divide both sides by $a \cdot 2^n$ (both positive, so the inequality direction is preserved):

$$\left(\frac{3}{2}\right)^n > \frac{b}{a}$$

Take the logarithm of both sides. Since the base $1.5 > 1$, the direction is preserved again:

$$n > \frac{\ln(b/a)}{\ln 1.5}$$

### Why floor + 1 instead of ceil?

We need the smallest integer **strictly greater** than $x = \frac{\ln(b/a)}{\ln 1.5}$:

- If $x$ is exactly an integer (e.g. Sample 2, where $x = 2$), the answer must be $x + 1 = 3$. Using $\lceil x \rceil$ would give 2, which is wrong.
- If $x$ is not an integer, $\lfloor x \rfloor + 1 = \lceil x \rceil$, so both agree.

Therefore the answer is

$$n = \lfloor x \rfloor + 1$$

### Verification

| Sample | $x$ | $\lfloor x \rfloor + 1$ | Expected |
|:---:|:---:|:---:|:---:|
| `4 7` | about 1.38 | 2 | 2 |
| `4 9` | 2 | 3 | 3 |
| `1 1` | 0 | 1 | 1 |

### The Floating-Point Pitfall

A computer does not guarantee that $x$ comes out as an exact integer. For Sample 2 it might produce `1.9999999999999998`, and then `floor + 1` outputs 2, which is wrong.

The fix is to add a tiny tolerance $\varepsilon$ (I use `1e-9`):

$$n = \left\lfloor \frac{\ln(b/a)}{\ln 1.5} + \varepsilon \right\rfloor + 1$$

$\varepsilon$ must be smaller than the minimum gap between a true non-integer $x$ and the nearest integer. Here $b/a$ takes very few distinct values, so `1e-9` is perfectly safe.

<details>
<summary>C solution (inequality / closed form)</summary>

```c
#include <stdio.h>
#include <math.h>

int main() {
    double a, b;
    scanf("%lf %lf", &a, &b);

    const double eps = 1e-9;
    int years = (int)floor(log(b / a) / log(1.5) + eps) + 1;

    printf("%d\n", years);
    return 0;
}
```

</details>

## Comparing the Two Approaches

| | Simulation | Inequality + log |
|:---|:---|:---|
| Idea | Multiply year by year until Limak is strictly heavier | Solve $\left(\frac{3}{2}\right)^n > \frac{b}{a}$ for $n$ directly |
| Time | $O(\log(b/a))$, at most 6 iterations here | $O(1)$ |
| Space | $O(1)$ | $O(1)$ |
| Precision | Exact (integers only) | Floating-point error, needs $\varepsilon$ |
| Strict ">" | Handled by `while (a <= b)` | Handled by `floor + 1` and $\varepsilon$ |
| Readability | Very easy | Needs the derivation to understand |
| Overflow | Possible if $a, b$ are huge | Not an issue for $n$ itself |
| Best when | Constraints are small | Constraints are huge and you can't loop |

For this problem, both run instantly, and **the simulation is simpler and safer**. The $O(1)$ advantage of the formula is irrelevant when the loop runs at most 6 times.

## Takeaways

The closed-form solution is still worth knowing because:

1. When the constraints are too large to simulate, this kind of derivation is the only way.
2. It can be cross-checked against the simulation.
3. It shows the essence of the problem: the ratio of the two weights is multiplied by $3/2$ each year, and we need to know how many multiplications it takes to exceed $b/a$.