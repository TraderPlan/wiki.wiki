# How Trailing Stops Work in TraderPlan

## How the Order Price is Calculated

**Example 1 (current market price is above your original price in your trail)**

```
Original Price: USD 617.02
Best Price: USD 619.01
Opening a ASK limit order for on ETH ... @ 619.01 USD
```

**Example 2 (current market price has moved below your original price in your trail)**

```
Original Price: USD 617.02
Best Price: USD 590.00
Opening a ASK limit order for on ETH ... @ 617.02 USD
```

## What the Trailing Stop Messages Mean

In this example, we've set the trailing stop at 5% of the price.

```
Opening a trailing stop ASK order for 0.01000000 LTC @ 137.5 USDT which is 1.37500000 USDT and trailing by 6.875 USDT.
ASK Trailing stop for 0.01000000 of LTC/USDT moved on Bittrex. Was 123.75, is now 131.31250001. Best price is presently: 137.50000000
```

Since the price is 137.5 USDT, the `trailing by` amount is 137.5 * 5% = 6.875 USDT.

Whenever a trailing stop order is activated, the `Was` price is calculated as `bestPrice - 2 * trailingBy = 137.5 - 2 * 6.875 = 123.75`. This represents the previous trailingBy amount. When it's first activated (i.e. no previous trailing stop order existed), this amount will be meangingless.

The `is now` price is `bestPrice - trailingBy * 0.9 - 0.00000001 = 137.5 - 6.875 * 0.9 - 0.00000001 = 131.3125`. If we are in allocation mode, we add 0.00000001 instead of subtracting it.
