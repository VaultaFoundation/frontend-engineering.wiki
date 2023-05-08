The `_setTokenURI` function is an internal function of the ERC-721 standard called when minting a token. It is used to link a token ID to its metadata, making it accessible for off-chain applications and services that need to display or use the token's information (such as images, descriptions, or other attributes). The token URI often points to a JSON file stored on a decentralized storage system like IPFS or a centralized server.

Here's a summary of what the `_setTokenURI` function in the ERC-721 smart contract does does:

1. It takes two arguments: the token ID and the token URI. The token ID is a unique identifier for each token, and the token URI is a string containing the location of the token's metadata.
2. The function stores the token URI associated with the given token ID on chain.

Later on when a wallet called `tokenURI` they will pass in the specific token ID, to the smart contract, and get back a URL to the token meta-data. This URL is then used to access the meta-data.

