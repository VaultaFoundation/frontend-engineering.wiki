To limit ERC-721 token minting to authorized accounts, you can implement access control in your smart contract. One common approach is to use OpenZeppelin's `Ownable` contract, which provides basic authorization control allowing certain actions to be performed only by the contract owner. Alternatively, you can use the `AccessControl` contract for more fine-grained control over multiple roles.

Here's an example of how to use the `Ownable` contract to limit minting to the contract owner:


```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/utils/Counters.sol";

contract MyNFT is ERC721, Ownable {
    using Counters for Counters.Counter;
    Counters.Counter private _tokenIds;

    constructor() ERC721("MyNFT", "MNFT") {}

    function mintNFT(address recipient, string memory tokenURI) public onlyOwner returns (uint256) {
        _tokenIds.increment();

        uint256 newItemId = _tokenIds.current();
        _safeMint(recipient, newItemId);
        _setTokenURI(newItemId, tokenURI);

        return newItemId;
    }
}
```

In this example, we import the `Ownable` contract from OpenZeppelin and make our `MyNFT` contract inherit from both `ERC721` and `Ownable`. We then modify the `mintNFT` function by adding the `onlyOwner` modifier, which ensures that only the contract owner can call the function to mint new tokens.

3. **Deploy and test the smart contract:** Deploy the modified smart contract and test the `mintNFT` function to ensure that only the contract owner can mint new tokens, while other accounts receive an error.

If you require more advanced access control with multiple roles, you can use OpenZeppelin's `AccessControl` contract instead of the `Ownable` contract. This allows you to define custom roles, like "Minter", and grant or revoke these roles to different accounts as needed.