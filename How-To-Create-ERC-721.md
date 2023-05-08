To create an ERC-721 token, you'll need to write a smart contract in Solidity, the most popular programming language for Ethereum. Here's a step-by-step guide to help you create an ERC-721 token:

### 1. Install development tools:

- Install **Node.js**: [https://nodejs.org/en/download/](https://nodejs.org/en/download/)
- Install **Truffle**: Run `npm install -g truffle` in your command prompt or terminal.

### 2. Create a new Truffle project:

- Run `truffle init` in an empty folder where you want to create the project.

### 3. Install OpenZeppelin Contracts:

OpenZeppelin Contracts is a library for secure smart contract development, which includes an implementation of the ERC-721 standard.

- Run `npm install @openzeppelin/contracts` to install the library.

### 4. Write your ERC-721 token contract:

- Create a new file named `MyNFT.sol` in the `contracts` folder of your Truffle project.
- In `MyNFT.sol`, write the following code:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/utils/Counters.sol";

contract MyNFT is ERC721 {
    using Counters for Counters.Counter;
    Counters.Counter private _tokenIds;

    constructor() ERC721("MyNFT", "MNFT") {}

    function mintNFT(address recipient, string memory tokenURI) public returns (uint256) {
        _tokenIds.increment();

        uint256 newItemId = _tokenIds.current();
        _safeMint(recipient, newItemId);
        _setTokenURI(newItemId, tokenURI);

        return newItemId;
    }
}
```

This code creates a basic ERC-721 token contract named "MyNFT" with symbol "MNFT". The `mintNFT` function allows users to mint new NFTs with a specified `tokenURI` (metadata) for the recipient.

### 5. Compile the contract:

- Run `truffle compile` in the project folder to compile your smart contract.

### 6. Deploy the contract:

- Configure your Truffle project to connect to a test network like Ganache or a public testnet.
- Create a migration script in the `migrations` folder, like `2_deploy_contracts.js`, with the following content:

```javascript
const MyNFT = artifacts.require("MyNFT");

module.exports = function (deployer) {
  deployer.deploy(MyNFT);
};
```

- Run `truffle migrate` to deploy the contract.

### 7. Interact with the contract:

- You can use Truffle console or web3.js library to interact with your deployed ERC-721 token contract, mint new tokens, and perform other actions.

After completing these steps, you'll have a basic ERC-721 token contract deployed on the Ethereum network. You can further customize the contract to add additional functionality, such as requiring payments for minting or implementing access control. Remember to thoroughly test and audit your smart contract before deploying it on the mainnet.