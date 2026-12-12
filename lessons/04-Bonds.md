# 4. Bonds and the term structure of interest rates

[Back to contents](../README.md)

## Summary

A bond is a loan that I make to the issuer. I pay the issue price $P_0$ today, and the issuer pays me back later. The main terms are:

- **Coupon:** the interest payment the issuer makes to me. A £100 bond with a 6% coupon pays £6 every year.
- **Frequency:** how often the coupon is paid, for example yearly or monthly.
- **Redemption value (face value):** the final amount paid when the bond matures.
- **Zero-coupon bond:** a bond with no coupons. For example, I pay £80 today and receive £100 in 5 years.

A typical bond gives me a coupon every period, then the face value plus the last coupon at maturity.

### Present value of a bond

If the interest rate is $r$, the discount factor is $D(t) = \frac{1}{(1+r)^t}$. A zero-coupon bond with face value 1 that pays in $T$ years is worth $\frac{1}{(1+r)^T}$ today. A bond with yearly coupons $C$ and face value $P$, maturing in $T$ years, is worth

$$
PV = \frac{C}{1+r} + \frac{C}{(1+r)^2} + \dots + \frac{C}{(1+r)^T} + \frac{P}{(1+r)^T}
$$

which is the same as

$$
PV = C\,D(t_1) + C\,D(t_2) + \dots + C\,D(t_T) + P\,D(T)
$$

For example, a 3-year bond with face value £100,000 and a 1.7% annual coupon at $r = 1.5$% is worth £100,582.

### No arbitrage and the fair price of a bond

An arbitrage is a way to make money for free. For example, if a ticket costs £50 on website A and £60 on website B, I buy on A and sell on B for a £10 profit. Formally, it is a portfolio that costs nothing today, $P(0) = 0$, and can never lose money, $P(T) \ge 0$. In this module I assume there is no arbitrage and no transaction costs.

The law of one price follows from this: if two investments pay exactly the same cash flows in the future, they must have the same price today. A zero-coupon bond paying 1 at time $T$ has price $D(T)$. So I can price any bond using the prices of zero-coupon bonds, because the coupons and the face value are just zero-coupon bonds added together.

For example, take a 4-year bond with face value £200 and a 4% annual coupon, which is £8 a year. The zero-coupon prices for years 1 to 4 are 0.9, 0.72, 0.65 and 0.53. The fair price is

$$
8(0.9) + 8(0.72) + 8(0.65) + (8 + 200)(0.53) = 128.40
$$

### Bond yield

The bond yield is the annual return I earn if I buy the bond at today's price and hold it to maturity. It is the interest rate $r$ that makes the present value of the payments equal to the price:

$$
P_0 = \sum_{i=1}^{n} \frac{C}{(1+r)^{t_i}} + \frac{RP}{(1+r)^T}
$$

where $RP$ is the redemption payment. There is exactly one solution $r > -1$. For example, a 2-year bond with face value £100,000, a 2% coupon and price £102,000 has a yield of 0.9852%. If I can earn 10% elsewhere, this is not a good investment.

### Term structure of interest rates

So far I used one fixed interest rate, but in real life different loan lengths have different rates. For example, the LIBOR rate grows as the maturity grows, so a 1-year rate is different from a 10-year rate. This pattern of rates across maturities is the term structure.

### Spot rates

The spot rate $S_T$ is the effective annual interest rate for a single investment lasting exactly $T$ years. I need it to compare rates fairly, because a 6-month rate and a 2-year rate cover different lengths of time. If I deposit £1 at a quoted rate $r_T$, I get $1 + r_T T$ at time $T$. Converting this to an annual rate gives

$$
(1 + S_T)^T = 1 + r_T T \qquad\Rightarrow\qquad S_T = (1 + r_T T)^{1/T} - 1
$$

