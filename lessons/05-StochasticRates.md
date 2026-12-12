# 5. Stochastic interest rates

[Back to contents](../README.md)

## Summary

**Stochastic interest rates.** "Stochastic" means random. So far the interest rate has been a fixed number, such as 5%. In real life rates change (the Bank of England base rate might be 4% today and 5% next year), so in this chapter the rate is a random variable $R$ with a probability distribution. I can then only talk about the *mean* and *variance* of what an investment grows to, not a single value.

### 4.1 One random rate for the whole investment

Here $R$ is random, but once it is chosen it stays fixed for the whole investment. A deposit $P$ grows to

$$P(1+R)^n$$

If $R$ takes values $r_i$ with probabilities $p_i$, then

$$E\big[(1+R)^n\big] = \sum_i p_i (1+r_i)^n$$

$$\mathrm{Var}\big[(1+R)^n\big] = E\big[(1+R)^{2n}\big] - \Big(E\big[(1+R)^n\big]\Big)^2$$

To get the mean and standard deviation of the money, multiply by $P$ (the standard deviation is multiplied by $P$, the variance by $P^2$).

The time for a deposit to double solves $P(1+R)^T = 2P$, so

$$T = \frac{\ln 2}{\ln(1+R)}$$

$T$ is also random, and its expected value is

$$E(T) = \ln 2 \cdot E\left[\frac{1}{\ln(1+R)}\right]$$

This is not the same as $\ln 2 / \ln(1+E(R))$, because $1/\ln(1+R)$ is not a straight-line function of $R$.

### 4.2 Varying interest rates (a new random rate each year)

Now each year has its own rate $R_0, R_1, \dots, R_{n-1}$. In this module they are independent. The growth factor after $n$ years is

$$S_n = (1+R_0)(1+R_1)\cdots(1+R_{n-1}) = \prod_{i=0}^{n-1}(1+R_i)$$

and a deposit $P$ grows to $P S_n$.

**Mean.** Because the rates are independent, the expected value of the product is the product of the expected values:

$$E(P S_n) = P\prod_{i=0}^{n-1}\big(1+E(R_i)\big)$$

**Variance.** Using $E(R_i^2) = \mathrm{Var}(R_i) + [E(R_i)]^2$, we get $E\big[(1+R_i)^2\big] = (1+E(R_i))^2 + \mathrm{Var}(R_i)$, so

$$\mathrm{Var}(P S_n) = P^2\left[\prod_{i=0}^{n-1}\Big((1+E(R_i))^2 + \mathrm{Var}(R_i)\Big) - \prod_{i=0}^{n-1}\big(1+E(R_i)\big)^2\right]$$

**Special case.** If every rate has the same mean $\mu$ and variance $\sigma^2$:

$$E(P S_n) = P(1+\mu)^n$$

$$\mathrm{Var}(P S_n) = P^2\left[\big((1+\mu)^2+\sigma^2\big)^n - (1+\mu)^{2n}\right]$$

### 4.2.2 Regular deposits

If I pay in $P_{n-1}$ at the start of each year, the old money keeps growing while new money is added. With $A_n$ the amount in the account at time $n$ and $A_0 = 0$:

$$A_n = (A_{n-1} + P_{n-1})(1+R_{n-1})$$

Taking expected values (the new rate is independent of the past):

$$E(A_n) = \big(E(A_{n-1}) + P_{n-1}\big)\big(1+E(R_{n-1})\big)$$

When every deposit is $P$ and every rate has mean $\mu$, I can repeat this step to find $E(A_1), E(A_2), \dots$ one at a time:

$$E(A_n) = \big(E(A_{n-1}) + P\big)(1+\mu)$$

Adding up the repeated steps gives the closed form

$$E(A_n) = P(1+\mu)\,\frac{(1+\mu)^n - 1}{\mu}$$

### 4.3 Log-normally distributed rates

With many possible rate values the exact distribution of $S_n$ is hard to find, but a log-normal distribution multiplies nicely. $Y$ is log-normal with parameters $\mu$ and $\sigma^2$ if $\ln Y \sim N(\mu,\sigma^2)$. This means $Y$ is always positive, which suits a growth factor.

**Theorem 4.8.** If $1+R_i$ are independent log-normal with parameters $\mu$ and $\sigma^2$, then

$$S_n = \prod_{i=0}^{n-1}(1+R_i) \sim \text{log-normal}(n\mu,\ n\sigma^2)$$

This works because $\ln S_n$ is a sum of $n$ independent normal variables. So

$$P(S_n \le x) = \Phi\left(\frac{\ln x - n\mu}{\sqrt{n}\,\sigma}\right)$$

where $\Phi$ is the standard normal cumulative distribution function (read from a table). Here $\mu$ and $\sigma$ describe $\ln(1+R_i)$, not $R_i$ itself.

**How I use it.**
- *Probability that the investment ends above a value $a$:* the deposit is $P S_n$, so I need

  $P(S_n > a/P) = 1 - \Phi\left(\dfrac{\ln(a/P) - n\mu}{\sqrt{n}\,\sigma}\right)$.

- *Quartiles:* to find the value

  $u$ with $P(P S_n \le u) = q$, I solve $\Phi^{-1}(q) = \dfrac{\ln(u/P) - n\mu}{\sqrt{n}\,\sigma}$ for $u$.


  Using $q = 0.25$ and $q = 0.75$ gives the lower and upper quartile, and the middle 50% of outcomes lies between them.

## My example

I have £6,000 to put away for 4 years, and I am comparing four ways the interest could behave. In every part the rates are random, so I find the mean and the spread (standard deviation) of what the money grows to.

### Part 1: one random rate for all 4 years (Section 4.1)

A bank sets the rate of my 4-year bond on the day I open it, and it then stays fixed. The rate $R$ is:

