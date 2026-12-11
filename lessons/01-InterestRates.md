# 1. Interest rates

[Back to contents](../README.md)

## Summary

Interest rates measure how quickly money grows or how much it costs to borrow money.

If money is invested at an interest rate r for one year, an initial amount P grows to:

$$
P(1+r)
$$

Interest can be compounded more than once per year. If interest is compounded m times per year, the accumulated value after t years is:

$$
P\left(1+\frac{r}{m}\right)^{mt}
$$

The effective interest rate measures the true annual growth rate after allowing for compounding.

As the number of compounding periods becomes very large, the formula approaches continuous compounding:

$$
Pe^{rt}
$$

The module then introduced variable interest rates, where the rate changes over time and is written as r(t).

The average interest rate over a period is called the yield curve.

Finally, inflation reduces purchasing power. To account for inflation we calculate the inflation-adjusted rate:

$$
r_{adj}=\frac{r_{eff}-r_{inf}}{1+r_{inf}}
$$

This gives the real growth in purchasing power rather than just the growth in money.

## My example

**Situation:** I have £2,500 to save for 4 years. Bank X offers 4.8% nominal, compounded monthly. Bank Y offers 4.9% nominal, compounded annually. Which gives me more money?

**Step 1: Balance with Bank X.**

Interest is compounded m = 12 times a year, so I use the compound interest formula.

$$
2500\left(1+\frac{0.048}{12}\right)^{12 \times 4} = 2500(1.004)^{48}
$$

$$
= £3{,}028.01
$$

**Step 2: Balance with Bank Y.**

Compounded once a year (m = 1).

$$
2500(1+0.049)^{4}
$$

$$
= £3{,}027.21
$$

**Step 3: Effective rates.**

$$
r_{eff} = \left(1+\frac{r}{m}\right)^m - 1
$$

Bank X: $(1.004)^{12} - 1 = 0.04907$, so 4.907%.

Bank Y: $1.049 - 1 = 0.049$, so 4.9%.

**Conclusion:** Bank X is slightly better. Its nominal rate is lower, but monthly compounding makes its effective rate higher (4.907% vs 4.9%), which gives about 80p more over 4 years.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