For example, a quoted 2-year rate of 5% gives $S_2 = \sqrt{1.1} - 1 = 4.88$%. A 6-month rate of 4% has $T = \frac{6}{12} = 0.5$, so $S = (1.02)^2 - 1 = 4.04$%. For a rate quoted in months, $T = \frac{m}{12}$.

If I know the spot rates for each year, a bond with coupons $C$ and face value $P$ is priced by discounting each payment at its own spot rate:

$$
PV = \frac{C}{(1+S_1)} + \frac{C}{(1+S_2)^2} + \dots + \frac{C + P}{(1+S_T)^T}
$$

### Forward rates

A forward rate $f_{n_1,n_2}$ is the interest rate for a period in the future: the rate that applies from time $n_1$ to time $n_2$, agreed today. There are two ways to invest from today to time $n_2$. I can use the $n_2$-year spot rate, or use the $n_1$-year spot rate and then the forward rate. With no arbitrage, they must give the same result:

$$
(1 + S_{n_2})^{n_2} = (1 + S_{n_1})^{n_1} (1 + f_{n_1,n_2})^{n_2 - n_1}
$$

so

$$
f_{n_1,n_2} = \left[ \frac{(1+S_{n_2})^{n_2}}{(1+S_{n_1})^{n_1}} \right]^{\frac{1}{n_2 - n_1}} - 1
$$

For example, with $S_1 = 4$% and $S_2 = 5$%, the forward rate from year 1 to year 2 is $f_{1,2} = \frac{(1.05)^2}{1.04} - 1 = 6.01$%.

A forward rate agreement (FRA) is an agreement to lock in today's rate for a loan or deposit that happens in the future. A deposit of $P$ made at time $n_1$ and held until $n_2$ grows to $P(1+f)^{n_2 - n_1}$. For example, a 2-year FRA with $P = £2000$, $f = 5$%, $n_1 = 2$ and $n_2 = 4$ gives $2000(1.05)^2 = £2205$.

I can also find forward rates from zero-coupon bond prices $V_T$: the ratio of the prices satisfies

$$
\frac{V_{n_1}}{V_{n_2}} = (1 + f_{n_1,n_2})^{n_2 - n_1}
$$

For example, if the 3-year and 5-year zero-coupon bonds cost 0.92 and 0.65, then $(1 + f_{3,5})^2 = \frac{0.92}{0.65}$, so $f_{3,5} = 18.97$%.

When there are several forward rates, I draw a timeline and make the growth over the whole period equal, one factor per period. For example, if $S_3 = 6$%, $S_7 = 5$% and $f_{4,7} = 5.2$%, then $(1.05)^7 = (1.06)^3 (1 + f_{3,4}) (1.052)^3$, which gives $f_{3,4} = 1.48$%.

## My example

**Situation:** A bank offers me a 3-year bond with face value £5,000 and a 4% annual coupon for £5,020. The market spot rates are 3.0% for 1 year and 3.4% for 2 years. For 3 years, the bank quotes a deposit rate of 3.9% (simple, for the whole 3 years). Is the bond a good price? What is its yield, and what do the spot rates say about future interest rates?

**Step 1: spot rate for 3 years.** A 3-year deposit at 3.9% grows by a factor $1 + 0.039 \times 3 = 1.117$. Converting this to an effective annual rate:

$$
(1 + S_3)^3 = 1.117 \quad\Rightarrow\quad S_3 = 1.117^{1/3} - 1
$$

So the 3-year spot rate is 3.76%.

**Step 2: fair price of the bond.** The coupon is 4% of £5,000, which is £200 a year. I discount each payment at its own spot rate:

$$
PV = \frac{200}{1.03} + \frac{200}{(1.034)^2} + \frac{200 + 5000}{(1+S_3)^3}
$$

Since $(1+S_3)^3 = 1.117$, this is

$$
PV = 194.17 + 187.06 + 4655.33 = 5036.56
$$

**Step 3: compare with the offered price.** The fair price is £5,036.56, but the bank asks only £5,020, which is £16.56 less. The bond is cheap, so it is a good price.

