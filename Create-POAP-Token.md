## What is POAP
POAP, which stands for Proof of Attendance Protocol, uses the ERC-721 standard. ERC-721 is a token standard on the Ethereum blockchain specifically designed for non-fungible tokens (NFTs). These tokens are unique and indivisible, which makes them suitable for representing ownership or proof of attendance for events or experiences.

## Overview
**Goal:** To build a website that issues ERC-721 tokens to only meeting attendees
We will need to create a system that verifies attendance and then interacts with the ERC-721 smart contract to mint tokens for verified attendees. Here's a high-level overview of the process:

1. **Create an ERC-721 smart contract:** Develop an ERC-721 smart contract that supports minting tokens with the necessary metadata. You can use OpenZeppelin's ERC-721 implementation as a base.
2. **Deploy the smart contract:** Deploy the smart contract to the Ethereum network (either mainnet or testnet) and note the contract address and ABI (Application Binary Interface).
3. **Develop a web application:** Build a web application using our new Frontend Engineering Application Template. The application should include a user authentication or registration system to identify meeting attendees.
4. **Verify attendance:** Implement a method to verify that a user has attended the meeting. This can be done in various ways, such as:
   - Using a unique code provided to attendees during the meeting.
   - Requiring attendees to log in to the website during the meeting and registering their presence.
   - Integrating with a third-party service that tracks attendance (like Zoom, Google Meet, or Microsoft Teams).
5. **Integrate Web3.js or Ethers.js:** Integrate a JavaScript library such as Web3.js or Ethers.js into your web application to interact with the Ethereum network and your smart contract. Users will need to connect their wallets (e.g., MetaMask) to your application to receive the ERC-721 tokens.
6. **Mint tokens for verified attendees:** Once a user is verified as an attendee, use the Web3.js or Ethers.js library to call the minting function of your smart contract, passing the user's Ethereum address as the recipient. This will mint an ERC-721 token and transfer it to the user's wallet. This will also generate the meta-data JSON for the token, and store that meta-data off chain.
7. **Display user tokens:** Use the web application to fetch and display the ERC-721 tokens held by the user. You can show token details, images, and other metadata fetched from the smart contract and token URIs.

## ERC-721 Smart Contracts
- [How To Create a ERC-721 Contract](How-To-Create-ERC-721) 
   - [What does `_safeMint` function do](Explain-Safe-Mint)
   - [What does `_setTokenURI` function do](Explain-Set-Token-URL)
   - [ERC-721 Metadata JSON Schema](ERC-721-Metadata-Schema)
   - [Limit Minting Time Window](ERC-721-Limit-Minting-Time)
   - [Only Ownable Modify to Limit Minting](only-ownable-contract-modifier)
   - [Multiple Modifiers on a Smart Contract](example-contract-multiple-modifiers)