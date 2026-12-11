# 2. Present value

[Back to contents](../README.md)

## Summary

This lesson is about inflation, present value and rates of return. The main idea is that money today is worth more than the same money later, so to compare cash flows I convert everything into its value today.

### Inflation

Inflation is the rise in prices over time, so the purchasing power of money falls. It is measured with an index such as the RPI (retail price index). I write $r_{inf}$ for the annual inflation rate.

If I put $P$ in the bank at interest rate $r$ for one year, I get $P(1+r)$ back, but prices have risen too, so what I can actually buy is

$$
\frac{P(1+r)}{1+r_{inf}}
$$

The inflation-adjusted (real) rate is the growth in purchasing power:

$$
r_d = \frac{r - r_{inf}}{1 + r_{inf}}
$$

For example, an interest rate of 5% with inflation of 3% gives a real rate of 1.94%. If interest is compounded, I use the effective rate $r_{eff}$ in the formula. With 5% compounded monthly and 3% inflation, the real rate is 2.05%.

### Present value

A cash flow stream is a list of payments and when each one arrives, for example $(\alpha_1, \alpha_2, \alpha_3) = (£2000, £2000, £2000)$ for three months of salary. Two streams can't be compared by their totals alone. Receiving £1000 today beats receiving £1000 in a year, because today's money can earn interest.

The present value (PV) of a future payment is what it is worth today. If I receive $V$ in $t$ years and the interest rate is $r$:

$$
PV = \frac{V}{(1+r)^t}
$$

So £110 in one year at 10% is worth £100 today. If interest is compounded $n$ times a year, the formula becomes

$$
PV = \frac{V}{\left(1+\frac{r}{n}\right)^{nt}}
$$

For a stream $\alpha = (\alpha_1, \dots, \alpha_n)$ paid at the end of years $1, \dots, n$, I add up the present value of every payment:

$$
PV(\alpha) = \sum_{i=1}^{n} \frac{\alpha_i}{(1+r)^i}
$$

This is how I compare options. With three job offers paying different salaries each year, the best job at an interest rate of 10% (job A) is not the best at 20% (job B). The ranking depends on the interest rate.

### Perpetuities

A perpetuity is a stream of payments that lasts forever, like $(\alpha, \alpha, \alpha, \dots)$. Even with infinitely many payments, the present value is finite, because each payment is discounted more than the last. This uses the geometric series. For $x \neq 1$:

$$
\sum_{i=a}^{b} x^i = \frac{x^a - x^{b+1}}{1 - x}
$$

and when $|x| < 1$ the infinite sum is

$$
\sum_{i=a}^{\infty} x^i = \frac{x^a}{1 - x}
$$

Using $x = \frac{1}{1+r}$, the present value of a perpetuity paying $\alpha$ each year is

$$
PV(\alpha) = \alpha \sum_{i=1}^{\infty} \frac{1}{(1+r)^i} = \frac{\alpha}{r}
$$

### Discount factors

The discount factor $D(t)$ is the value today of £1 paid at time $t$. It depends on how interest is paid:

- Annual compounding at rate $r$: $D(t) = \frac{1}{(1+r)^t}$
- Using the effective rate: $D(t) = \frac{1}{(1+r_{eff})^t}$
- Compounded $n$ times a year: $D(t) = \frac{1}{\left(1+\frac{r}{n}\right)^{nt}}$
- Continuous compounding: $D(t) = e^{-rt}$
- Variable rate with yield curve $\bar{r}(t)$: $D(t) = e^{-\bar{r}(t)\,t}$

At 10%, £1 in two years is worth $D(2) = \frac{1}{1.1^2} = 0.82644$ today. With discount factors, the present value of a stream is

$$
PV = \sum_{i=1}^{n} D(t_i)\,\alpha_i
$$

### Matching assets and liabilities

In real life the present value of what I save must equal the present value of what I will need to pay out. In my notes, Alex saves for 20 years (240 months) and then withdraws £1000 a month for 30 years (360 months). With a nominal rate of 6%, the monthly rate is 0.5% and I let $\beta = \frac{1}{1.005}$. If Alex deposits $\alpha$ each month, both the deposits and the withdrawals are geometric series:

$$
PV(\text{deposits}) = \alpha\,\frac{1-\beta^{240}}{1-\beta}, \qquad PV(\text{withdrawals}) = 1000\,\beta^{240}\,\frac{1-\beta^{360}}{1-\beta}
$$

Setting them equal and solving gives

$$
\alpha = 1000\,\beta^{240}\,\frac{1-\beta^{360}}{1-\beta^{240}} \approx £361
$$