**Step 4: yield.** The yield $r$ solves

$$
5020 = \frac{200}{1+r} + \frac{200}{(1+r)^2} + \frac{5200}{(1+r)^3}
$$

This is a cubic, so I solve it numerically with Goal Seek in Excel, which gives a yield of 3.86%. This is higher than the 3-year spot rate of 3.76%, which agrees with the bond being cheap: a lower price means a higher return.

**Step 5: forward rates.** With no arbitrage, the growth over two years must be the same whichever way I invest, so for the second year

$$
1 + f_{1,2} = \frac{(1.034)^2}{1.03} = 1.0380
$$

so $f_{1,2} = 3.80$%. For the third year,

$$
1 + f_{2,3} = \frac{(1+S_3)^3}{(1+S_2)^2} = \frac{1.117}{(1.034)^2} = 1.0447
$$

so $f_{2,3} = 4.47$%. As a check, $1.03 \times 1.0380 \times 1.0447 = 1.117$, which matches the 3-year growth factor from Step 1.

**Step 6: a forward rate agreement.** If I agree today to deposit £10,000 for one year starting in 1 year, at $f_{1,2}$, I will have

$$
10000 \times 1.0380 = £10{,}380.16
$$

at the end of year 2, and this amount is locked in today even if rates change.

**Conclusion:** The bond is priced £16.56 below its fair value, so it is a good buy, with a yield of 3.86% against a 3-year spot rate of 3.76%. The spot rates are rising (3.0%, 3.4%, 3.76%), and this means the forward rates are rising too, from 3.80% to 4.47%.

## Solved exercises

### Exercise 2: arbitrage on a mispriced bond

**Question:** A 3-year bond has face value £200,000, semi-annual coupons at 6% per annum, and is redeemable at par. Its cash flow stream at times 0.5, 1.0, 1.5, 2.0, 2.5 and 3.0 years is

$$
(£6000,\ £6000,\ £6000,\ £6000,\ £6000,\ £206{,}000)
$$

The semi-annually compounded interest rate is $r$. Show that, by no arbitrage, the price of the bond must be the present value of these cash flows. Suppose a market participant quotes a price $P_0$ lower than this present value, and show how to make a risk-free profit.

**Solution:** The fair price is

$$
PV = \sum_{i=1}^{6} \frac{6000}{(1+r/2)^i} + \frac{200000}{(1+r/2)^6}
$$

Suppose $P_0 < PV$, so the bond is undervalued. I buy it, as follows.

*Step 1: time 0.* I borrow $P_0$ from a bank and use it to buy the bond. My position costs nothing today.

*Step 2: times 0.5 to 2.5.* Each time I receive a coupon of £6,000 and put it into a bank account, where it earns interest at rate $r/2$ per half-year.

*Step 3: time 3.0.* I receive the last coupon and the face value, and I repay the loan with interest, which has grown to $P_0(1+r/2)^6$. My deposits have grown to

$$
6000(1+r/2)^5 + 6000(1+r/2)^4 + 6000(1+r/2)^3 + 6000(1+r/2)^2 + 6000(1+r/2) + 6000
$$

so my net position at maturity is

$$
6000(1+r/2)^5 + \dots + 6000(1+r/2) + 206000 - P_0(1+r/2)^6
$$

Taking out the factor $(1+r/2)^6$, this is

$$
(1+r/2)^6 \left( \sum_{i=1}^{6} \frac{6000}{(1+r/2)^i} + \frac{200000}{(1+r/2)^6} - P_0 \right) = (1+r/2)^6 (PV - P_0)
$$

This is positive, because $P_0 < PV$. I started with nothing, I cannot lose, and I end up with a profit, so this is an arbitrage.

*Step 4: if the bond were overvalued ($P_0 > PV$).* I do the opposite: I sell the bond, put the money $P_0$ in a deposit, and use it to pay the coupons and the face value. I am left with $(1+r/2)^6 (P_0 - PV) > 0$.

