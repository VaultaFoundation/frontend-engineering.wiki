The ERC-721 standard does not explicitly define a strict set of metadata fields. However, it suggests using a JSON schema for the metadata, which is also referred to as the ERC-721 Metadata JSON Schema. This schema includes some recommended fields to describe the NFT's attributes and properties:

1. **`name`**: A string representing the name or title of the NFT.
2. **`description`**: A textual description of the NFT, providing more context and details about it.
3. **`image`**: A URI pointing to a resource containing an image representing the NFT. The image should be in a widely supported format such as PNG, GIF, or JPEG.
4. **`attributes`** (optional): An array of objects describing additional attributes or properties of the NFT. Each object can contain properties such as `trait_type` (a descriptive name of the attribute), `value` (the attribute value), and `display_type` (how the attribute should be displayed).

It's important to note that developers can extend the metadata schema with custom fields to better suit their specific use cases. However, the above fields are commonly used and widely supported by wallets and platforms that interact with ERC-721 tokens. By following this schema, developers can ensure better interoperability and user experience across different services and applications.

A sample metadata JSON object might look like this:

```json
{
  "name": "My Awesome NFT",
  "description": "This NFT represents a unique digital artwork...",
  "image": "https://example.com/images/my-nft.png",
  "attributes": [
    {
      "trait_type": "Rarity",
      "value": "Legendary"
    },
    {
      "trait_type": "Color",
      "value": "Blue"
    }
  ]
}
```

The token URI in the ERC-721 smart contract should point to the location of this JSON file, allowing wallets and platforms to fetch and display the NFT's metadata.