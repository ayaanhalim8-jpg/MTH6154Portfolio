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

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
