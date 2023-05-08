The `_safeMint` function in ERC-721 is an internal function provided by the OpenZeppelin implementation of the standard. Its purpose is to safely mint a new token and assign it to a specified address while checking for potential issues, such as whether the recipient address can properly handle ERC-721 tokens.

Here's an overview of what the `_safeMint` function does:

1. Checks if the recipient is a valid address and not the zero address (0x0). Minting tokens to the zero address is not allowed.
2. Ensures that the token with the given ID does not already exist. Each token ID should be unique in the ERC-721 standard.
3. Assigns the new token to the recipient address and updates the token's ownership information.
4. Calls the `_checkOnERC721Received` function, which checks if the recipient is a smart contract. If it is, the function ensures that the contract implements the `onERC721Received` function according to the ERC-721 standard. This helps prevent tokens from being sent to contracts that cannot handle them, thus reducing the risk of tokens being accidentally lost or locked in a contract.

Using `_safeMint` instead of a regular minting function is a good practice because it incorporates essential safety checks to ensure that the newly minted tokens are correctly assigned and handled by the recipient address.