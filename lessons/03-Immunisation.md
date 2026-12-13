# 3. Immunisation

[Back to contents](../README.md)


## Summary

Companies often know they will receive or pay money in the future. These future payments are called assets (money in) and liabilities (money out). The problem is that interest rates can change between now and then, and because interest rates affect the value of money, the company could end up better or worse off. This is called interest rate risk.

Immunisation means arranging assets and liabilities so that interest rate movements have little or no effect on the overall value. It is a form of hedging. For example, an airline that needs fuel in 6 months can lock in today's price with a futures contract, so it is protected against the price rising.
<img width="922" height="464" alt="image" src="https://github.com/user-attachments/assets/49ddfeb9-175d-44df-8148-88a6349eb1d1" />

### Measuring the effect of interest rates

The value of a cash flow stream with payments $C_i$ at times $t_i$ is its present value, where each payment is discounted back to today:

$$
V(r) = \sum_{i=1}^{m} C_i \, D(t_i; r)
$$

When interest rates go up, the discount factor goes down, so the present value goes down. 

For example, payments of £100, £200 and £300 at times 1, 2 and 3 with $r = 5$% have discount factors 0.9524, 0.9070 and 0.8638, so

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

This only works at the current interest rate and fails once rates change. 

For example, I expect £1000 at the end of this year and £1000 at the end of next year, and I must pay £2215 in 3 years, at 7% compounded yearly. 
The present value of assets is £1808.02 and of liabilities is £1808.10, so they match. 
But at 8% the assets are worth £1783.27 and the liabilities £1758.34, so I am better off by about £24.93. The reason is that liabilities further in the future are more sensitive to a change in rates, so the match breaks.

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

## My Examples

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

## Solved exercises

### Exercise 3: pension fund (first-order and Redington immunisation)

**Question:** A pension fund has liabilities of £20 million due in 10 years and £40 million due in 15 years. Its assets are £$P$ million of 25-year zero-coupon bonds (an asset that pays £$P$ million in 25 years) and £$Q$ million in the bank. The interest rate is 7% continuously compounded.

(a) Find $P$ and $Q$ so that the fund is first-order immunised.
(b) Decide whether Redington immunisation is also achieved.
(c) Explain why first-order immunisation would be impossible with 5-year zero-coupon bonds instead.

**(a) First-order immunisation**

With continuous compounding the discount factor for one year is $\beta = e^{-0.07}$. First-order immunisation needs two conditions: equal present values and equal durations.

*Step 1: liabilities.* Their present value is

$$
PV_L = 20\beta^{10} + 40\beta^{15} = 9.932 + 13.998 = 23.93 \text{ million}
$$

and their duration is the average payment time, weighted by present value:

$$
\tau_L = \frac{10 \times 20\beta^{10} + 15 \times 40\beta^{15}}{PV_L} = \frac{309.28}{23.93} = 12.92 \text{ years}
$$

*Step 2: assets.* The bank money $Q$ is paid back immediately, so its time is 0. The bond pays $P$ at time 25, so

$$
PV_A = Q + P\beta^{25}, \qquad \tau_A = \frac{0 \times Q + 25 P\beta^{25}}{PV_A}
$$

*Step 3: match durations.* Setting $\tau_A = \tau_L$ and $PV_A = PV_L$, the top of the duration formula must equal $\tau_L \times PV_L$:

$$
25 P\beta^{25} = \tau_L \times PV_L = 309.28
$$

$$
P\beta^{25} = 12.37 \quad\Rightarrow\quad P = \frac{12.37}{\beta^{25}} = 71.19 \text{ million}
$$

*Step 4: match present values.*


$$
Q = PV_L - P\beta^{25} = 23.93 - 12.37 = 11.56 \text{ million}
$$


**Answer (a):** $P \approx$ £71.2 million of 25-year bonds and $Q \approx$ £11.6 million in the bank.

**(b) Redington immunisation**

The third condition is that the convexity of the assets is bigger than the convexity of the liabilities. For continuous compounding the convexity is $\frac{\sum t_i^2 C_i e^{-r t_i}}{\sum C_i e^{-r t_i}}$, so

$$
C_A = \frac{25^2 \, P\beta^{25}}{PV_A} = \frac{625 \times 12.37}{23.93} = 323.1
$$

