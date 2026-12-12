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

## Solved exercises

### Exercise 5.x

## Spreadsheet

[05-StochasticRates.xlsx](../spreadsheets/05-StochasticRates.xlsx)
