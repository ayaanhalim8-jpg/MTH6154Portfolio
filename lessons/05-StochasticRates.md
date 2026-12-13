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

I have £6,000 to put away for 4 years, and I am comparing two ways the interest could behave. In both cases the rate is random, so I find the mean and the spread (standard deviation) of what the money grows to.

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

$$= 6000^2 \left[(1.0816 + 0.0003)^4 - 1.04^8\right] = 36{,}000{,}000 \times (1.370088 - 1.368569) \approx 54{,}685$$

The standard deviation is $\sqrt{54{,}685} = £233.85$.

### Conclusion

The mean is about the same in both cases (£7,031 against £7,019), but the spread is about half (£475 against £234). When the rate changes every year, good and bad years cancel out. In Part 1 a single bad draw affects all 4 years.

## Solved exercises

### Exercise 2 : expected rate against expected growth

**Question.** A deposit earns a continuously compounded rate $R$ for one year, so it grows by a factor $\exp(R)$. The rate is random:

| Rate $R$ | 0.03 | 0.035 |
|---|---|---|
| Probability | 0.3 | 0.7 |

(a) Find $E(R)$. (b) Find $\exp(E(R))$. (c) Find $E(\exp(R))$. (d) Should $E(\exp(R))$ equal $\exp(E(R))$?

**(a) The expected rate.** Multiply each rate by its probability and add:

$$E(R) = 0.3(0.03) + 0.7(0.035) = 0.0335$$

**(b) The growth factor from the average rate.** Put the expected rate into the exponential:

$$\exp(E(R)) = e^{0.0335} = 1.034067$$

**(c) The average growth factor.** First find the growth factor for each possible rate, then average them:

$$e^{0.03} = 1.030455 \qquad e^{0.035} = 1.035620$$

$$E(\exp(R)) = 0.3(1.030455) + 0.7(1.035620) = 1.034070$$

**(d) Should they be equal?** No. The two numbers are very close (1.034067 against 1.034070), but they are not the same. The exponential function is curved, not a straight line, so "average first, then apply the function" gives a different answer from "apply the function, then average". For $\exp$, averaging after the function is the larger of the two. The gap is tiny here because the two rates are very close together. It would be bigger if the rates were more spread out. This is the same reason $E(T)$ in my notes' doubling-time example was not equal to $\ln 2 / \ln(1+E(R))$.

### Exercise 6 : a 10-year deposit with log-normal rates

**Question.** I deposit £100 for 10 years. The annual rates $R_1, \dots, R_{10}$ are independent, and each is a continuously compounded rate with $R_i \sim N(0.057, 0.0008)$ (the second number is the variance). So the money grows by a factor $e^{R_i}$ in year $i$.

(b) Find the mean of the accumulated value after 10 years and say where independence is used. (c) Find the probability that the value ends above 110% of its mean. (d), (e) Repeat (b) and (c) when $1+R_i$ is log-normal with parameters 0.057 and 0.0008 instead.

**(b) The mean.** The accumulated value is a product of the yearly growth factors, which turns into the exponential of a sum:

$$A_{10} = 100\prod_{i=1}^{10} e^{R_i} = 100\, e^{W}, \qquad W = R_1 + \cdots + R_{10}$$

The $R_i$ are independent normals, so $W$ is also normal. Its mean is the sum of the means and its variance is the sum of the variances:

$$W \sim N(10 \times 0.057,\ 10 \times 0.0008) = N(0.57,\ 0.008)$$

**This is where independence is used.** Variances only add when the variables are independent. So $A_{10} = 100 e^{W}$ is log-normal with parameters 0.57 and 0.008. Using $E(\text{log-normal}(\mu, \sigma^2)) = e^{\mu + \sigma^2/2}$:

$$E(A_{10}) = 100\, e^{0.57 + 0.008/2} = 100\, e^{0.574} = £177.54$$

**(c) The probability of ending above 110% of the mean.** I want $P(A_{10} > 1.1\, E(A_{10}))$.

$$P\big(100 e^{W} > 1.1 \times 100 e^{0.574}\big) = P\big(W > 0.574 + \ln 1.1\big) = P(W > 0.66931)$$

The standard deviation of $W$ is $\sqrt{0.008} = 0.08944$. Standardise to a standard normal $Z$:

$$P\left(Z > \frac{0.66931 - 0.57}{0.08944}\right) = P(Z > 1.1103) = 1 - \Phi(1.1103) = 0.1334$$

So there is about a 13.3% chance of finishing more than 10% above the expected value.

**(d) and (e) Log-normal effective rates.** Now the yearly growth factors $1+R_i$ are independent log-normal with parameters 0.057 and 0.0008. The product of independent log-normals is log-normal with the parameters added, so

$$\prod_{i=1}^{10}(1+R_i) \sim \text{log-normal}(0.57,\ 0.008)$$

This is exactly the same distribution as in part (b). Independence is used again, to add the parameters. So $E(A_{10}) = £177.54$ and the probability in (e) is again about 13.3%.

**Conclusion.** Modelling the continuously compounded rate as normal and modelling the effective growth factor as log-normal lead to the same distribution of the final amount.

## Spreadsheet

[05-StochasticRates.xlsx](../spreadsheets/05-StochasticRates.xlsx)

**What it does:** It simulates the value of an investment when the yearly interest rate is random. Each year's rate is a random number between a lowest and a highest rate, made with RAND(), and the Trials sheet runs 200 simulated investments. The Simulation sheet gives the average and spread of the final values, compares them with the formulas from the lesson, and shows a histogram.

**Cells to change:** The yellow cells on the Simulation sheet: the amount invested, the number of years, and the lowest and highest possible yearly rate.

**What to look at:** The simulated mean and standard deviation are close to the theory values, but not exactly equal because the simulation is random. Press F9 to run a new simulation and the results and histogram change a little, while the theory stays the same. If I make the gap between the lowest and highest rate bigger, the standard deviation and the histogram get wider.
