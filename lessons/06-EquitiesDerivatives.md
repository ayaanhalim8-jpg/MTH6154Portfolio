# 6. Equities and derivatives

[Back to contents](../README.md)

## Summary

So far the lessons were about fixed-income securities, where the cash flows are known in advance. Equities and derivatives are different, because what they pay depends on what the market does. So I cannot just discount a known payment; I have to look at what happens to the price.

### 5.1 Shares

A **share** (or stock) is a unit of ownership of a company. Buying one share means owning a tiny part of the company. For example, Apple has 15.2 billion shares, so one share is $1/15{,}200{,}000{,}000$ of the company, which is about $6.6 \times 10^{-9}$ per cent. The **market capitalisation** is the total value of all the shares, which is the number of shares times the price:

$$\text{market cap} = 15.2 \text{ billion} \times \$236.48 \approx \$3.59 \text{ trillion}$$

Some shares pay **dividends** (cash paid to shareholders), but I will assume the shares do not. I also assume a "frictionless market":
- I can buy or sell any amount of a share, at any time, with no transaction costs.
- I can **short-sell**: borrow a share and sell it. This counts as owning a negative number of shares.

### 5.2 Forward contracts

A **derivative** is a contract whose value comes from an underlying asset (a share, a commodity, a currency). A **forward contract** is an agreement to trade an asset at a fixed price $F$ (the *forward price*) at a fixed future time $T$.

- The **long** side is the buyer and agrees to buy at time $T$. The **short** side is the seller and agrees to sell.
- Entering a forward costs nothing, but both sides are *obliged* to go through with the trade.
- If $S(T)$ is the market price at time $T$, the profit is $S(T) - F$ for the buyer and $F - S(T)$ for the seller.

Forwards are used to **hedge** (remove risk) or to **speculate** (take on risk). For example, an airline that needs 1,000 barrels of oil in 6 months can agree a price today. If oil then rises, the airline has saved money. If oil falls, it has paid more than the market price, but it knew its cost in advance, and that is the point of hedging.

**The fair forward price.** If the current price of the asset is $S$, no-arbitrage says the forward price must be

$$F = \frac{S}{D(T)}$$

where $D(T)$ is the discount factor to time $T$. The reason is that two portfolios must cost the same today if they are worth the same at time $T$:
- **Portfolio A:** buy the asset now for $S$.
- **Portfolio B:** enter the forward (cost 0) and put $D(T)F$ in the bank, which grows to $F$ and pays for the asset at time $T$.

Both give me the asset at time $T$, so $S = D(T)F$.

*Example.* Interest is continuously compounded at 5% and oil costs $37 a barrel. Then $D(1) = e^{-0.05} = 0.9512$, so the forward price for 1,000 barrels in one year is $37{,}000 / 0.9512 = \$38{,}897$.

### 5.3 Options

An **option** gives the buyer the *right but not the obligation* to buy or sell an asset at a fixed **strike price** $K$, on or before the **expiry time** $T$. Unlike a forward, I have to pay a fee to buy an option, and I can walk away if it is not worth using.

| | Right to buy | Right to sell |
|---|---|---|
| Name | **Call option** | **Put option** |

There are two styles:
- **European** options can only be used at expiry $T$.
- **American** options can be used at any time up to and including $T$. They cost at least as much as a European option with the same strike and expiry, because they give more choice.

I only look at options on a single share.

**Payoff of a European call.** Let $S(T)$ be the share price at expiry.
- If $S(T) > K$ (**in the money**), I exercise: buy at $K$ and sell at the market price, making $S(T) - K$.
- If $S(T) < K$ (**out of the money**), I do nothing and get 0.

Writing $x^+ = \max(x, 0)$ (which is 0 if $x$ is negative, and $x$ otherwise), the payoffs are

$$\text{Call payoff} = (S(T) - K)^+ \qquad \text{Put payoff} = (K - S(T))^+$$

The call payoff is flat at 0 until $S(T) = K$ and then rises in a straight line with slope 1. The put payoff is the other way round: it falls in a straight line until $S(T) = K$ and is 0 after that.

