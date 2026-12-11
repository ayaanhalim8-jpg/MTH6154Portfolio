# 3. Immunisation

[Back to contents](../README.md)

## Summary

Companies often know they will receive or pay money in the future. These future payments are called assets (money in) and liabilities (money out). The problem is that interest rates can change between now and then, and because interest rates affect the value of money, the company could end up better or worse off. This is called interest rate risk.

Immunisation means arranging assets and liabilities so that interest rate movements have little or no effect on the overall value. It is a form of hedging. For example, an airline that needs fuel in 6 months can lock in today's price with a futures contract, so it is protected against the price rising.

### Measuring the effect of interest rates

The value of a cash flow stream with payments $C_i$ at times $t_i$ is its present value, where each payment is discounted back to today:

$$
V(r) = \sum_{i=1}^{m} C_i \, D(t_i; r)
$$

When interest rates go up, the discount factor goes down, so the present value goes down. For example, payments of £100, £200 and £300 at times 1, 2 and 3 with $r = 5$% have discount factors 0.9524, 0.9070 and 0.8638, so

$$
V(0.05) = 95.24 + 181.40 + 259.14 = 535.78
$$

### Effective duration

To see how sensitive the present value is to interest rates, I look at its derivative. The effective duration is

$$
\gamma = -\frac{V'(r)}{V(r)}
$$

There is a minus sign because the present value falls as rates rise, so without it the duration would be negative. It tells me the approximate percentage change in value for a one unit change in the interest rate. For example, if $V'(r) = -4000$ and $V(r) = 1000$, then $\gamma = 4$.

### Duration (average time)

It is called duration because it asks how far away the money is. Money arriving next year has a small duration and money arriving in 30 years has a large one, and interest rates affect the far-away money more. If $V(r) > 0$, the duration of the cash flow stream is

$$
\tau = \frac{\sum_{i=1}^{m} t_i \, C_i \, D(t_i)}{V(r)}
$$

For the example above,

$$
\tau = \frac{1(95.24) + 2(181.40) + 3(259.14)}{535.78} = \frac{1235.46}{535.78} = 2.31
$$

so if all the payments were squeezed into one, it would happen 2.31 years from now.

If interest is continuously compounded, then $D(t) = e^{-rt}$, so

$$
V(r) = \sum C_i e^{-r t_i}, \qquad V'(r) = -\sum t_i C_i e^{-r t_i}
$$

and the effective duration is exactly the duration:

$$
\gamma = \frac{\sum t_i C_i e^{-r t_i}}{\sum C_i e^{-r t_i}} = \tau
$$

For yearly compounding the two are related by a constant that depends on the interest rate but not on the cash flows, $\gamma = \tau / (1+r)$.

### Convexity

Convexity looks at the second derivative, which tells me how the sensitivity itself changes. If $V(r) > 0$,

$$
C = \frac{V''(r)}{V(r)}
$$

and for continuous compounding

$$
C = \frac{\sum t_i^2 \, C_i \, e^{-r t_i}}{\sum C_i e^{-r t_i}}
$$

### Zero-order immunisation

The simplest approach is to match the present value of the assets with the present value of the liabilities:

$$
V_A(r_0) = V_L(r_0)
$$

This only works at the current interest rate and fails once rates change. For example, I expect £1000 at the end of this year and £1000 at the end of next year, and I must pay £2215 in 3 years, at 7% compounded yearly. The present value of assets is £1808.02 and of liabilities is £1808.10, so they match. But at 8% the assets are worth £1783.27 and the liabilities £1758.34, so I am better off by about £24.93. The reason is that liabilities further in the future are more sensitive to a change in rates, so the match breaks.

### Redington immunisation

Suppose the current rate is $r_0$ and it changes to $r_0 + \epsilon$ for a small $\epsilon$. The combined cash flow (assets minus liabilities) is

$$
V(r_0) = V_A(r_0) - V_L(r_0)
$$

Using a Taylor expansion and $V_A'(r_0) = -\gamma_A V_A(r_0)$, the value of the assets after the change is

$$
V_A(r_0 + \epsilon) \approx V_A(r_0)\left(1 - \gamma_A \epsilon\right)
$$

and the same for the liabilities. If $V_A(r_0) = V_L(r_0) = V$, then

$$
V(r_0 + \epsilon) = V\,(\gamma_L - \gamma_A)\,\epsilon
$$

A cash flow stream is first order immune if two conditions hold:

1. The present values are equal: $V_A(r_0) = V_L(r_0)$.
2. The durations are equal: $\gamma_A = \gamma_L$.

This means the average timing of the asset cash flows matches the average timing of the liability cash flows. In terms of the surplus $V_A - V_L$ plotted against interest rates, first order immunisation makes the slope zero, so a small movement does not change the surplus at first order.

### Second order: convexity

To refine this, I add the next term of the Taylor expansion:

$$
V_A(r_0 + \epsilon) \approx V_A(r_0) + V_A'(r_0)\,\epsilon + \tfrac{1}{2} V_A''(r_0)\,\epsilon^2
$$

Using $V_A'(r_0) = -V_A(r_0)\gamma_A$ and $V_A''(r_0) = V_A(r_0) C_A$,

$$
V_A(r_0 + \epsilon) = V_A(r_0)\left[1 - \gamma_A \epsilon + \tfrac{1}{2} C_A \epsilon^2\right]
$$

and the same for liabilities. Subtracting, with equal present values and equal durations, the first order terms cancel and I am left with

$$
V(r_0 + \epsilon) = V_A(r_0)\cdot\tfrac{1}{2}\,(C_A - C_L)\,\epsilon^2
$$

This is positive for any small change $\epsilon$ in either direction if $C_A > C_L$. So Redington immunisation needs three conditions:

1. $V_A(r_0) = V_L(r_0)$ (present values equal)
2. $\gamma_A = \gamma_L$ (durations equal)
3. $C_A > C_L$ (the assets are more convex than the liabilities)

When all three hold, any small change in interest rates leaves me better off.

### Immunisation in practice (continuous compounding)

An investor has a liability of £20,000 to be paid in 4 years and £18,000 in 6 years, with $r = 8$% continuously compounded. I want to immunise using a 2-year and a 7-year zero-coupon bond, with amounts $P$ and $Q$ invested.

**Step 1: present values equal.** The liabilities are worth

$$
V_L = 20000\,e^{-0.08 \times 4} + 18000\,e^{-0.08 \times 6} = 25{,}661
$$

so the assets must satisfy

$$
P e^{-0.08 \times 2} + Q e^{-0.08 \times 7} = 25{,}661
$$

**Step 2: durations equal.** The duration of the liabilities is

$$
\tau_L = \frac{4(20000\,e^{-0.32}) + 6(18000\,e^{-0.48})}{25661} = 4.87
$$

and I need

$$
\frac{2 P e^{-0.16} + 7 Q e^{-0.56}}{25661} = 4.87
$$

which gives $2Pe^{-0.16} + 7Qe^{-0.56} = 124{,}920.5$. Writing $x = P e^{-0.16}$ and $y = Q e^{-0.56}$, I solve the two simultaneous equations

$$
x + y = 25661, \qquad 2x + 7y = 124920.5
$$

to get $x \approx 10{,}941$ and $y \approx 14{,}720$, so $P \approx 12{,}840$ and $Q \approx 25{,}769$.

**Step 3: convexity.** $C_A = 29.81$ and $C_L = 24.68$, so $C_A > C_L$ and Redington immunisation is achieved.

### Immunisation with yearly compounding

When interest is compounded yearly, $V(r) = \sum C_i (1+r)^{-t_i}$, so

$$
V'(r) = -\sum \frac{t_i C_i}{(1+r)^{t_i+1}}, \qquad V''(r) = \sum \frac{t_i (t_i + 1) C_i}{(1+r)^{t_i+2}}
$$

For example, a fund must pay £50,000 at the end of year 6 and year 8, with $r = 7$%, and I use a 5-year bond $P$ and a 10-year bond $Q$. The liabilities are worth $V_L = 62{,}417.56$ and have duration $\tau_L = 6.932$. Matching present value and duration gives two simultaneous equations, which solve to $P = 53{,}709.12$ and $Q = 47{,}454.97$. The convexities are $C_A = 53.21$ and $C_L = 48.90$, so $C_A > C_L$ and the portfolio is Redington immunised.
## My example

## Solved exercises

### Exercise 3.x

## Spreadsheet

[03-Immunisation.xlsx](../spreadsheets/03-Immunisation.xlsx)
