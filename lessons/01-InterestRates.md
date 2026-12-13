# 1. Interest rates

[Back to contents](../README.md)

## Summary

Interest rates measures how quickly money grows or how much it costs to borrow money.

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

### Exercise 1: £700 at 3% nominal

**Question:** £700 is put in a bank account at a 3% nominal rate. (a) Find the balance after 3 years if the interest is compounded annually, monthly, semi-annually and continuously. (b) Find the effective rate in each case. (c) With inflation at 2%, find the inflation-adjusted rate in each case. (d) With semi-annual compounding, how long until the balance reaches £1,000?

**(a) Balance after 3 years**

Annually (n = 1):

$$
700(1.03)^3 = £764.91
$$

Monthly (n = 12):

$$
700\left(1+\frac{0.03}{12}\right)^{36} = £765.84
$$

Semi-annually (n = 2):

$$
700\left(1+\frac{0.03}{2}\right)^{6} = £765.41
$$

Continuously:

$$
700e^{0.03 \times 3} = £765.92
$$


**(b) Effective rates**

The effective rate is the growth over *one year*, so t = 1 and the exponent is n:

$$
r_{eff} = \left(1+\frac{r}{n}\right)^n - 1
$$

- Annually: $1.03 - 1 = 3\%$
- Monthly: $\left(1+\frac{0.03}{12}\right)^{12} - 1 = 3.042\%$
- Semi-annually: $\left(1+\frac{0.03}{2}\right)^{2} - 1 = 3.0225\%$
- Continuously: $e^{0.03} - 1 = 3.045\%$

More frequent compounding gives a higher effective rate.


**(c) Inflation-adjusted rates**

$$
r_{adj} = \frac{r_{eff} - r_{inf}}{1 + r_{inf}}
$$

- Annually: $\frac{0.03 - 0.02}{1.02} = 0.980\%$
- Monthly: $\frac{0.03042 - 0.02}{1.02} = 1.021\%$
- Semi-annually: $\frac{0.030225 - 0.02}{1.02} = 1.002\%$
- Continuously: $\frac{0.03045 - 0.02}{1.02} = 1.025\%$


**(d) Time to reach £1,000**

$$
700\left(1+\frac{0.03}{2}\right)^{2t} = 1000
$$

$$
(1.015)^{2t} = \frac{10}{7}
$$

$$
2t\ln(1.015) = \ln\left(\frac{10}{7}\right)
$$

$$
t = \frac{\ln(10/7)}{2\ln(1.015)} = 11.978 \text{ years}
$$

Interest is only added every 6 months, so the balance first passes £1,000 at the end of year 12.

### Exercise 6: comparing credit cards

**Question:** Company A charges a 23.4% nominal rate compounded daily, company B charges 23.5% compounded monthly, and company C charges 24.2% compounded annually. Which company offers the best deal?

**Solution:** The nominal rates can't be compared directly, because the compounding is different. So I compare the effective annual rates, using the formula

$$
r_{eff} = \left(1+\frac{r}{n}\right)^n - 1
$$

**Company A** (n = 365):

$$
r_{eff} = \left(1+\frac{0.234}{365}\right)^{365} - 1 = 0.2635
$$

So company A's effective rate is 26.35%.

**Company B** (n = 12):

$$
r_{eff} = \left(1+\frac{0.235}{12}\right)^{12} - 1 = 0.2620
$$

So company B's effective rate is 26.20%.

**Company C** (n = 1):

$$
r_{eff} = (1 + 0.242) - 1 = 0.242
$$

So company C's effective rate is 24.2%.

**Conclusion:** Company C has the lowest effective rate, so it is the best deal for a borrower, even though its nominal rate is the highest.


## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx)

**What it does:** It shows how money grows under simple, annual compound and continuous interest, with a chart. It also compares the effective annual rate for different compounding frequencies and checks my formula against Excel's EFFECT function.


**Cells to change:** The four yellow cells on the Model sheet: starting amount, nominal rate, number of years and inflation rate.


**What to look at:** Simple interest grows in a straight line, while compound and continuous curve upwards. The effective rate rises with compounding frequency but levels off at the continuous rate. The real rate is lower than the nominal rate because of inflation.