**Payoff and profit.** The payoff ignores what I paid for the option. My **profit** is the payoff minus the price I paid for the option (ignoring interest). The seller of the option has the opposite payoff.

## My example

I run a small coffee shop, and I also think about buying a share. I use a forward contract to fix my coffee costs, and options to see how a share bet could pay off.

### Part 1: a forward contract to hedge (Section 5.2)

I need **500 kg of coffee beans in 1 year**. Today beans cost **£8 per kg**, and interest is continuously compounded at **5%**.

**Step 1: find the discount factor for 1 year.**

$$D(1) = e^{-0.05} = 0.9512$$

**Step 2: find the fair forward price per kg, using $F = S / D(T)$.**

$$F = \frac{8}{0.9512} = £8.41 \text{ per kg}$$

**Step 3: find the total cost I lock in for 500 kg.**

$$500 \times 8e^{0.05} = £4{,}205.08$$

**Step 4: compare with what the market price could be in a year.** The forward means I pay £4,205.08 whatever happens.

| Market price in 1 year | Cost if I just buy (500 kg) | My result with the forward |
|---|---|---|
| £10 per kg | £5,000.00 | I save £794.92 |
| £6 per kg | £3,000.00 | I pay £1,205.08 more than the market |

If the price rises, I gain. If it falls, I lose out, because I am obliged to buy at the fixed price. But I knew my cost in advance, which is the point of hedging.

### Part 2: options on a share (Section 5.3)

A share costs **£50** today. I look at two European options that expire in 1 year, each on one share:
- A **call** with strike $K = £55$, which costs **£2**.
- A **put** with strike $K = £45$, which costs **£1.50**.

**Step 1: write down the payoff rules.**

$$\text{Call payoff} = (S(T) - 55)^+ \qquad \text{Put payoff} = (45 - S(T))^+$$

**Step 2: work out the payoff and the profit for different share prices at expiry.** Profit is the payoff minus the price I paid.

| Share price $S(T)$ | £35 | £45 | £50 | £55 | £60 | £70 |
|---|---|---|---|---|---|---|
| Call payoff | 0 | 0 | 0 | 0 | 5 | 15 |
| **Call profit** (payoff − 2) | −2 | −2 | −2 | −2 | 3 | 13 |
| Put payoff | 10 | 0 | 0 | 0 | 0 | 0 |
| **Put profit** (payoff − 1.50) | 8.50 | −1.50 | −1.50 | −1.50 | −1.50 | −1.50 |
| Buying the share (profit = $S(T) - 50$) | −15 | −5 | 0 | 5 | 10 | 20 |

**Step 3: find the break-even share prices.**
- For the call I need the payoff to cover the £2 I paid, so $S(T) = 55 + 2 = £57$.
- For the put I need the payoff to cover £1.50, so $S(T) = 45 - 1.50 = £43.50$.

### What I learned

- The forward fixes my price, but it is an obligation. It can cost me if the market moves the other way.
- The option costs me a fee, but I can walk away. The most I can lose on the call is the £2, whereas buying the share outright could lose £15 or more.
- The call only gains when the price goes up, and the put only gains when the price goes down.

## Solved exercises

### Exercise 2 : payoffs of a call, a put and a forward

**Question.** Plot the payoff in terms of the share price at expiry $S(T)$ for:
(a) a European call with strike £40 to buy 3 shares,
(b) a European put with strike £100 to sell 2 shares,
(c) a forward contract to sell 2 shares at the forward price $F = 80$.

**(a) The call on 3 shares.** One call pays $(S(T) - 40)^+$, so three calls pay three times as much:

$$V(T) = 3\,(S(T) - 40)^+$$

If $S(T)$ is below 40 the option is out of the money and pays 0. Above 40 it pays £3 for every £1 the price is above 40.

| $S(T)$ | 0 | 40 | 60 | 80 |
|---|---|---|---|---|
| Payoff | 0 | 0 | 60 | 120 |

The graph is flat at 0 until $S(T) = 40$, then rises in a straight line with slope 3.

**(b) The put on 2 shares.** One put pays $(100 - S(T))^+$, so two puts pay

$$V(T) = 2\,(100 - S(T))^+$$

