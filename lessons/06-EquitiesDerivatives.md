# 6. Equities and derivatives

[Back to contents](../README.md)

## Summary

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

## Solved exercises

### Exercise 6.x

## Spreadsheet

[06-EquitiesDerivatives.xlsx](../spreadsheets/06-EquitiesDerivatives.xlsx)
