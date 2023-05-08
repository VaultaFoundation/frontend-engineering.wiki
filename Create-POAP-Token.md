## Project Notes
- [Requirements for POAP](requirements-first-poap)
- [Tech Notes](tech-notes-first-poap)
- [Diagrams](https://lucid.app/lucidspark/786adce6-0ab3-4323-8ff2-9fecd7ee0d76/edit?beaconFlowId=42B3EF4425EDAC86&invitationId=inv_15c6dd2e-8db9-42d1-9465-0669a3196d1f&page=0_0#)

## What is POAP
POAP, which stands for Proof of Attendance Protocol, uses the ERC-721 standard. ERC-721 is a token standard on the Ethereum blockchain specifically designed for non-fungible tokens (NFTs). These tokens are unique and indivisible, which makes them suitable for representing ownership or proof of attendance for events or experiences.

## Overview
**Goal:** To build a website that issues ERC-721 tokens to only meeting or event attendees
We will need to create a system that verifies attendance and then interacts with the ERC-721 smart contract to mint tokens for verified attendees. Here's a high-level overview of the process:

1. **Create an ERC-721 smart contract:** Develop an ERC-721 smart contract that supports minting tokens with the necessary metadata. You can use OpenZeppelin's ERC-721 implementation as a base.
2. **Deploy the smart contract:** Deploy the smart contract to the Ethereum network (either mainnet or testnet) and note the contract address and ABI (Application Binary Interface).
3. **Develop a web application to issue tokens:** Build a web application using our new Frontend Engineering Application Template. The application should include a user authentication or registration system to identify meeting attendees.
   - Integrate a JavaScript library Ethers.js into your web application to interact with your smart contract
   - Connect user wallets (e.g., MetaMask) to your application to receive view ERC-721 tokens.
   - Make call to mint tokens for verified attendees. Use Ethers.js to call the minting function of the smart contract
       - pass in the attendee's Ethereum address as the recipient
       - create meta data and store it off chain 
       - associate the specific meta-data URL with a specific token
4. **Display user tokens:** Use the web application to fetch and display the ERC-721 tokens held by the user. You can show token details, images, and other metadata fetched from the smart contract and token URIs.

#### Minting Tokens
Calling the minting function of the smart contract, will mint an ERC-721 token and transfer it to the user's wallet. The web application will need to generate meta-data, an associated URL, and store that meta data off chain. The URL will be associated with specific token. Later on that URL will be used to retrieve the meta-data specific to that token in a JSON format. See [ERC-721 Metadata JSON Schema](ERC-721-Metadata-Schema)

#### Verify Attendance 
It is important to implement a method to verify that a user has attended the meeting or event. This can be done in various ways, such as:
   - Using a unique code provided to attendees during the meeting.
   - Requiring attendees to log in to the website during the meeting and registering their presence.
   - Integrating with a third-party service that tracks attendance (like Zoom, Google Meet, or Microsoft Teams).

## ERC-721 Smart Contracts
- [How To Create a ERC-721 Contract](How-To-Create-ERC-721) 
   - [What does `_safeMint` function do](Explain-Safe-Mint)
   - [What does `_setTokenURI` function do](Explain-Set-Token-URL)
   - [ERC-721 Metadata JSON Schema](ERC-721-Metadata-Schema)
   - [Limit Minting Time Window](ERC-721-Limit-Minting-Time)
   - [Only Ownable Modify to Limit Minting](only-ownable-contract-modifier)
   - [Multiple Modifiers on a Smart Contract](example-contract-multiple-modifiers)

## Web App To Issue Tokens
- [Minting Tokens From Web App](webapp-minting-tokens)