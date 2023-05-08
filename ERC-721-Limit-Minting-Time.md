To limit the time an ERC-721 token is available, you can implement a time constraint in your smart contract. You can achieve this by setting an end timestamp and adding a modifier or a condition in the minting function to enforce the time restriction. Here's an example:

1. **Modify your smart contract:** Add a variable to store the end timestamp and a modifier to enforce the time restriction.

```solidity
pragma solidity ^0.8.0;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/utils/Counters.sol";

contract TimeLimitedNFT is ERC721 {
    using Counters for Counters.Counter;
    Counters.Counter private _tokenIds;

    uint256 public endTimestamp;

    constructor(uint256 duration) ERC721("TimeLimitedNFT", "TLNFT") {
        endTimestamp = block.timestamp + duration;
    }

    modifier onlyWhileOpen() {
        require(block.timestamp <= endTimestamp, "Minting period has ended");
        _;
    }

    function mintNFT(address recipient, string memory tokenURI) public onlyWhileOpen returns (uint256) {
        _tokenIds.increment();

        uint256 newItemId = _tokenIds.current();
        _safeMint(recipient, newItemId);
        _setTokenURI(newItemId, tokenURI);

        return newItemId;
    }
}
```

In this example, the constructor takes a `duration` argument that specifies the time (in seconds) during which the token minting is available. The `endTimestamp` is set accordingly. The `onlyWhileOpen` modifier checks whether the current time is within the allowed minting period, and if not, it reverts the transaction with an error message.

2. **Deploy the smart contract:** When deploying the smart contract, you need to provide the duration for which the token minting should be allowed. For example, to allow minting for 30 days, you can set the duration to `30 * 24 * 60 * 60` seconds.

With these changes, the minting function `mintNFT` can only be called successfully within the specified time frame. After the end timestamp is reached, any attempts to mint new tokens will result in a transaction revert with the error message "Minting period has ended."

Remember to test your smart contract thoroughly before deploying it to the mainnet to ensure the time limitation works as expected.