**Conclusion:** If the price is above or below $PV$ there is an arbitrage, so with no arbitrage the price must equal the present value of the cash flows.

*Numerical check.* With $r = 5$% the half-yearly rate is 2.5%, and

$$
PV = 6000 \times 5.5081 + \frac{200000}{(1.025)^6} = £205{,}508.13
$$

If a participant quoted £203,000, then buying with a loan gives a profit worth £2,508.13 today, which is $2508.13 \times (1.025)^6 = £2{,}908.66$ at maturity.

### Exercise 5: LIBOR rates, spot rates and forward rates

**Question:** The 1, 2 and 3-year LIBOR rates are 3.5%, 4% and 4.7%. The forward rates $f_{3,5}$ and $f_{4,5}$ are 5% and 4.9%. Calculate (a) the spot rates $S_1$, $S_2$, $S_3$ and the forward rate $f_{3,4}$, (b) the spot rate $S_4$, and (c) the present value of two payments of £100 after 3 and 4 years.

**(a) Spot rates and $f_{3,4}$**

A LIBOR rate $r_T$ is a simple rate for $T$ years, so I convert it to an effective annual rate with $S_T = (1 + r_T T)^{1/T} - 1$.

$$
S_1 = 0.035
$$

$$
S_2 = (1 + 2 \times 0.04)^{1/2} - 1 = 1.08^{1/2} - 1 = 0.0392
$$

$$
S_3 = (1 + 3 \times 0.047)^{1/3} - 1 = 1.141^{1/3} - 1 = 0.0449
$$

So $S_1$ = 3.5%, $S_2$ = 3.92% and $S_3$ = 4.49%.

For the forward rate, investing from year 3 to year 5 at $f_{3,5}$ gives the same as investing from year 3 to 4 at $f_{3,4}$ and then from year 4 to 5 at $f_{4,5}$:

$$
(1+f_{3,4})(1+f_{4,5}) = (1+f_{3,5})^2
$$

$$
1 + f_{3,4} = \frac{(1.05)^2}{1.049} = 1.0510
$$

so $f_{3,4}$ = 5.1%.

**(b) The spot rate $S_4$**

The growth over 4 years can be made of 3 years at the spot rate and then one year at $f_{3,4}$:

$$
(1+S_4)^4 = (1+S_3)^3 (1+f_{3,4}) = 1.141 \times 1.051 = 1.1992
$$

$$
S_4 = 1.1992^{1/4} - 1 = 0.0465
$$

So $S_4$ = 4.65%.

**(c) Present value of £100 in 3 years and £100 in 4 years**

I discount each payment at its own spot rate:

$$
PV = \frac{100}{(1+S_3)^3} + \frac{100}{(1+S_4)^4} = \frac{100}{1.141} + \frac{100}{1.1992} = 87.64 + 83.39 = 171.03
$$

**Answer:** The present value is about £171.03.

## Spreadsheet

[04-Bonds.xlsx](../spreadsheets/04-Bonds.xlsx)

**What it does:** It is a bond pricer. It finds the price of a bond from its yield, and finds the yield from a market price using Goal Seek and an automatic solver. It also turns quoted interest rates into spot rates and forward rates, and prices a bond from them. The results are checked against Excel's PRICE, YIELD and RATE functions.

**Cells to change:** The yellow cells. On Bond_Pricer these are the face value, coupon rate, coupons per year, years to maturity, redemption value, yield and settlement date. On Yield_Solver they are the market price, the trial yield for Goal Seek and the return available in the market. On Term_Structure they are the quoted rates for 1 to 5 years, the bond for spot-rate pricing and the forward rate dates.

**What to look at:** The price is above the face value when the yield is below the coupon rate, and below it when the yield is above, and the Price_Yield chart shows a curve, not a straight line. Goal Seek, the automatic solver and Excel's YIELD all give the same yield. When the quoted rates rise with maturity, the spot rates rise and the forward rates rise faster.