$$
C_L = \frac{10^2 \times 20\beta^{10} + 15^2 \times 40\beta^{15}}{PV_L} = \frac{993.2 + 3149.4}{23.93} = 173.1
$$

The ratio is

$$
\frac{C_A}{C_L} = 1.87 > 1
$$

**Answer (b):** All three conditions hold, so Redington immunisation is achieved. Small changes in the interest rate in either direction will not leave the fund worse off.

**(c) Why 5-year bonds would not work**

The bank deposit has duration 0 and a 5-year bond has duration 5, so the duration of the assets can be at most 5 years. The liabilities have duration at least 10 years, because the first payment is in year 10. The durations can never be matched, so first-order immunisation is impossible.

### Exercise 6: when Redington immunisation fails

**Question:** An investor has a liability of £20,000 to be paid in 3.5 years and another of £18,000 in 6 years. The interest rate is 10% compounded annually. Show that Redington immunisation cannot be achieved using 4-year and 7-year zero-coupon bonds.

**Solution:** I build the portfolio that satisfies the first two conditions, then check the third. Let $\beta = \frac{1}{1.10}$, and let $P$ and $Q$ be the amounts paid by the 4-year and 7-year bonds.

*Step 1: present value of the liabilities.*

$$
PV_L = 20000\beta^{3.5} + 18000\beta^{6} = 14{,}327 + 10{,}161 = 24{,}488
$$

*Step 2: match present values.* The assets are worth $P\beta^4 + Q\beta^7$, so

$$
P\beta^4 + Q\beta^7 = 24{,}488
$$

*Step 3: match durations.* The weighted times of the liabilities are

$$
3.5 \times 20000\beta^{3.5} + 6 \times 18000\beta^{6} = 111{,}108
$$

so for the assets

$$
4P\beta^4 + 7Q\beta^7 = 111{,}108
$$

(The effective duration is the duration divided by $1+r$ for yearly compounding, and $r$ is the same for both, so matching durations is the same as matching effective durations.)

*Step 4: solve the two equations.* Substituting $x = P\beta^4$ and $y = Q\beta^7$ gives $x + y = 24{,}488$ and $4x + 7y = 111{,}108$. This gives $x = 20{,}102$ and $y = 4{,}386$, so


$$
P = \frac{x}{\beta^4} \approx 29{,}431, \qquad Q = \frac{y}{\beta^7} \approx 8{,}547
$$


*Step 5: check the convexity.* For yearly compounding,

$V''(r) = \sum \frac{t_i (t_i+1) C_i}{(1+r)^{t_i+2}}$, so


$$
C_A = \frac{4 \times 5 \times P\beta^{6} + 7 \times 8 \times Q\beta^{9}}{PV_L} = \frac{332{,}259}{24{,}488} = 21.9
$$


$$
C_L = \frac{3.5 \times 4.5 \times 20000\beta^{5.5} + 6 \times 7 \times 18000\beta^{8}}{PV_L} = \frac{539{,}168}{24{,}488} = 22.0
$$

**Answer:** The only portfolio of 4-year and 7-year bonds that matches present value and duration has $C_A = 21.9 < C_L = 22.0$. The third condition fails, so Redington immunisation is **not** achieved. The assets are slightly less convex than the liabilities, so for some changes in interest rates the fund could lose value.

## Spreadsheet

[03-Immunisation.xlsx](../spreadsheets/03-Immunisation.xlsx)

**What it does:** It measures the present value, duration, effective duration and convexity of a stream of cash flows. It then finds the two additional zero-coupon bonds that immunise a pair of liabilities by matching present value and duration, and tests the three Redington conditions. Finally it changes the interest rate to show that the immunised portfolio keeps a surplus.

**Cells to change:** The yellow cells on each sheet. On Cash_Flows these are the interest rate, the compounding choice and the ten cash flows. On Immunisation they are the rate, the compounding choice, the two liabilities, the existing asset and the two bond maturities. On Rate_Shock they are the rate step and the maturity of the comparison bond.

**What to look at:** The differences in the check sections are all 0, so my formulas agree with Excel. On the Immunisation sheet, the present values and durations match and the convexity of the assets is bigger than that of the liabilities. On the Rate_Shock chart, the immunised surplus stays at or above zero when rates move either way, while the portfolio matched only on present value loses money when rates fall.
