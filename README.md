# Dream NFT Marketplace

![Hero Section](screenshots/hero.png)

**Description:** `Dream NFT Marketplace` is an open NFT marketplace for buyers and sellers.

**Contracts:** /frontend/contracts/src

- `NFTsMarketplaceFactory.sol`
- `NFTsCollection.sol`

---

## Smart Contracts Working

1. **NFTsMarketplaceFactory.sol**: Allows users to create their own collection instances with their desired names and symbols. Only the collection owner can mint new NFTs, which buyers can later purchase through the `buy` function.

2. **NFTsCollection.sol**: Holds the NFTs created via the `NFTsMarketplaceFactory.sol`. Users can buy any NFT they are interested in, as long as it is available for sale and they provide the required ETH.

---

## Roles

1. **Marketplace owner:** Deploys the `NFTsMarketplaceFactory` and can withdraw the `3%` fee from each NFT purchase and collection sale.
2. **Collection owner:** Creates NFT collections, mints NFTs, and can list or delist any token from their collection. However, they cannot prevent the buying or selling of tokens once listed.
3. **User:** Buys NFTs using the `buy` function by paying the required amount of ETH.

---

## Policy

The `NFTsCollection` owner can delist any token from their collection at any time (for example, for reputation purposes). Delisted tokens will not be displayed on the client side. However, the collection owner cannot stop users from buying or selling NFTs unless they are the owner of that specific token.

---

## Revenue Model

`NFTsMarketplaceFactory` charges a `3%` fee on each NFT purchase, paid by the buyer. When a collection is sold, the same `3%` fee is charged on the `msg.value`.

---

## Audit & Security

- **Slither** – Static analysis tool for Solidity security
- **Aderyn** – Formal verification tool for smart contracts
- **Manual testing** – Extensive testing to ensure reliability and seamless UX

  - Reentrancy protection implemented via `ReentrancyGuard`.
  - Proper adherence to the Checks-Effects-Interactions (CEI) pattern.

---

## Supported Chains

- Sepolia
- Arbitrum
- Arbitrum Sepolia
- Avalanche Fuji
- Optimism
- Optimism Sepolia
- zkSync

## Developed With

- React.js
- Tailwind CSS
- Express.js and Node.js
- Zustand and Axios
- MongoDB and Cloudinary for data storage
- Reown AppKit for multi-wallet connection
- Pinata for IPFS NFT art storage
- Ethers.js for blockchain interaction
- Hardhat for smart contract deployment
- Foundry for smart contract testing

## Features

### 1) Create Collection

![Hero Section](screenshots/create-collection.png)
_Creating Collection for NFTs._

---

### 2) Explore Collections and NFTs

![Explore](screenshots/explore.png)
_User can explore the collections and NFTs and can buy._

---

### 3) Single Collection Dashboard

![Single Collection Dashboard](screenshots/single-collection.png)
_All the NFTs belong to a single collection are managed here, price updatioon, sale status updation , collection price updation, and collection sale status._

---

### 4) Buy NFT

![Add Transaction](screenshots/buy-nft.png)

---

### 5) Buy Collection

![Transactions queued](screenshots/buy-collection.png)
_The buyer of the collection will become the fee etc collector from the NFTs._

---

### 6) Collection Against Owner

![Transactions queued](screenshots/owner-dashboard.png)
_List of all collections against a single owner._

---

## Installation & Usage

```bash

# Clone the repository
git clone https://github.com/AhmadFarazWeb3Developer/NFTs-Marketplace.git

# Frontend setup
cd frontend
npm install
npm run dev

# Backend setup (in a separate terminal)
cd ../backend
npm install
nodemon start


```

Then open your browser at `http://localhost:5173` to interact with the DApp.