so Alex needs to save about £361 every month.

### Rates of return

If I invest $P$ and it grows to $P_{final}$:

- the return is $P_{final}$,
- the profit is $P_{final} - P$,
- the rate of return is

$$
R = \frac{P_{final} - P}{P}
$$

For example, £100 growing to £120 is a rate of return of 20%.

The annualised rate of return says how much I made per year. The simple version divides by the number of years $t$:

$$
r = \frac{R}{t}
$$

so 20% over 2 years is 10% a year. This ignores compounding. The proper version asks what constant annual rate would give the same final value, which means solving $P(1+r)^t = P_{final}$:

$$
r = \left(\frac{P_{final}}{P}\right)^{1/t} - 1
$$

For example, shares bought for £1500 and worth £1750 two years later have an equivalent annual rate of 8.01%.

### Internal rate of return (IRR)

The IRR is the annual interest rate that makes the present value of all the money received equal to the present value of all the money paid out. If I invest $P$ and receive payments $\alpha_i$ at times $t_i$, the IRR is the $r$ that solves

$$
P = \sum_{i=1}^{n} \frac{\alpha_i}{(1+r)^{t_i}}
$$

Equivalently, I look for the rate where the net present value is zero:

$$
f(r) = -P + \sum_{i=1}^{n} \frac{\alpha_i}{(1+r)^{t_i}} = 0
$$

With two payments this becomes a quadratic in $(1+r)$. For example, shares bought for £1000, paying dividends of £10 and £20 and sold two years later for £1050, have an IRR of 3.94%. If the dividends are taxed at 10% and the profit on the share price at 18%, the IRR falls to about 3.4%. With more payments, the rate has to be found numerically, for example with Excel.

## My example

## My example

**Situation:** I want to take a career break in 5 years' time. I plan to save the same amount every month for 5 years, starting today, and then withdraw £500 at the end of each month for the following 10 years. The bank pays a nominal rate of 4.8% compounded monthly. How much do I need to save each month?

**Step 1: Monthly rate and discount factor.** The monthly rate is 4.8% divided by 12, which is 0.4% or 0.004. The monthly discount factor is

$$
\beta = \frac{1}{1.004} = 0.996016
$$

**Step 2: Present value of my deposits.** I deposit $\alpha$ every month for 60 months, with the first deposit today. Each deposit is discounted back to today, which gives a geometric series:

$$
PV(\text{deposits}) = \alpha + \alpha\beta + \alpha\beta^2 + \dots + \alpha\beta^{59} = \alpha\,\frac{1-\beta^{60}}{1-\beta}
$$

**Step 3: Present value of my withdrawals.** The first withdrawal is 60 months from now, and there are 120 of them, so the first is discounted by $\beta^{60}$:

$$
PV(\text{withdrawals}) = 500\beta^{60} + 500\beta^{61} + \dots + 500\beta^{179} = 500\,\beta^{60}\,\frac{1-\beta^{120}}{1-\beta}
$$

**Step 4: Assets must equal liabilities.** What I save must be worth the same today as what I will withdraw, so I set the two present values equal:

$$
\alpha\,\frac{1-\beta^{60}}{1-\beta} = 500\,\beta^{60}\,\frac{1-\beta^{120}}{1-\beta}
$$

The factor $1-\beta$ cancels, so

$$
\alpha = 500\,\beta^{60}\,\frac{1-\beta^{120}}{1-\beta^{60}}
$$

**Step 5: Numbers.** Using $\beta^{60} = 0.787005$ and $\beta^{120} = 0.619376$:

$$
\alpha = 500 \times 0.787005 \times \frac{1-0.619376}{1-0.787005} = 500 \times 0.787005 \times \frac{0.380624}{0.212995} \approx 703.19
$$

**Answer:** I need to save about £703.19 every month.

**Checks.**

- The withdrawals have a present value of about £37,593.87. My deposits give $703.19 \times 53.4619 = 37{,}593.9$, which matches.
- I pay in $703.19 \times 60 = £42{,}191.40$ and take out $500 \times 120 = £60{,}000$, so the interest earns me about £17,808.
- At the start of my break I need a pot of $500 \times \frac{1-\beta^{120}}{1-\beta} = £47{,}768.30$ to fund all 120 withdrawals.
- The monthly rate of 0.4% is the rate at which the present value of my deposits minus the present value of my withdrawals is zero, so it is the IRR of the whole stream of deposits and withdrawals.

## Solved exercises

### Exercise 2.x

## Spreadsheet

[02-PresentValue.xlsx](../spreadsheets/02-PresentValue.xlsx)