| $S(T)$ | 0 | 50 | 100 | 150 |
|---|---|---|---|---|
| Payoff | 200 | 100 | 0 | 0 |

The graph starts at 200 when the share is worth nothing, falls in a straight line with slope −2 until $S(T) = 100$, and is flat at 0 after that. The most I can ever get is £200.

**(c) The forward to sell 2 shares at 80.** I have agreed to sell at £80 per share, so for each share I get $80 - S(T)$:

$$V(T) = 2\,(80 - S(T))$$

| $S(T)$ | 0 | 80 | 100 | 150 |
|---|---|---|---|---|
| Payoff | 160 | 0 | −40 | −140 |

The graph is a single straight line with slope −2 that crosses 0 at $S(T) = 80$. Unlike an option, there is no flat part, so the payoff can be negative: if the share price ends above 80, I am forced to sell at the lower price and I lose money.

**What I learned.** Options (a) and (b) can never have a negative payoff, because I can choose not to use them. The forward can, because it is an obligation.

### Exercise 6 : short positions and the "strap"

**Question.** (a) Plot the payoff of (i) a long position in a put with strike 10 and (ii) a short position in 3 calls with strike 20. (b) Plot the total payoff of a portfolio of a long position in 5 puts with strike 50 and 10 calls with strike 50 (this is called a "strap").

**(a)(i) Long put, $K = 10$.** The payoff is $(10 - S(T))^+$.

| $S(T)$ | 0 | 5 | 10 | 15 | 20 |
|---|---|---|---|---|---|
| Payoff | 10 | 5 | 0 | 0 | 0 |

It falls in a straight line from 10 at $S(T) = 0$ to 0 at $S(T) = 10$, then stays at 0.

**(a)(ii) Short 3 calls, $K = 20$.** Being short means I sold the options, so my payoff is the negative of the buyer's payoff. The buyer of one call gets $(S(T) - 20)^+$, so

$$V(T) = -3\,(S(T) - 20)^+$$

| $S(T)$ | 0 | 20 | 30 | 40 |
|---|---|---|---|---|
| Payoff | 0 | 0 | −30 | −60 |

The graph is flat at 0 until $S(T) = 20$, then falls in a straight line with slope −3. The most I can gain is 0 (I also got a fee for selling the options, which this payoff does not count), but my losses have no limit if the share price keeps rising.

**(b) The strap.** I add up the two payoffs:

$$V(T) = 5\,(50 - S(T))^+ + 10\,(S(T) - 50)^+$$

When $S(T) < 50$ only the puts pay, and when $S(T) > 50$ only the calls pay. Putting values in:

| $S(T)$ | 0 | 25 | 50 | 75 | 100 |
|---|---|---|---|---|---|
| Puts: $5(50 - S(T))^+$ | 250 | 125 | 0 | 0 | 0 |
| Calls: $10(S(T) - 50)^+$ | 0 | 0 | 0 | 250 | 500 |
| **Total** | 250 | 125 | 0 | 250 | 500 |

The graph is a "V" shape with its lowest point of 0 at $S(T) = 50$. The left arm has slope −5 and the right arm has slope +10, so it is steeper on the upside.

**What I learned.** The strap makes money if the share price moves a long way in either direction, but it pays more if the price goes up than if it goes down, because I hold twice as many calls as puts. The payoff of a short position is just the long payoff turned upside down.
## Spreadsheet

[06-EquitiesDerivatives.xlsx](../spreadsheets/06-EquitiesDerivatives.xlsx)

**What it does:** It draws the payoff and the profit of a call option, a put option and a forward contract, and of two simple strategies, a straddle and a bull call spread, for different share prices at expiry. Profit is the payoff minus the premium I paid. It also works out the break-even share prices.

**Cells to change:** The yellow cells at the top of the Payoffs sheet: the strike, the call and put premiums, the forward price, the two strikes and premiums of the spread, and the lowest share price and step for the charts.

**What to look at:** The profit line is the payoff line moved down by the premium, and it crosses zero at the break-even price. A call or put can never lose more than the premium, but the forward has no premium and its payoff can be negative. The straddle makes a profit when the share price moves a long way either way, and the spread has a limited profit and a limited loss.
