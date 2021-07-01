### What is Dapparatus?
Dapparatus is the [Node-RED](https://nodered.org) dashboard & editor, contained by [Electron](https://electronjs.org), that comes with working [Stacks](https://stacks.co) integration examples.


***

### What is [Node-Red](https://nodered.org)?
Node-Red is Low-code programming for event-driven applications.

***
### What is [Electron](https://electronjs.org)?
Electron enables you to build cross-platform desktop apps with JavaScript, HTML, & CSS.

***
### What is [Bitcoin](https://bitcoin.org/en/bitcoin-paper)?
Bitcoin is a Peer-to-Peer Electronic Cash System.

***
### What is [Stacks](https://stacks.co)?
Stacks is a better internet, built on Bitcoin.

***
### What is STX?
STX is the Stacks native token, its the fuel that enables the layer of programmability built on top of the Bitcoin (BTC) blockchain.

***
### How does STX work with BTC?
Bitcoin is used as the settlement and security layer, and is the reserve asset of the Stacks network.

***
### What is Clarity?
A safe and predictable language for smart contracts.

***
### What is a Clarity Smart Contract?
A Clarity Smart Contract is a smart contract deployed to the Stacks blockchain, and thus by extension deployed to the Bitcoin Blockchain.

***
### What is a NFT?
A Non-Fungible Token (NFT) is a type of smart contract, that follows the [SIP-009 Standard](https://github.com/stacksgov/sips/blob/main/sips/sip-009/sip-009-nft-standard.md).

In short, NFT's enable content creators to mint content that is provable in origin and ownership (on Stacks), enabling new forms of monetization.

***
### What is a Fungible Token?
A Fungible Token (FT) is a type of smart contract, that follows the [SIP-010 Standard](https://github.com/stacksgov/sips/blob/hstove-feat/sip-10-ft/sips/sip-010/sip-010-fungible-token-standard.md) (still in the process of being ratified).

In short, FT's enable users to mint _custom tokens_ (on Stacks), that adhere to the logic of said smart contract.  

***
### I'm on Windows, How do I start to use Dapparatus?
1) make sure you have: https://nodejs.org/en/  (download & install the windows LTS version)
2) get gitbash setup: https://git-scm.com/downloads (download and install the windows version)
3) launch gitbash terminal and type in the following one at a time, let each one complete its thing:
4) `git clone https://github.com/cryptocracy/dapparatus.git`
5) `cd dapparatus`
6) `npm i -g yarn`
7) `yarn`
8) `yarn start`
9) Next, you should see simple Dashboard window with steps 1, 2, & 3, explaining the Import process.
10) press `CTRL + E` on your keyboard while that window is selected to open the Editor window.
11) while on the Editor window, navigate to the top right hamburger menu icon, click and goto Import.
12) Select the a File to Import, the file to select is the `dapparatus_beta.json`
13) Once Imported you should be ready start to #buidl

If you have feature requests or bugs to report, feel free open a issue on the repo (or ask in discord)