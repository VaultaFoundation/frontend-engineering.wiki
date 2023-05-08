You can apply multiple modifiers to a single function by listing them one after another, separated by spaces. When multiple modifiers are used, they are applied in the order they are listed.

Here's an example of an ERC-721 contract that combines two custom modifiers, `onlyOwner` and `onlyWhileOpen`, for the `mintNFT` function:

```solidity
pragma solidity ^0.8.0;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/utils/Counters.sol";

contract MyNFT is ERC721, Ownable {
    using Counters for Counters.Counter;
    Counters.Counter private _tokenIds;

    uint256 public endTimestamp;

    constructor(uint256 duration) ERC721("MyNFT", "MNFT") {
        endTimestamp = block.timestamp + duration;
    }

    modifier onlyWhileOpen() {
        require(block.timestamp <= endTimestamp, "Minting period has ended");
        _;
    }

    function mintNFT(address recipient, string memory tokenURI) public onlyOwner onlyWhileOpen returns (uint256) {
        _tokenIds.increment();

        uint256 newItemId = _tokenIds.current();
        _safeMint(recipient, newItemId);
        _setTokenURI(newItemId, tokenURI);

        return newItemId;
    }
}
```

In this example, the `mintNFT` function has both the `onlyOwner` modifier (from the `Ownable` contract) and the custom `onlyWhileOpen` modifier. The `onlyOwner` modifier ensures that only the contract owner can call the function, and the `onlyWhileOpen` modifier enforces the time constraint for minting. Both conditions must be met for the function to execute successfully.

When you apply multiple modifiers to a function, they are executed in the order they are listed. In this example, the `onlyOwner` modifier is executed first, followed by the `onlyWhileOpen` modifier. If the first modifier's condition is not met, the transaction will be reverted, and the second modifier will not be executed.