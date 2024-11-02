# Using Bison Wallet

_Last updated for Bison Wallet v1.0.0._

This guide describes the different views in Bison Wallet.

- [Using Bison Wallet](#using-bison-wallet)
- [Header](#header)
- [Wallet View](#wallet-view)
  - [Asset Selection](#asset-selection)
    - [Creating a New Wallet](#creating-a-new-wallet)
      - [Native Wallet](#native-wallet)
      - [External Wallet](#external-wallet)
        - [Full Node](#full-node)
        - [Electrum](#electrum)
  - [Wallet Details](#wallet-details)
    - [Receive](#receive)
    - [Send](#send)
    - [Wallet Settings](#wallet-settings)
      - [Common Parameters:](#common-parameters)
      - [External Wallet Parameters:](#external-wallet-parameters)
      - [Wallet Settings Functions:](#wallet-settings-functions)
  - [Fee Status](#fee-status)
  - [Transaction History](#transaction-history)
  - [Asset Markets](#asset-markets)
  - [Recent Activity](#recent-activity)
  - [Asset-Specific Features](#asset-specific-features)
    - [Decred](#decred)
      - [Privacy](#privacy)
      - [Staking](#staking)
      - [Voting Preferences](#voting-preferences)
  - [RPC Providers for EVM-Compatible Networks](#rpc-providers-for-evm-compatible-networks)
    - [RPC Provider Considerations](#rpc-provider-considerations)
    - [Custom RPC Provider List (partial)](#custom-rpc-provider-list-partial)
- [Trade View](#trade-view)
  - [Markets](#markets)
  - [Order Book](#order-book)
  - [Candle \& Depth Charts](#candle--depth-charts)
  - [Order Panel](#order-panel)
    - [Submit Order](#submit-order)
      - [Order Types](#order-types)
      - [Placing an Order](#placing-an-order)
      - [Fee Details](#fee-details)
      - [Lot Size](#lot-size)
      - [Trade Execution](#trade-execution)
        - [Funding](#funding)
        - [Epoch](#epoch)
        - [Matching](#matching)
        - [Settlement](#settlement)
        - [Revoked Matches](#revoked-matches)
    - [Trading Tier](#trading-tier)
    - [Reputation](#reputation)
    - [Your Orders](#your-orders)
    - [Recent Matches](#recent-matches)
- [Order History](#order-history)
- [Order Details View](#order-details-view)
- [Market Making](#market-making)
- [Notifications Panel](#notifications-panel)
  - [Notifications Tab](#notifications-tab)
  - [Recent Activity Tab](#recent-activity-tab)
- [Settings Panel](#settings-panel)
  - [Adding a new DCRDEX Server](#adding-a-new-dcrdex-server)
  - [Managing your DCRDEX Accounts](#managing-your-dcrdex-accounts)
    - [Changing Trading Tier](#changing-trading-tier)
    - [Reputation Score](#reputation-score)
    - [Export DCRDEX Account](#export-dcrdex-account)
    - [Import DCRDEX Account](#import-dcrdex-account)
- [Troubleshooting](#troubleshooting)
  - [Location of Application and Log files](#location-of-application-and-log-files)
  - [Native Wallets](#native-wallets)
    - [Rescanning](#rescanning)
    - [Recovery](#recovery)
    - [Forced Rescan](#forced-rescan)
    - [Full Reinitialize](#full-reinitialize)


This guide assumes you have already set up a Bison Wallet using the 
[Bison Wallet Setup Guide](./Bison%20Wallet%20Setup%20Guide.md).

# Header

The Header is displayed at the top of the window, and it is used to access 
the different features Bison Wallet offers.

<!--suppress ALL -->
<img src="./images/using-bison-wallet/header.png" width="1200" alt="">

The header contains links to the following sections:

* [Wallet View](#wallet-view)
* [Trade View](#trade-view)
* [Market Making](#market-making)
* [Notifications](#notifications-panel)
* [Settings](#settings-panel)

---

# Wallet View

The Wallet view is divided into the following sections:

* [Asset Selection](#asset-selection)
* [Wallet Details](#wallet-details)
* [Fee Status](#fee-status)
* [Transaction History](#transaction-history)
* [Asset Markets](#asset-markets)
* [Recent Activity](#recent-activity)
* [Asset-Specific Features](#asset-specific-features)

## Asset Selection

The asset selection menu is displayed on the left side of the screen and lists all
available assets in Bison Wallet. For smart contract-enabled tokens that use another
underlying blockchain (e.g. Ethereum, Polygon, etc.), the network is indicated with a smaller
icon in the top-right of each asset.

<img src="./images/using-bison-wallet/wallets-assetselection.png" width="1200" alt="">

### Creating a New Wallet

If you wish to create additional wallets beyond those set up during the 
[Quick Configuration](./Bison%20Wallet%20Setup%20Guide.md#quick-configuration), click the desired
asset and click on the `Create Wallet` button. 

<img src="./images/using-bison-wallet/wallets-create.png" width="1200" alt="">

Most users will utilize the native wallets already built into Bison Wallet. Based on the asset, 
you may have the option to choose between a Native/SPV Wallet, an external full node wallet, 
or an Electrum-based wallet.

If a native wallet has already been created for a selected asset, you can modify the wallet type 
through the Wallet Settings dialog.

#### Native Wallet

All private keys and accounts for Bison Wallet's native wallets are derived from the application's seed, 
ensuring that reinitializing the wallet from this seed will restore all wallets and associated token wallets. 
The keys are exclusively managed by the application, and all transaction signing is securely 
processed through Bison Wallet.

Bison Wallet's native Bitcoin and Litecoin wallets use [Neutrino](https://github.com/lightninglabs/neutrino), 
while the native Decred wallet utilizes 
[Decred's Simple Payment Verification (SPV)](https://docs.decred.org/wallets/spv/) implementation. These native 
wallets provide fast, lightweight functionality with minimal resource usage, while preserving
privacy by limiting data exposure during transaction verification. 

For Ethereum Virtual Machine (EVM) compatible assets, such as Ethereum and Polygon, Bison Wallet leverages RPC 
Providers. which serve as the wallet's gateway to the respective blockchain networks, read more about 
[RPC Providers](#rpc-providers-for-evm-compatible-networks) in their respective section of this wiki.

Creating a new native wallet is simple—no additional parameters are needed. Just click the **Create** button in the
`Add a Wallet` dialog.

<img src="./images/using-bison-wallet/wallet-create-LTC-Native.png" width="400" alt="">

#### External Wallet

Bison Wallet supports using full node and Electrum-based wallets, depending on the asset. 

If using external wallet software, you **must** ensure it remains running while Bison Wallet is running. Do not shut 
down, lock, unlock, or otherwise modify your wallet settings while Bison Wallet is running. Also, only send funds 
from within Bison Wallet, not directly from the external wallet's own controls. Finally, do not manually lock 
or unlock any coins while Bison Wallet is running.

##### Full Node

A full node wallet operates by downloading and storing the entire blockchain for a given asset. It independently 
verifies every transaction and block, offering maximum security, privacy, and decentralization. While it provides 
a high level of trust, it requires more storage, bandwidth, and processing power compared to lightweight or 
SPV wallets.

Bitcoin Core and most wallets based on it support block pruning, which can reduce blockchain storage to just a few 
gigabytes instead of the full blockchain size. However, a larger storage allocation is recommended to avoid full 
reindexing if the wallet is used infrequently. Additionally, for accurate network fee estimates, the full node 
should remain running for several blocks.


<img src="./images/using-bison-wallet/wallet-create-LTC-Core.png" width="400" alt="">

The rest of this section will walk through the configuration of a Litecoin Core wallet for illustrative 
purposes. Some steps may differ depending on the asset.

Some manual configuration of the full node's RPC server is also required. This can be done via command line parameters
or by editing the configuration file (e.g., `bitcoin.conf`, `litecoin.conf`, etc.), adding the following lines,
replacing the values as needed:
```ini
server=1
rpcuser=<Username>
rpcpassword=<Password>
rpcbind=<Address>:<Port Number>
```
When configuring your wallet in Bison Wallet:
* **Wallet Name:** the name of the wallet as created in the external wallet.
* **JSON-RPC Username:** value entered for rpcuser.
* **JSON-RPC Password:** value entered for rpcpassword.
* **JSON-RPC Address:** value entered for rpcbind.
* **Wallet Password:** the passphrase for unlocking the external wallet, leave blank if it's not encrypted.

The wallet status will be indicated in the [Wallet Details](#wallet-details) section once the wallet has been
correctly configured.

<img src="./images/using-bison-wallet/wallet-create-LTC-Core-created.png" width="550" alt="">

##### Electrum

[Electrum](https://electrum.org/) is a type of light wallet that allows users to interact with the respective blockchain 
without running a full node, it works by connecting to external servers instead. Light wallets provide a level of 
convenience but there are often subtle consequences due to their reliance on centralized services, read more about this 
topic in the
[Decred Documentation](https://docs.decred.org/wallets/spv/#how-is-this-different-from-a-light-wallet). 

The Electrum option in Bison Wallet is less mature and provides less privacy than the full node or native wallets. 
The rest of this section will walk through the configuration of a Litecoin Electrum wallet for illustrative 
purposes. Some steps may differ depending on the asset.

<img src="./images/using-bison-wallet/wallet-create-LTC-Electrum.png" width="400" alt="">

Some manual configuration of the Electrum wallet's RPC server is also necessary, this can be done via 
[CLI](https://electrum.readthedocs.io/en/latest/jsonrpc.html) or, using the console in the GUI:

1. From the menu bar, click View > Show Console.
2. Enter the following commands, replacing the values as required:
   1. Type ``setconfig('rpcuser','<Username>')``, and press Enter. 
   The entered value will be the JSON-RPC Username in Bison Wallet. 
   2. Type ``setconfig('rpcpassword','<Password>')``, and press Enter. 
   The entered value will be the JSON-RPC Password in Bison Wallet. 
   3. Type ``setconfig('rpcport','<Port Number>')``, and press Enter. 
   The entered value will be the JSON-RPC Port in Bison Wallet. 
   4. Type ``setconfig('rpchost','<Address>')``, and press Enter - use `127.0.0.1` for localhost. 
   By default, Bison Wallet is set up for Electrum wallets running in localhost - this can be modified 
   in the JSON-RPC Address field under `show additional settings`.
3. Restart Electrum.
4. Enter the Electrum Wallet Password in Bison Wallet.
5. Click **Add**.

**Note:** By default, Bison Wallet is set up for **default_wallet** in Electrum - this can be modified 
in the Wallet File field under `show additional settings`.

The wallet status will be indicated in the [Wallet Details](#wallet-details) section once the wallet has been
correctly configured.

<img src="./images/using-bison-wallet/wallet-create-LTC-Electrum-synched.png" width="550" alt="">

## Wallet Details

The wallet details section gives a summary of the funds (available and locked) for the selected 
asset and the wallet synchronization status, it also provides access to the Wallet settings, 
Send and Receive functionality.

<img src="./images/using-bison-wallet/wallets-walletdetails.png" width="1200" alt="">

* **Available:** are unlocked funds that can be immediately used.
* **Locked:** Total funds temporarily locked to cover the costs of your bond maintenance, 
live orders, matches and other activities.
    * **Bonded:** Funds locked in active bonds.
    * **Bond Reserves:** Funds reserved to cover the expenses associated with bond maintenance.
* **Status:** Indicates the wallet status.
* **Wallet Type:** Indicates if the configured wallet is [Native](#native-wallet) or [External](#external-wallet).
* **Peer Count:** The number of connected outbound peers for the network, this is
intentionally limited to a maximum of 8 peers.
* **Block Synch:** The blockchain synchronization progress status.

### Receive

This is where you can generate wallet addresses to give to other people and receive funds into Bison Wallet.
Addresses for UTXO-based assets like Bitcoin, Decred and Litecoin can be used as many times as you want, 
but for privacy reasons its best to generate a new one for each transaction. 

<img src="./images/using-bison-wallet/wallets-receive.png" width="1200" alt="">

### Send

This where you can send funds from your wallet to another address. You will need to enter the recipient 
address into the text box and the amount of funds you wish to send.

* **Substract Fees from amount sent:** if left unchecked, the fees will be deducted from the remaining
balance in the wallet.
* **Max Estimated Send:** the estimated amount that will be received if you withdraw your current balance 
with 'Subtract fees from amount sent' checked. 
* **Max Estiamted Send Fee:** the estimated on-chain fee for the specified transaction.

<img src="./images/using-bison-wallet/wallets-send.png" width="1200" alt="">

After reviewing these numbers, you can press the `Send` button and a new prompt will appear, confirming
estimated fees and total spend. Once you enter your password and click `Confirm`, your transaction 
will be broadcast.

<img src="./images/using-bison-wallet/wallets-send2.png" width="400" alt="">


### Wallet Settings

The parameters and functions available under Wallet Settings vary depending on the asset and the type of wallet 
selected. The wallet settings panel also allows you to change the wallet type (e.g. Native/SPV, Electrum or Full Node).
Descriptions for each parameter are also available within the settings panel in Bison Wallet by hovering 
over the information icon.

<img src="./images/using-bison-wallet/wallets-settings-native-decred.png" width="1200" alt="">

#### Common Parameters:

* **Fallback Fee Rate:** The fee rate to use for fee payment and withdrawals when estimatesmartfee 
is not available.
* **Highest acceptable fee rate:** This is the highest network fee rate you are willing to pay on swap transactions. 
If feeratelimit is lower than a market's maxfeerate, you will not be able to trade on that market with this 
wallet.
* **Redeem confirmation target:** The target number of blocks for the redeem transaction to be confirmed. 
Used to set the transaction's fee rate.
* **Address Gap Limit:** The gap limit for used address discovery.
* **Pre-size funding inputs:** When placing an order, create a split transaction to
fund the order without locking more of the wallet balance than necessary.
If this option is left unchecked, excess funds may be reserved to fund the order
until the first swap contract is broadcast during match settlement, or the order is cancelled.
Pre-sizing funding inputs creates an extra transaction for which network mining fees are paid.
* **External Fee Rate Estimates:** Allow fee rate estimation from a block explorer API. 
This is useful as a fallback for SPV wallets and RPC wallets that have recently been started.
* **RPC Provider:** Specify one or more RPC providers. For infrastructure providers, prefer using wss address. 
Only url-based authentication is supported. For a local node, use the filepath to an IPC file. Further information
on [RPC Providers](#rpc-providers-for-evm-compatible-networks) can be found in their 
respective section of the wiki. 
* **Gas Fee Limit:** This is the highest network fee rate you are willing to pay on swap transactions. 
If gasfeelimit is lower than a market's maxfeerate, you will not be able to trade on that market with this wallet.

#### External Wallet Parameters:

* **Account Name:** Primary dcrwallet account name for trading. If automatic mixing of trading funds is desired, 
this should be the wallet's mixed account and the other accounts should be set too. 
* **Change Account Name:** dcrwallet change account name. This and the 'Temporary Trading Account' should only be 
set if mixing is enabled on the wallet. If set, deposit addresses will be from this account and will 
be mixed before being available to trade.
* **Temproary Trading Account:** dcrwallet account to temporarily store split tx outputs or change from chained swaps in
multi-lot orders. This should only be set if 'Change Account Name' is set.
* **RPC Username:** dcrwallet's 'username' setting for JSON-RPC.
* **RPC Password:** dcrwallet's 'password' setting for JSON-RPC.
* **RPC Address:** dcrwallet's address (host or host:port) (default port: 9110).
* **TLS Certificate:** Path to the dcrwallet TLS certificate file.
* **Wallet Name:** the name of the external wallet.
* **JSON-RPC Username:** electrum or full node 'rpcuser' setting.
* **JSON-RPC Password:** electrum or full node 'rpcpassword' setting.
* **JSON-RPC Address:** electrum or full node address, <addr> or <addr>:<port> (default 'localhost').
* **JSON-RPC Port:** electrum or full node port for RPC connections (if not set in rpcbind).
* **Wallet File:** full path to the wallet file (empty is default_wallet).

#### Wallet Settings Functions:
* **Change Wallet Type:** Allows changing the wallet to Native (SPV), electrumRPC or full node, depending on the asset.
* **Rescan:** Begins a rescan for all relevant transactions involving all active addresses and watched outpoints.
Rescans can be time-consuming depending on the amount of data that must be checked, and the size of the blockchain.
* **Recover:** Moves all wallet data to a backup folder and re-initializes the wallet.
You will have to wait until the wallet syncs with the network, which could potentially take a long time, 
before you can use the wallet again. 
* **Export Wallet:** Export the wallet's private key for recovery on another Ethereum wallet. Using an externally 
restored wallet while you have active trades running in Bison Wallet could result in failed trades and lost funds.
It is recommended that you **do not** export your wallet unless you are an experienced user and you know what are doing.
* **Disable Wallet:** This function will disable the wallet, it will not be connected to when you start Bison Wallet
and cannot be used until it is re-enabled. This will also disable all token wallets that depend on this wallet.
* **Manage Peers:** Allows adding/removing of network peers.
* **Wallet Logs:** Opens the log file for the wallet.
* **Rescan:** Begins a rescan for all relevant transactions involving all active addresses and watched outpoints.
Rescans can be time-consuming depending on the amount of data that must be checked, and the size of the blockchain.
* **Disable Wallet:** This function will disable the wallet, it will not be connected to when you start Bison Wallet
and cannot be used until it is re-enabled. This will also disable all token wallets that depend on this wallet.

## Fee Status

The fee status section contains summary information around the fees associated with the selected asset.

* **Network Fee Rate:** fee rate is the number of units per byte that a user pays to add their transaction 
to the specified blockchain.
* **Exchange Rate:** USD exchange rate for the selected asset.
* **Send Fees:** Minimum fee for transferring funds on the blockchain.
* **Sell Fees:** Minimum fee for performing a sell trade on the blockchain.
* **Buy Fees:** Minimum fee for performing a buy trade on the blockchain.

<img src="./images/using-bison-wallet/wallets-feeStatus.png" width="1200" alt="">

## Transaction History

This section shows a list of all transactions that have occurred involving this wallet, including send, receive
bonds, splits and mixes.

<img src="./images/using-bison-wallet/wallets-txHistory.png" width="1200" alt="">

Clicking on a transaction will open the Transaction Details dialog, which displays
summary information about the transaction along with a link to a block explorer.

<img src="./images/using-bison-wallet/wallets-txDetail.png" width="1200" alt="">

## Asset Markets

The asset markets section displays the available markets for the selected assets within the connected DEX servers.

<img src="./images/using-bison-wallet/wallets-markets.png" width="1200" alt="">

## Recent Activity

The recent activity section lists the recent order history for the specified asset. 

<img src="./images/using-bison-wallet/wallets-activity.png" width="1200" alt="">

Summary information for each order is displayed in the recent activity section. 
The [Order Details](#order-details-view) view can be opened by clicking
the <img src="./images/using-bison-wallet/button-link.png" width="20" alt=""> button. 

<img src="./images/using-bison-wallet/wallets-activity2.png" width="1200" alt="">

## Asset-Specific Features

This section of the wallet view contains functionality specific to the selected asset.

<img src="./images/using-bison-wallet/wallets-assetSpecific.png" width="1200" alt="">


### Decred 


#### Privacy

When privacy is enabled, all of your funds are sent through Decred's address history obfuscation service, using a 
protocol called StakeShuffle. StakeShuffle generates outputs that cannot be definitively linked to previous on-chain 
activity. While output amounts remain visible, the destruction of traceability means your on-chain history can no longer 
be inferred from publicly available data.

Decred's StakeShuffle is particularly powerful because Decred wallets integrate privacy with staking, facilitating a 
consistently large anonymity set—an essential feature for privacy. Privacy is completely optional and can be disabled at
any time. While there are increased transaction fees associated with using privacy features, these fees have 
historically been relatively negligible.

The StakeShuffle mixing process is fully decentralized, with coordination handled peer-to-peer by full nodes in the 
network. Mix coordination occurs every 10 minutes, and the wallet must remain unlocked during the mixing process.

#### Staking

Decred Staking allows users to participate in the network's governance and earn rewards by locking up their DCR 
in exchange for tickets. These tickets grant voting rights on proposals and changes to the network, as well as on 
validating blocks in the Proof-of-Stake (PoS) system. Once a ticket is randomly selected to vote, the user earns a 
staking reward. This system promotes decentralization, as stakeholders have a direct say in the network's future, 
while also securing the blockchain and earning passive income for participants. 

Before purchasing a ticket in Bison Wallet, you'll have to select a Voting Service Provider (VSP). VSPs are 
third-party services that help users participate in staking without needing to keep a full node online 24/7. 
VSPs manage the ticket voting process on behalf of users in exchange for a small fee, ensuring their tickets can vote 
when selected. This makes staking more accessible for users who cannot maintain a full node but still want 
to earn staking rewards and participate in network governance. VSPs are completely noncustodial - they never have
access to any of their user’s funds - the user is only delegating the rights to vote their tickets to the VSP.


<img src="./images/using-bison-wallet/wallets-selectVSP.png" width="1200" alt="">

Once the VSP has been selected, the `Purchase Tickets` button will display a prompt where you can specify the amount
of tickets you wish to purchase.The price of a ticket is determined by an algorithm that aims to keep the ticket pool 
size, which is the total amount of tickets in the PoS system ticket pool, around a target size of 40,960 tickets.

<img src="./images/using-bison-wallet/wallets-purchaseTickets.png" width="1200" alt="">

When a ticket is purchased, your funds are temporarily unavailable for spending while the ticket participates in 
the staking process. Once the ticket votes or expires, the staked coins, along with any earned rewards, 
are returned to your wallet. The average time it takes for a ticket to vote is 28 days, but it can possibly require up 
to 142 days, with a 0.5% chance of expiring before being chosen to vote (this expiration returns the original 
Ticket Price without a reward).

Read more about Decred's Proof-of-Stake system in the 
[Decred Documentation](https://docs.decred.org/proof-of-stake/overview/).

#### Voting Preferences

Bison Wallet enables Decred stakeholders to participate in on-chain governance by setting their voting preference for 
consensus rules and treasury spends votes. Clicking the Agendas button on the Decred wallet will display the active
agendas and let you set your vote preference.

<img src="./images/using-bison-wallet/wallets-agendas.png" width="1200" alt="">

Read more about Decred's Governance in the [Decred Documentation](https://docs.decred.org/governance/overview/).

## RPC Providers for EVM-Compatible Networks

_This section of the wiki is only applicable to Ethereum and Polygon._

The native Ethereum and Polygon wallets in Bison Wallet leverage RPC Providers, which serve as the wallet's 
gateway to the respective blockchain networks for EVM (Ethereum Virtual Machine) compatible assets. For example, 
many casual Ethereum users are familiar with Infura, which is the default RPC provider for popular wallets 
such as MetaMask. 

When setting up your wallets for EVM-compatible assets in Bison Wallet, it will use a default set of public 
RPC providers, which could become outdated or unreliable. We recommend that you specify the full path to a custom 
RPC provider, i.e., an RPC endpoint. Refer to the RPC Provider List below for suggestions.

The types of endpoints that are supported are:

- (**Recommended**) WebSocket (ws:// or wss:///). These use a persistent
  connection, which is efficient and supports new block subscriptions to reduce
  provider utilization and bandwidth.
- HTTP (http:// or https://). These are less efficient and do not support new
  block subscriptions, so the client frequently polls for new blocks.
- IPC. These are typically a special file on your local machine. You must be
  running a local node to use this, and the IPC file permissions must be set to
  allow Bison Wallet app to use it. However, typically even a full node will expose a
  WebSocket interface.

### RPC Provider Considerations

Consider the following tips when configuring your EVM-compatible wallets:

- Use **multiple providers**, even if one of them is your own full node. This
  provides redundancy. Often a provider will fall behind or even stall, so
  use of multiple providers adds robustness to your wallet.

- Get a personal RPC endpoint, with your own **private API key**. Many providers
  will allow you to create a personal endpoint that includes an API "key" that
  is assigned just to you.
  
  This is important since all providers have request rate limits, which may be
  exhausted quickly with a generic RPC endpoint (e.g.
  <https://rpc.ankr.com/eth>) that enforce rate limiting based on the source IP
  address. This is particularly important if you use a VPN or other proxy where
  you share an outbound IP address with many other people.

  Further, taking the time to get an endpoint with your personal API key often
  gives you access to a "dashboard" with the provider so you can monitor your
  API requests.

- Use **WebSockets** (wss:// URL scheme) when using a third-party RPC provider.
  It is much more efficient than HTTP, the wallet will become aware of new
  blocks sooner, and it will consume less of your quota with the provider. The
  application may attempt a WebSocket connection even when given an HTTP
  endpoint, but it is best to specify it explicitly if it is known.

- Use a private full node for one of your endpoints, if you are able to.

- Even if you use a private full node, use backup RPC providers! Running an
  Ethereum node is difficult. You will experience downtime when you least expect
  it.

### Custom RPC Provider List (partial)

Some common Ethereum RPC providers are listed at <https://ethereumnodes.com/>.

A handful that we have tested:

- [NodeReal](https://dashboard.nodereal.io/) - personal API key, wss
- [Alchemy](https://www.alchemy.com/overviews/private-rpc-endpoint) - personal API key
- [LlamaNodes](https://llamanodes.com/) - personal API key, wss, web3 sign-in, no testnet
- [Rivet](https://rivet.cloud/) - personal API key, wss, web3 sign-in
- [Blast](https://blastapi.io/login?app=consumer) - personal API key, wss, web3 sign-in
- [OmniaTech](https://app.omniatech.io/dashboard/generate-endpoints) - personal API key, wss, web3 sign-in
- [Ankr](https://www.ankr.com/rpc/) - generic endpoint, often behind a few blocks, possibly http-only
- [Publicnode](https://ethereum.publicnode.com/) - generic endpoint, possibly http-only
- [Infura](https://docs.infura.io/infura/reference/network-endpoints) is also
extremely reliable and common, but their data sharing and retention policy has
been under fire recently. Decide for yourself.
- The Flashbots Protect RPC service is **not recommended** for the DEX wallet
since the public mempool is only used in certain circumstances, which is not
helpful for the DEX wallet. Further, Flashbots will abandon transactions that
are not mined within 6 minutes, and while it is expected that transactions will
be mined more promptly, this is not desirable.

Some providers allow you to sign in with a web3 wallet (e.g. MetaMask) to create
a personal API key and access a dashboard. This may be preferable to creating an
account with an email address.

---

# Trade View

The **Trade** view offers a familiar exchange experience, the view is divided into the
following sections:

* [Markets](#markets)
* [Order Book](#order-book)
* [Candle & Depth Charts](#candle--depth-charts)
* [Order Panel](#order-panel)

## Markets

The markets available on the connected DEX servers are listed on the left side of the screen, along with
last price, and 24-hour percentage changes.

<img src="./images/using-bison-wallet/trade-markets.png" width="1200" alt="">

## Order Book

The order book panel displays active buy and sell orders for the selected market, showing rate and 
quantities ordered by level. It’s split into "Bids" (buy orders) and "Asks" (sell orders).

<img src="./images/using-bison-wallet/trade-orderbook.png" width="1200" alt="">

## Candle & Depth Charts

The Candle Chart displays the price history for the selected market over time, while the depth chart is
a visual representation of the order book, showing cumulative buy and sell orders at various price levels.

<img src="./images/using-bison-wallet/trade-candledepthcharts.png" width="1200" alt="">

## Order Panel

The order panel allows you to place orders, manage orders and the view recent matches for the selected market,
along with access to your trading tier and reputation with the associated DEX server.


### Submit Order

The Submit Order section is located at the top of the order panel.

<img src="./images/using-bison-wallet/trade-submitOrder.png" width="1200" alt="">

#### Order Types

Bison Wallet supports the following types of orders:

* **Market Order:** A market order is an instruction to buy or sell an asset immediately at 
the current best available price. The user specifies only the quantity, not the rate.

<img src="./images/using-bison-wallet/trade-order-market.png" width="400" alt="">

* **Limit Order:** A limit order is an instruction to trade an asset at a specified price or better 
— no higher for buy orders, and no lower for sell orders. The user must specify the order quantity 
as an integer multiple of the asset’s [lot size](#lot-size). The order may also be set as "immediate or cancel", 
which restricts it to being a taker order by only allowing a match when it is initially processed.

<img src="./images/using-bison-wallet/trade-order-limit.png" width="400" alt="">

* **Cancel Order:** A cancel order is used to remove an existing limit order from the order book. 
Cancel orders can only be initiated by pressing the 
*<img src="./images/using-bison-wallet/button-cancel.png" width="20" alt=""> button in the 
[Your Orders](#your-orders) section or the [Order Details View](#order-details-view).

#### Placing an Order

Once the necessary fields have been populated, your order can be submitted by clicking the
**Place Order** button.

<img src="./images/using-bison-wallet/trade-placeorder.png" width="400" alt="">

A prompt will appear to verify the details of the submitted order. 
Fee projections will be displayed, clicking the `details` button will 
open the [Fee Details](#fee-details) view.

<img src="./images/using-bison-wallet/trade-placeorder2.png" width="400" alt="">

The redemption transaction fees can be manually increased to speed up the 
confirmations on redemption by clicking the `show advanced options` button.

<img src="./images/using-bison-wallet/trade-placeorder3.png" width="400" alt="">

The [Trade Execution](#trade-execution) section describes the sequence your order 
follows once it has been submitted to the DCRDEX server. 

#### Fee Details

DCRDEX does not collect any fees on the trades, but since all swap transactions
occur on-chain and are created directly by the users, they will pay network
transaction fees. Transaction fees vary based on how orders are matched. Fee
estimates are shown during order submission, and the realized fees are displayed
on the [order details](#order-details-view) view once the trade settles.


The fee details screen indicates the best and worst-case settlement fee estimates
based on network conditions at the time of order submission. If network congestion
is higher when the order is match, the fees could be higher but will remain
less or equal to the `Maximum Possible Swap Fees`.

<img src="./images/using-bison-wallet/trade-feedetails.png" width="400" alt="">

#### Lot Size

The Lot Size for a market specifies both the minimum order quantity and the order quantity increment 
for limit and market orders, measured in the market's base asset. 

Lot sizes are a server-side configurable parameter set individually for each market and are typically 
set by server operators to ensure on-chain transaction fees do not eat a significant portion of the
order quantity. To illustrate, if on-chain transaction fees worked out to $5, and a user was able
to place an order to trade $10, they would lose half of their trade to transaction fees. 
For chains with single-match fees of $5, if the operator wanted to limit possible fees to under 
1% of the trade, the minimum lot size would need to be set to about $500.

The scenario with the lowest fees is for an entire order to be consumed by a single match. 
If this happens, the user pays the fees for two transactions: one on the chain of the asset the user 
is selling and one on the chain of the asset the user is buying. The worst case is for the order to be 
filled in multiple matches each of one lot in amount, potentially requiring as many swaps as lots
in the order.

#### Trade Execution

The section below outlines the sequence your order follows once submitted to the DCRDEX server. 
This process occurs automatically in the background within Bison Wallet, requiring no action from you.

##### Funding

Since orders must be funded by coins from the user’s wallets, placing an order “locks” a corresponding 
amount in the relevant wallet. For example, a buy order in the DCR-BTC market locks a certain quantity 
of BTC in the user’s wallet, though no actual transactions or fund movements occur. This locked amount 
will be shown in the “locked” row of the Balances table.

It’s important to note that the locked amount may be larger than the order quantity. For UTXO-based assets 
like Bitcoin and Decred, this is because the “locked” amount depends on the size of the UTXO reserved as input 
for the swap transaction. Any unused portion of this UTXO is returned to a change address after the swap, similar 
to a regular transaction. However, since the UTXOs are locked in advance of broadcasting the actual transaction, 
the locked amount will appear in the wallet until the swap occurs.

For some assets, there may be a wallet setting on the Wallet page to pre-size UTXOs and prevent this over-locking. 
However, this requires an additional transaction that incurs on-chain fees, which may be costly on networks 
like Bitcoin, and it only applies to limit orders that are not set to "Immediate or Cancel". Taker-only orders, 
which are not booked, are only briefly locked until the swap transaction is broadcast.

##### Epoch

An important concept in DCRDEX is that newly submitted orders are processed in short time intervals called 
epochs, typically around 10 seconds, though the exact duration is configured server-side for each market.
When a valid order is received by the server, it enters an epoch order pool, where it awaits matching or 
booking. This approach is further detailed in the DCRDEX specification. In the [Your Orders](#your-orders) 
section, the status of such orders appears as "epoch" until they are either booked or matched at 
the end of the epoch.

Order cancellation requests are processed alongside trade (market/limit) orders within the same epoch since 
a cancellation request is also treated as an order. However, from the user's perspective, canceling an order 
is as simple as clicking the cancel icon next to their booked order.

##### Matching

When the end of an epoch is reached, the orders it includes are then matched with the orders that are already 
on the book. A key concept of DCRDEX order matching is a deterministic algorithm for shuffling the epoch orders 
so that it is difficult for a user to game the system. To perform the shuffling of the closed epoch prior to 
matching, clients with orders in the epoch must provide to the server a special value for each of their orders 
called a **preimage**, which must correspond to another value that was provided when the order was initially
submitted called the **commitment**. This is done automatically by Bison Wallet, requiring no action from the user.

If an order fails to match with another order, it will become either **booked** or **executed** with no 
part of the order filled. The [Your Orders](#your-orders) section displays the current status and remaining 
quantity of each of a user's orders. If an order does match with another trade order, the order status will become
**settling**, and atomic swap negotiation begins. A cancel order may also fail to match if another trade 
matches with the targeted order first, or it may match after the targeted order is partially filled in the same epoch.

##### Settlement

When maker orders (on the book) are matched with taker orders (from an epoch), the atomic swap sequence begins.
No action is required from either user during the process.

In the current atomic swap protocol, the **maker initiates** by broadcasting a transaction with a swap contract 
on the relevant asset network, and informing the server of the transaction and the full contract. 
The server audits the contract, and if it is successfully validated, the information is relayed to the
taker, who independently audits the contract to ensure it meets their expectations. 
The transaction containing the maker's swap contract must then be mined and reach the
**swap confirmation requirement**, which is also a market setting. For example, Bitcoin might 
require 3 confirmations while other chains like Litecoin might be considerably more. 

When the required number of confirmations is reached, the **taker participates** by broadcasting a transaction 
with their swap contract and informing the server. Again, the server and the counterparty audit the contract 
and wait for that asset's swap confirmation requirement. When the required confirmations are reached, 
the **maker redeems** the taker's contract  and informs the server of the redemption transaction.
This is the end of the process for the maker, as the redemption spends the taker's contract, paying to an 
address controlled by the maker. The server relays the maker's redeem data to the taker, and the 
**taker redeems** immediately, ending the swap.


##### Revoked Matches

While the atomic swap process requires no party to trust the other, a swap may be forced into an alternate path 
ending in one or both users refunding themselves by spending their own contract after the lock time expires. 
This happens when one of the parties fails to act in the expected time frame, an inaction timeout. 
When an inaction timeout occurs the following happens:

* The match is revoked, and both parties are notified.
* The at-fault user has their order revoked (if it was partially filled and still booked) and is notified.
* The at-fault user has their score adjusted according to type of match failure. See below for descriptions 
of each type and the associated user score adjustments.

The general categories of match failures are:

* **NoMakerSwap:** A match is made, but the maker does not initiate the swap. No transactions are created in this case.
* **NoTakerSwap:** The maker (initiator) broadcasts their swap contract transaction and informs the server, 
but the taker (participant) fails to broadcast their swap contract and inform the server. 
The maker will automatically refund their contract when it expires after 20 hrs.
* **NoMakerRedeem**: The taker broadcasts their swap and informs the server, but the maker does not redeem it. 
The taker will refund when their contract expires after 8 hrs. Note that the taker's client begins watching for 
an unannounced redeem of their contract by the maker, which reveals the secret and permits the taker to redeem 
as well, completing the swap although in a potentially extended time frame.
* **NoTakerRedeem:** The maker redeems the taker's contract and informs the server, but the taker fails to redeem
the maker's contract even though they can do so at any time. This case is not disruptive to the counterparty, and 
is only detrimental to the takers, so it is of minimal concern.

**NOTE:** The order remaining/filled amounts are reduced at match time, even if a portion of the order was 
matched but not settled.

### Trading Tier

The trading tier for the associated DCRDEX server account on the selected market can be viewed by
clicking the `Show Trading Tier Info` button.

<img src="./images/using-bison-wallet/trade-tradingtier-1.png" width="1200" alt="">


<img src="./images/using-bison-wallet/trade-tradingtier-2.png" width="400" alt="">

* **Parcel Size:** A server-side configurable parameter on DCRDEX, set individually for each market. 
It defines the number of [lots](#lot-size) a user can trade based on their trading tier. 
In markets with low-fee assets, lot sizes may be very small, resulting in a larger parcel size. 
Conversely, markets with high-fee assets generally have larger lot sizes, where a smaller parcel 
size may be more appropriate.
* **Trading Tier:** Reflects your account's current actual trading tier with the DCRDEX server,
determined based on your active [bonds](./Bison%20Wallet%20Setup%20Guide.md#fidelity-bonds) 
and [reputation score](#reputation-score).
When your trading tier falls below 1, your booked orders will be revoked.
* **Trading Limits:** The maximum number of lots you can trade in the selected market, 
calculated based on the market’s parcel size and your actual trading tier.
* **Current Usage:** Shows the proportion of trading limits used. The DCRDEX server tracks usage 
across all markets, assessing trading limits globally for each account.

### Reputation

The reputation score for the associated DCRDEX server account on the selected market 
can be viewed by clicking the **Show Reputation** button.

<img src="./images/using-bison-wallet/trade-reputation-1.png" width="1200" alt="">


<img src="./images/using-bison-wallet/trade-reputation-2.png" width="400" alt="">

Read more about reputation in the [managing your DCRDEX accounts](#managing-your-dcrdex-accounts)
section of this wiki.

### Your Orders

This section show your recent orders for the selected market.

<img src="./images/using-bison-wallet/trade-yourOrders-1.png" width="1200" alt="">

Clicking each order will expand it to display additional information. 
If an order is still in booked status, ti can be cancelled by the 
<img src="./images/using-bison-wallet/button-cancel.png" width="20" alt=""> button, 
while the [Order Details](#order-details-view) view can be accessed by clicking
the <img src="./images/using-bison-wallet/button-link.png" width="20" alt=""> button.

<img src="./images/using-bison-wallet/trade-yourOrders-2.png" width="400" alt="">

* **Type:** The type of order. "limit", "market", or "cancel".
* **Side**: buy or sell.
* **Status:** The status of the order: epoch, booked, executed, canceled, or revoked.
Read more about status in the [Order Details View](#order-details-view) section of this wiki.
* **Age:** The time that this order has been active in human readable form.
* **Quantity:** The amount being traded.
* **Filled:** The order quantity that has been matched.
* **Settled:** The sum quantity of all completed matches.

### Recent Matches

This section displays a feed of recent matched orders for the selected market, 
indicating the rate and quantity of each match.

<img src="./images/using-bison-wallet/trade-recentmatches.png" width="1200" alt="">

---

# Order History

The Order History can be accessed by clicking the hamburger menu in the [header](#header).

<img src="./images/using-bison-wallet/header-hamburger.png" width="400" alt="">

The Order History view displays summary information for each of your previously submitted orders
across any connected DCRDEX servers. Filtering options are available on the left side
of the screen. The [Order Details](#order-details-view) view can be opened by clicking
the <img src="./images/using-bison-wallet/button-link.png" width="20" alt="">
button on any order. 

<img src="./images/using-bison-wallet/orderhistory-view.png" width="1200" alt="">

The Order History view provides access to the functionality to export all of your trade information 
in CSV format and delete your archived trade data via the **Other Actions** section in the bottom
left of the screen.

---

# Order Details View

The order details view displays all the information pertaining to a specific order.

<img src="./images/using-bison-wallet/order-view.png" width="1200" alt="">

* **Exchange:** DCRDEX server where the order was submitted.
* **Market:** the market where the order was submitted.
* **Type:** [type of order](#order-types) submitted.
* **Status:** Indicates the current status of the order, the [Trade Execution](#trade-execution) 
 section provides further information on what occurs, as an order is booked, matched and settled.
  * **Epoch:** order has been received and validated by the DCRDEX server but not processed yet
  by the epoch order matcher.
  * **Booked:** order has been placed in the book, including partially filled orders.
  * **Executed:** orders that have been successfully matched and removed from the book.
  Including the following scenarios:
    * Completely filled limit or market order.
    * Partially filled market buy order.
    * Cancelled by the client, in the case of *Cancel Orders*.
  * **Cancelled:** orders that were on the book but were cancelled by the client.
  * **Revoked:** Order revoked due to infringement of server policy. This includes
  limit orders that were matched but failed to swap.
* **Offering:** Amount the of funds the user is exchanging.
* **Asking:** Amount the of funds the user is expecting in return.
* **Rate:** Effective exchange rate.
* **Filled:** Percentage of the order has been [matched](#matching).
* **Settled:** Percentage of the order has been [settled](#settlement).
* **Fees:** The realized fees of the trade.
* **Age:** Time when the order was initially submitted.

Each match associated with the order is listed under the **Matches** section, with links to
the relevant blockchain explorers for each associated transaction.

<img src="./images/using-bison-wallet/order-view-matches.png" width="1000" alt="">

* **Match ID:** unique identifier for each match.
* **Status:** current status of a match, the [settlement](#settlement) section
details the process an order goes through once it's been matched:
  * Newly Matched.
  * Maker Swap Sent.
  * Taker Swap Sent.
  * Redemption Sent.
  * Revoked.
  * Refund Pending.
  * Refunded.
  * Redeem Pending.
  * Redemption Confirmed.
* **Time:** the match time. 
* **Rate:** exchange rate for the match.
* **Side:** Maker or Taker.
* **Order Portion:** Percentage of the order that is covered by this match.
* **Maker Swap:** Swap transaction broadcast by the maker.
* **Taker Swap:** Swap transaction broadcast by the taker.
* **Maker Redemption:** Redemption transaction broadcast by the maker.
* **Taker Redemption::** Redemption transaction broadcast by the taker.
* **Funding Coins:** The UTXO or address with the funding for this match.

---

# Market Making

TBD

---

# Notifications Panel

The notifications' panel can be opened from the [header](#header).

<img src="./images/using-bison-wallet/header-notifications.png" width="400" alt="">

## Notifications Tab

The notifications tab displays important updates, alerts, and other actionable information related 
your wallets, transaction and DCRDEX accounts.

<img src="./images/using-bison-wallet/notifications-note.png" width="400" alt="">

## Recent Activity Tab

The Recent Activity tab displays lower severity notifications that are not persistent across sessions. 

<img src="./images/using-bison-wallet/notifications-poke.png" width="400" alt="">

---

# Settings Panel

The Settings can be accessed by clicking the hamburger menu in the [header](#header).

<img src="./images/using-bison-wallet/header-hamburger.png" width="400" alt="">

The Settings panel is where you can change Bison Wallet from dark to light mode,  
customize Fiat Exchange rate sources and configure desktop notifications.

<img src="./images/using-bison-wallet/settings-panel.png" width="400" alt="">

You can also view your application seed, change your passphrase and
[manage your DCRDEX accounts](#managing-your-dcrdex-accounts) from the
Settings Panel.

## Adding a new DCRDEX Server

DCRDEX Servers can be added ocated in the `Registered Dexes` section of the 
[Settings Panel](#settings-panel).

<img src="./images/using-bison-wallet/settings-addServer.png" width="400" alt="">

The `Add a DCRDEX Server` form will be displayed. Enter the address a known DCRDEX server 
that you would like to use, and select the  associated TLS file after clicking on `add a file`,
then click `Submit`.

<img src="./images/using-bison-wallet/settings-addServer2.png" width="400" alt="">

**NOTE:** If you just want to view the markets without being able to trade, 
check the "No account" box. You will have an opportunity to create an identity later, but 
if you are ready to trade follow the 
[creating a DCRDEX Server account](./Bison%20Wallet%20Setup%20Guide.md#creating-a-dcrdex-server-account)
guide. If you already had an account with the newly added server, it'll be automatically discovered 
and enabled, but you'll need to create fidelity bonds to enable trading with your account.

## Managing your DCRDEX Accounts

Account Management is located in the `Registered Dexes` section of the 
[Settings Panel](#settings-panel).

<img src="./images/using-bison-wallet/settings-registeredDEX.png" width="400" alt="">


Clicking on a registered server will open the Account Management panel.
In this example, it will be `dex.decred.org:7232 ⚙️`

<img src="./images/using-bison-wallet/settings-manageAccount.png" width="400" alt="">

* **Account ID:** your account identifier on the DCRDEX server.
* **Target Tier:**  This is the target account tier you wish to maintain. 
This is set to zero when **Auto Renew** is disabled.
* **Actual Tier:** Reflects your account's current actual trading tier with the DCRDEX server,
determined based on your active [bonds](./Bison%20Wallet%20Setup%20Guide.md#fidelity-bonds) 
and [reputation](#reputation-score) score.
* **Penalties:** the number of tiers that are currently revoked due to low user score.
* **Bonds Pending Refund:** expired bonds that are pending a refund transaction.
* **Auto Reneww:** enable automatic bond renewal for the selected target tier.
* **Penalty Comps:** enable posting additional bonds to offset penalized tiers.
* **Reputation:** current [reputation](#reputation-score) score for the associated DCRDEX server account.

### Changing Trading Tier

Increasing your tier enables trading of larger quantities at a time. A higher tier also 
increase your capacity for violations before trading privileges are completely suspended.
Trading limits are also increased as you establish [reputation](#reputation-score) by engaging 
in normal trading activity and successfully completing matches.

<img src="./images/using-bison-wallet/settings-changeTier.png" width="400" alt="">

Increasing your tier will require locking additional funds in a
[fidelity bond](./Bison%20Wallet%20Setup%20Guide.md#fidelity-bonds), while lowering it 
will reduce the amount required to renew your tier once the current bonds expire.

### Reputation Score

Users are incentivized to respond with their preimage for their submitted orders and to complete 
swaps as the match negotiation protocol specifies. If they fail to act as required, their account
will be penalized, with trading privileges eventually being completely suspended after multiple
[revoked matches](#revoked-matches).

A suspended account will require time-locking additional funds on a new
[fidelity bond](./Bison%20Wallet%20Setup%20Guide.md#fidelity-bonds) to offset penalized tiers.
The DCRDEX scoring system has been designed to balance the need to deter intentional disruptions with the 
reality of unreliable consumer networks and other such technical issues.

Your reputation score increases by successfully completing trades.
Misbehaviour and failure to act on a trade will penalize your score depending on the type of match failure:

| Action             | Score Penalty | Notes                                               |
|--------------------|---------------|-----------------------------------------------------|
| No Redeem as Taker | - 1           | Counterparty not affected, no stuck funds.          |
| No Swap as Maker   | - 4           | Book spoof, taker need snew order. No locked funds. |
| Excessive Cancels  | - 5           |                                                     |
| No Redeem as Maker | - 7           | Taker has funds stuck for 8 hours in contract.      |
| No Swap as Taker   | - 11          | Maker funds stuck for 20 hours in contract.         |

### Export DCRDEX Account

While Bison Wallet's native wallets can be restored from the application's seed,
the DCRDEX server accounts bonds need to be backed up separately. This is done by
navigating to each registered server's [Account Management](#managing-your-dcrdex-accounts)
panel and clicking the `Export Account` button.

<img src="./images/using-bison-wallet/settings-exportAccount.png" width="400" alt="">

Select the path where you want to save the `.json` file. Make sure to
keep your exported account file safe.

### Import DCRDEX Account

An exported account can be imported by navigating to the [settings panel](#settings-panel)
and clicking the `Import Account` button.

<img src="./images/using-bison-wallet/settings-importAccount.png" width="400" alt="">

Choose the exported DEX account `.json` file by clicking on `load from file`, and then click
`Authorize Import`.

<img src="./images/using-bison-wallet/settings-importAccountAuthorize.png" width="400" alt="">

# Troubleshooting

## Location of Application and Log files

The main location for Bison Wallet data files is OS-dependent:

| OS      | Bison Wallet Path                        |
|---------|------------------------------------------|
| Windows | ``%LocalAppData%/Dexc/``                 |
| macOS   | ``~/.dexc/``                             |
| Linux   | ``~/Library/Application\ Support/Dexc/`` |

There are different log files which may be reviewed when troubleshooting a problem:

| Log               | Location                                             |
|-------------------|------------------------------------------------------|
| Main application  | ``mainnet/logs/dexc.log``                            |
| Native DCR wallet | ``mainnet/assetdb/dcr/mainnet/spvlogs/neutrino.log`` |
| Native BTC wallet | ``mainnet/assetdb/btc/mainnet/logs/neutrino.log``    |
| Native LTC wallet | ``mainnet/assetdb/ltc/mainnet/logs/neutrino.log``    |

## Native Wallets

### Rescanning

_**NOTE:** This section of the is only applicable to Decred, Bitcoin and Litecoin wallets._

In rare circumstances, your wallet may need to rescan the blockchain for missed transactions. 
This is a process that can take several hours, depending on the number of transactions in the wallet.
To rescan the wallet, open the [wallet settings](#wallet-settings) dialog and click the `Rescan` button. 

<img src="./images/using-bison-wallet/wallets-settings-rescan.png" width="400" alt="">

You will a message with a green check icon if the rescan was successfully initiated.

<img src="./images/using-bison-wallet/wallets-settings-rescan-running.png" width="400" alt="">

### Recovery

_**NOTE:** This section of the is only applicable to Neutrino based wallets like Bitcoin and Litecoin._

If a neutrino wallet is corrupted, the [dexc.log](#location-of-application-and-log-files) may have a message
similiar to:

``
[ERR] CORE: Unable to connect to btc wallet (start and sync wallets BEFORE starting dex!): 
connectWallet: failed to connect btc wallet: connect failure: wallet not found
``

Note `btc` in the above message, and `wallet not found`. 
This may also say something about db corruption, or similar errors, which may also be addressed by
recovering the wallet.

In this case, the [Wallet View](#wallet-view) will still show the BTC wallet since it was previously 
configured, but it will not be synchronized and cannot be unlocked or connected.

<img src="./images/using-bison-wallet/wallets-settings-recover-wallet.png" width="550" alt="">

To recover the wallet, open the [wallet settings](#wallet-settings) for the affected wallet, and click the 
`Recover` button:

<img src="./images/using-bison-wallet/wallets-settings-recover.png" width="400" alt="">

A warning will appear indicating what actions to expect, click ``Submit``.

<img src="./images/using-bison-wallet/wallets-settings-recover-warning.png" width="400" alt="">

Once hte recovery process has completed, the wallet will be re-created and start
synchronizing:

<img src="./images/using-bison-wallet/wallets-settings-recovered.png" width="550" alt="">

### Forced Rescan

_**NOTE:** The recommended procedure for rescanning is through the [Wallet Settings](#wallet-settings)
as described in the [Rescanning](#rescanning) section of this wiki._

**IF** you wish to force a rescan, you can do so by following these steps:

1. Delete the wallet.db file in the `assetdb/btc/mainnet/` (for mainnet) folder as described at the end 
of the previous section.  Start DEX and log in. Follow the instructions in 
[recovery section](#recovery) to reinitialize the wallet and begin a resync.
2. OR (**safest option**) use the `dropwtxmgr` tool on that wallet.db file.  
See the instructions in <https://github.com/btcsuite/btcwallet/blob/master/docs/force_rescans.md>. 
You will build that tool as described there and then run it on DEX's btc wallet.db. For example `dropwtxmgr --db ~/.dexc/mainnet/assetdb/btc/mainnet/wallet.db`.  When you start DEX and login again, it will begin to rescan the wallet.


### Full Reinitialize

_**NOTE:** The recommended procedure for recovery is through the [Wallet Settings](#wallet-settings)
as described in the [Recovery](#recovery) section of this wiki._

In addition to reinitializing or rescanning the wallet.db files, you may also remove all of the chain data 
files to force resynchronization of all blockchain data used by the neutrino service that powers the wallet. 
To do this, shutdown Bison Wallet and delete all the files in `assetdb/btc/mainnet/` (for mainnet BTC), 
including `neutrino.db`, `reg_filter_headers.bin`, `block_headers.bin`, and `wallet.db`.  
You may keep `peers.json` to help with bootstrapping when you restart, but it may be deleted too.

Next, start Bison Wallet and go to the Wallet view, open [wallet settings](#wallet-settings) for the 
affected wallet, and click `Recover` after ensuring it is currently showing the `Native` wallet option.