| Rate $R$ | 0.02 | 0.04 | 0.07 |
|---|---|---|---|
| Probability | 0.3 | 0.5 | 0.2 |

**Step 1: find the growth factor $(1+R)^4$ for each rate.**

$$1.02^4 = 1.082432 \qquad 1.04^4 = 1.169859 \qquad 1.07^4 = 1.310796$$

**Step 2: find the mean of $(1+R)^4$.**

$$E\big[(1+R)^4\big] = 0.3(1.082432) + 0.5(1.169859) + 0.2(1.310796) = 1.171818$$

**Step 3: find the variance, using $\mathrm{Var} = E[X^2] - (E[X])^2$.** The squares are $(1+R)^8$, which are $1.02^8 = 1.171659$, $1.04^8 = 1.368569$ and $1.07^8 = 1.718186$.

$$E\big[(1+R)^8\big] = 0.3(1.171659) + 0.5(1.368569) + 0.2(1.718186) = 1.379420$$

$$\mathrm{Var}\big[(1+R)^4\big] = 1.379420 - (1.171818)^2 = 0.006262$$

The standard deviation is $\sqrt{0.006262} = 0.0791$.

**Step 4: multiply by $P = 6000$.**

$$\text{mean} = 6000 \times 1.171818 = £7{,}030.91 \qquad \text{standard deviation} = 6000 \times 0.0791 = £474.79$$

### Part 2: a new random rate every year (Section 4.2.1)

Now the account re-sets its rate each year. Each year's rate has the same distribution as in Part 1, and the years are independent.

**Step 1: find the mean $\mu$ of one year's rate.**

$$\mu = 0.3(0.02) + 0.5(0.04) + 0.2(0.07) = 0.04$$

**Step 2: find the variance $\sigma^2$ of one year's rate, using $E(R^2) - \mu^2$.**

$$E(R^2) = 0.3(0.02)^2 + 0.5(0.04)^2 + 0.2(0.07)^2 = 0.0019$$

$$\sigma^2 = 0.0019 - (0.04)^2 = 0.0003$$

**Step 3: apply the formulas for the same mean and variance each year, with $n = 4$.**

$$E(P S_n) = P(1+\mu)^n = 6000(1.04)^4 = £7{,}019.15$$

$$\mathrm{Var}(P S_n) = P^2\left[\big((1+\mu)^2 + \sigma^2\big)^n - (1+\mu)^{2n}\right]$$

$$= 6000^2\left[(1.0816 + 0.0003)^4 - 1.04^8\right] = 36{,}000{,}000\,(1.370088 - 1.368569) \approx 54{,}685$$

The standard deviation is $\sqrt{54{,}685} = £233.85$.

**Comparing Parts 1 and 2.** The mean is about the same (£7,031 against £7,019). The spread is about half (£475 against £234). When the rate changes every year, good and bad years cancel out, whereas in Part 1 one bad draw affects all 4 years.

### Part 3: adding £300 at the start of each year (Section 4.2.2)

I now pay £300 into an account at the start of each year, with the same mean rate $\mu = 0.04$ each year. With $A_0 = 0$, the expected balance follows $E(A_n) = (E(A_{n-1}) + 300)(1.04)$.

| Year $n$ | Calculation | $E(A_n)$ |
|---|---|---|
| 1 | $(0 + 300)(1.04)$ | £312.00 |
| 2 | $(312 + 300)(1.04)$ | £636.48 |
| 3 | $(636.48 + 300)(1.04)$ | £973.94 |
| 4 | $(973.94 + 300)(1.04)$ | £1,324.90 |

**Check with the closed form:**

$$E(A_4) = 300(1.04)\,\frac{1.04^4 - 1}{0.04} = £1{,}324.90$$

### Part 4: log-normal rates (Section 4.3)

Finally I assume the yearly factors $1+R_i$ are independent and log-normal, where $\ln(1+R_i)$ has mean $\mu = 0.04$ and standard deviation $\sigma = 0.02$. I invest £6,000 for $n = 4$ years.

**Step 1: find the distribution of $S_4$.** By Theorem 4.8 it is log-normal with parameters

$$n\mu = 4(0.04) = 0.16 \qquad n\sigma^2 = 4(0.02)^2 = 0.0016$$

so $\sqrt{n}\,\sigma = 2(0.02) = 0.04$.

**Step 2: find the probability that the money ends above £7,200.** This means $S_4 > 7200/6000 = 1.2$.

$$P(S_4 > 1.2) = 1 - \Phi\left(\frac{\ln 1.2 - 0.16}{0.04}\right) = 1 - \Phi\left(\frac{0.18232 - 0.16}{0.04}\right) = 1 - \Phi(0.56)$$

From the normal table, $\Phi(0.56) = 0.7123$, so the probability is $1 - 0.7123 = 0.2877$, which is about 29%.

**Step 3: find the lower and upper quartiles.** For $q = 0.25$ and $q = 0.75$ the table values are $\Phi^{-1}(q) = -0.67$ and $+0.67$. Solving $\Phi^{-1}(q) = \dfrac{\ln(u/6000) - 0.16}{0.04}$ for $u$ gives $u = 6000\exp(0.16 + 0.04\,\Phi^{-1}(q))$:

$$u_{\text{lower}} = 6000\,e^{0.16 - 0.0268} = £6{,}854.87 \qquad u_{\text{upper}} = 6000\,e^{0.16 + 0.0268} = £7{,}232.32$$

**Conclusion.** Half of the outcomes end between about £6,855 and £7,232, and there is roughly a 29% chance of finishing above £7,200.

## Solved exercises

### Exercise 5.x

## Spreadsheet

[05-StochasticRates.xlsx](../spreadsheets/05-StochasticRates.xlsx)
