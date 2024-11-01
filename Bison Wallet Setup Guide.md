_Last updated for Bison Wallet v1.0.0._

---
# Download and Install

The latest version of Bison Wallet can be downloaded from https://dex.decred.org.

<br>

> [!NOTE]
> We recommend you also verify that your download hash matches the hash 
in the DCRDEX releases manifest. For detailed instructions, read about 
[Verifying Binaries](https://docs.decred.org/advanced/verifying-binaries/)
 in the Decred Documentation.

<br> 

You will need to visit the [releases](https://github.com/decred/dcrdex/releases) page 
to download the manifest and manifest signature:

```
bisonw-v1.0.0-manifest.txt
bisonw-v1.0.0-manifest.txt.asc
```

## Bison Wallet Desktop

``bisonw-desktop`` is the Desktop version of Bison Wallet. This version is a self-contained 
application,  making it the preferred option for new users.


<details>
<summary><b>Windows</b></summary> 

1. Download the Windows installer ``bisonw-desktop-windows-amd64-v1.0.0.msi``.

2. Double click the installer and follow the instructions.

3. The installer adds a shortcut to Bison Wallet on your Start Menu.

</details>
<details>
<summary><b>macOS</b></summary> 

1. Download the ``bisonw-desktop-darwin-amd64-v1.0.0.dmg`` file.

2. Double click the ``bisonw-desktop-darwin-amd64-v1.0.0.dmg` file to mount the disk image.

3. Drag the ``bisonw-desktop.app`` file into the link to your Applications folder within the 
disk image.

</details>
<details>
<summary><b>Linux (Debian / Ubuntu)</b></summary> 

1. Download the ```bisonw-desktop-linux-amd64-v1.0.0.deb``` file.

2. Open a terminal in the extracted folder and run the command 
```dpkg -i ./bisonw-desktop-linux-amd64-v1.0.0.deb```.

3. Bison Wallet can then be launched from the applications menu.

Once the installation has completed, `Bison Wallet Desktop` can be launched from
the shortcut added to the Start/Application menu. A new window will appear once the 
application starts. 

</details>

The [Setup Bison Wallet](#setup-bison-wallet) section of this wiki will guide you
through the Bison Wallet quick configuration wizard.

## Bison Wallet CLI

``bisonw`` is the command line version of Bison Wallet. This version provides access to several
optional parameters for more advanced users, a web browser is required to access the 
graphical user interface (GUI).

<details>
<summary><b>Windows</b></summary> 

1. Download the ``bisonw-windows-amd64-v1.0.0.zip`` file.

2. Navigate to the download location and extract ``bisonw-windows-amd64-v1.0.0.zip``.

3. The extracted files include an executable named ``bisonw``.

</details>
<details>
<summary><b>macOS</b></summary> 

1. Download the ``bisonw-darwin-amd64-v1.0.0.tar.gz`` file.

2. Navigate to the download location and extract ``bisonw-darwin-amd64-v1.0.0.tar.gz``.

3. The extracted files include an executable named ``bisonw``.

4. Open a terminal in the extracted folder and run the command ```chmod u+x bisonw``.

5. Bison Wallet can then be launched from the terminal using the command ``./bisonw``.

</details>
<details>
<summary><b>Linux</b></summary> 

1. Download the ``bisonw-linux-amd64-v1.0.0.tar.gz`` file.

2. Navigate to the download location and extract ``bisonw-linux-amd64-v1.0.0.tar.gz``.

3. The extracted files include an executable named ``bisonw``.

4. Open a terminal in the extracted folder and run the command ``chmod u+x bisonw``.

5. Bison Wallet can then be launched from the terminal using the command ``./bisonw``.

</details>

Once the installation has completed, `Bison Wallet CLI` can be launched from a terminal 
using the command ``./bisonw`` from within the folder where it was extracted. Once initial 
configuration has completed, the following message will appear in the terminal:

```
2024-10-15 10:38:04.710 [INF] WEB: Web server listening on 127.0.0.1:5758 (https = false)

        ****  OPEN IN YOUR BROWSER TO LOGIN AND TRADE  --->  http://127.0.0.1:5758  ****

```
Open any web browser to the link shown by the application. 
The [Setup Bison Wallet](#setup-bison-wallet) section of this wiki will guide you
through the Bison Wallet quick configuration wizard.


## Building from Source

### Dependencies

1. [Go 1.19 or 1.20](https://golang.org/doc/install)
2. (optional) [Node 18 or 20](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) 
is used to bundle resources for the browser interface. It's important to note that Bison Wallet has no 
external JavaScript dependencies. The client doesn't import any Node packages. We only use Node to lint 
and compile our own JavaScript and css resources. This build step is not required if building from a 
release branch such as `release-v1.0`.
3. At least 2 GB of available system memory.

### Building

**Build the web assets** from *client/webserver/site/*.

**If building from the `master` branch,** bundle the CSS and JavaScript with Webpack:

```sh
npm clean-install && npm run build
```

**Build and run the client** from *client/cmd/bisonw*.

```sh
go build
./bisonw
```
Once initial configuration has completed, the following message will appear 
in the terminal:

```
2024-10-15 10:38:04.710 [INF] WEB: Web server listening on 127.0.0.1:5758 (https = false)

        ****  OPEN IN YOUR BROWSER TO LOGIN AND TRADE  --->  http://127.0.0.1:5758  ****

```
Open any web browser to the link shown in the terminal. 
The [Setup Bison Wallet](#setup-bison-wallet) section of this wiki will guide you
through the Bison Wallet quick configuration wizard.

## Docker

#### Build the docker image

```sh
docker build -t user/dcrdex -f client/Dockerfile .
```

#### Create docker volume

```sh
docker volume create --name=dcrdex_data
```

#### Run image

```sh
docker run -d --rm -p 127.0.0.1:5758:5758 -v dcrdex_data:/root/.bisonw user/dcrdex
```

Open `127.0.0.1:5758` in any browser, note that if the mapped address/port is different 
than above, this address may change. The [Setup Bison Wallet](#setup-bison-wallet) section of this 
wiki will guide you through the Bison Wallet quick configuration wizard.

<br>

---

# Setup Bison Wallet

Opening Bison Wallet for the first time will display the following prompt:

<img src="./images/setup-guide/new-password.png" width="1200" alt="">

Setting your new client application password and clicking `Submit` will generate a new wallet. 
You will use this password to perform all future security-sensitive client operations.

## Restore Existing Seed

From the `New Password` prompt, you can also restore an existing application seed by clicking
in the `Restoration Seed` button and entering the seed backup phrase in the 12 word format.

<img src="./images/setup-guide/restore-seed.png" width="1200" alt="">

If you have previously exported DCRDEX accounts that you wish to restore, refer to the
[Import DCRDEX Accounts](./Using%20BIson%20Wallet.md#import-dcrdex-account) section of this wiki.

<br>

## Quick Configuration

The Quick Configuration wizard lets you select which [native wallets](./Using%20BIson%20Wallet.md#native-wallet) 
to create, you can always create them later in the [Wallet](./Using%20BIson%20Wallet.md#wallet) tab.

<img src="./images/setup-guide/quick-configuration.png" width="1200" alt="">

The selected native wallets will be created and Bison Wallet will connect to the selected 
DCRDEX server when you submit the form.

<br>
<br>

  
> [!NOTE]
> If you encounter an error about not being able to connect to the selected DCRDEX 
server during the quick configuration, you can always manually add a DCRDEX server later through the settings
panel

<br>

  
## Backup Application Seed

Once the selected [native wallets](./Using%20BIson%20Wallet.md#native-wallet) have been created as part 
of the Quick Configuration wizard, a prompt will appear to backup your application seed. This seed is 
used to restore your DCRDEX accounts and any native wallets - so keep it safe. 

<img src="./images/setup-guide/backup-app-seed.png" width="1200" alt="">

<br>
<br>


> [!NOTE]
> If you skip this step now (not recommended), you can go to the Settings panel to
retrieve your application seed later.

<br>

<img src="./images/setup-guide/backup-app-seed-2.png" width="1200" alt="">

  
<br>
<br>


> [!CAUTION]
>This seed phrase is essentially the private key for your native wallets. 
You will be able to use this seed phrase to restore your private keys, transaction history, 
and balances using Bison Wallet on any computer. This ultimately means that anyone who knows your 
seed can use it to restore your private keys, transaction history, and balances to Bison Wallet 
on their computer without your knowledge. For this reason, it is of utmost importance to keep your 
seed phrase safe. Treat this seed the same way you would treat a physical key to a safe. 
If you lose your seed phrase, you permanently lose access to your wallet and all funds within it. 
It cannot be recovered by anyone, including the Bison Wallet developers. It is recommended you write 
it down on paper and store that somewhere secure.  If you decide to keep it on your computer, 
it would be best to keep it in an encrypted document (do not forget the password) in case the file 
or your computer is stolen.
> 
> _**DO NOT, UNDER ANY CIRCUMSTANCES, GIVE YOUR SEED TO ANYONE! 
NOT EVEN BISON WALLET OR DECRED DEVELOPERS!**_

<br>

  
## Wallet Synchronization

After the [Quick Configuration](#quick-configuration) wizard has been completed, the 
[Wallet](./Using%20BIson%20Wallet.md#wallet) view will be displayed, the Block Synch indicator 
 on each wallet shows the progress as each blockchain is synchronized.

<img src="./images/setup-guide/wallets-1.png" width="1200" alt="">

## Creating a DCRDEX Server account

Clicking the `Trade` button in the header will navigate to the [Trade](./Using%20BIson%20Wallet.md#trade) view.
The available markets on the connected DCRDEX servers are listed on the left side of the screen.

<img src="./images/setup-guide/trade-1.png" width="1200" alt="">

An account can be created with the respective server by clicking the `Create Account` button
on the top right of the screen. 

<img src="./images/setup-guide/trade-2.png" width="1200" alt="">

This will open the `Select Bond Asset` prompt.

<img src="./images/setup-guide/bond-1.png" width="1200" alt="">

### Fidelity Bonds

A fidelity bond are funds that are temporarily locked in an on-chain contract,
which is only redeemable by the user who posted the bond after a certain time.
Fidelity Bonds act as an incentive good behaviour on the DCRDEX servers and are required for
creating an account on every server. 

#### Pre-paid Bonds

Pre-paid bonds are codes generated by the DCRDEX server operator to enable temporary
trading access for individual users, once the pre-paid bond has expired, the user
will have to post a bond to maintain their trading tier. Pre-paid bonds are available
upon request in our [Matrix](https://matrix.to/#/#dex:decred.org) and 
[Discord](https://discord.com/channels/349993843728449537/454306570180886530) channels.

Once the bond asset is selected, a prompt to select the 
[Trading Tier](./Using%20BIson%20Wallet.md#changing-trading-tier) will appear.
Increasing your tier enables trading of larger quantities at a time. A higher tier also 
increase your capacity for violations before trading privileges are completely suspended.

Trading limits are also increased as you establish 
[reputation](./Using%20BIson%20Wallet.md#reputation-score) by engaging 
in normal trading activity and successfully completing matches.

<img src="./images/setup-guide/bond-2.png" width="1200" alt="">

Clicking the `Submit` button display a new prompt indicating the requirements for submitting 
a bond with the selected asset. The synchronization status and available funds, along with 
a deposit address for the selected bond asset. 

This is your own wallet, and you can send as much as you like to it since only the amount 
required for the bond will be spent in the next step. The remaining amount, minus a small 
reserve for future bond transactions, will be in your available balance. 

For example, you can send yourself 5 DCR and only the required amount 
(0.10 DCR in the case pictured above) will be spent to create the bond in the next step,
with an equivalent amount plus fees in reserves. The remainder goes to your available balance, 
which can then be traded, sent, or simply held in the wallet.

<img src="./images/setup-guide/bond-3.png" width="1200" alt="">

Once the wallet has synchronized and sufficient funds are available, a prompt will appear
to confirm the selected bond options.

<img src="./images/setup-guide/bond-4.png" width="1200" alt="">

Clicking the `Submit` button will temporarily lock the specified funds in a fidelity bond
contract, these funds are only redeemable by you in the future. 

The trade view will be displayed once the form has been submitted. The status of the submitted
bond transaction will be indicated on the top right. The number of required confirmations will vary 
depending on the selected bond asset.

<img src="./images/setup-guide/bond-5.png" width="1200" alt="">

Once the bond transaction has been confirmed, the order submission section will be visible in the
top right of the markets tab.

<img src="./images/setup-guide/bond-6.png" width="1200" alt="">

<br>
<br>

> [!NOTE]
> It is recommended to export your DCRDEX account information whenever they are created since they are not 
automatically restored from just the application seed, refer to the 
[Export DCRDEX Account](Using%20BIson%20Wallet.md#export-dcrdex-account) section of this wiki for
more information.

<br>


---

Next Section: [Using Bison Wallet](./Using%20BIson%20Wallet.md)