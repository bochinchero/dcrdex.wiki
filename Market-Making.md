<a id="top"/>

_Last updated for Bison Wallet v1.0.0._

**Contents**



This page is part of the [Using Bison Wallet](Using-Bison-Wallet) guide, it assumes you have already 
set up a Bison Wallet using the [Getting Started Guide](Getting-Started).

Bison Wallet includes integrated market-making bots. As a market maker, you strategically place orders 
on both sides of the order book, aiming to capture potential profits in the spread while enhancing market stability. 
By providing liquidity and reducing slippage, market makers contribute to a healthier trading environment.

>[!CAUTION]
> Using Bison Wallet's market-making functionality involves risk to your capital. Market conditions can change rapidly, 
> potentially leading to losses from price fluctuations or market volatility. Ensure you understand these risks 
> fully before participating in market making, as there is no guarantee of profit, and you may incur losses.

Market making can be accessed by clicking the following button on the [header](Header).

<img src="./images/using-bison-wallet/header-marketMaker.png" width="400" alt="">

When you open market making for the first time, you'll be able to 
[Configure CEX API Access](#configure-cex-api-access) and [Create a New Bot](#creating-a-new-bot)

<img src="./images/using-bison-wallet/mm-overview-1.png" width="600" alt="">

# Creating a New Bot 

Clicking the ``Create a New Bot`` button will show the ``Market Selection`` dialog:

<img src="./images/using-bison-wallet/mm-create-1.png" width="400" alt="">

Selecting a market will display the ``Choose your Bot`` dialog:

<img src="./images/using-bison-wallet/mm-create-2.png" width="400" alt="">

From this dialog you can select the type of bot you wish to run, along with the 
the [CEX API access configuration](#configure-cex-api-access) wizards.

>[!NOTE] 
> You will only be able to create Basic Market Maker bots until you have 
> configured API access on at least one exchange.

## Basic Market Maker

The ``Basic Market Maker`` places buy and sell orders around a basis price at predetermined intervals. 
This creates a grid of orders (placements) that captures profits from price movements in either direction. 
As the basis price increases or decreases, the market maker automatically moves the orders based on the pre-set
placement, buying low and selling high within the established range.

>[!NOTE]
> Bison Wallet calculates the basis price based on the DCRDEX market and oracle rates, 
> fiat rates are used as a fallback.

<img src="./images/using-bison-wallet/mm-basic-settings.png" width="1200" alt="">

### Quick Placements

### Manual Placements

``GapStrategy`` specifies the algorithm that sets the bot's target spread.

* **Percent Plus:**  The gap starts at the break-even spread, which is the minimum spread at which a buy-sell combo produces profit, 
and then adds the specified spread, calculated as a percentage of the mid-gap price.

* **Percent:**  The gap is set to the specified percent of the mid-gap price.

* **Absolute Plus:** The gap starts at the break-even spread, which is the minimum spread at which a buy-sell combo produces profit, 
and then adds the specified rate difference to both sides.

* **Absolute:**  The spread is set to the specified value both left and right of the mid-gap, resulting in a total gap of twice the 
specified value.

* **Multiplier:**  The gap is set to the specified multiple of the break-even spread, which is the minimum spread at which a buy-sell 
combo produces profit.


## Basic Arbitrage




## Basic Market Maker + Aribtrage

# Configure CEX API Access

## Binance


---

Next Section: [Managing your DCRDEX Accounts](Managing-your-DCRDEX-Accounts.md)

[⤴  Back to Top](#top)