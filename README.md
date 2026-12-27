# Platformă Crowdfunding (Web3)

Proiect pentru disciplina Blockchain – aplicație descentralizată de tip crowdfunding care permite crearea de campanii, finanțarea acestora cu ETH și eliberarea fondurilor pe baza unor condiții/milestone-uri.

## Funcționalități planificate
- **Smart Contracts (Solidity):**
  - Crearea de campanii (`CrowdfundingFactory` + `Campaign`)
  - Contribuții în ETH și urmărirea donatorilor (`mapping`, `address`)
  - Evenimente (`events`), modificatori (`modifiers`) și funcții (`external`, `view`, `pure`)
  - Retragerea fondurilor la atingerea țintei sau returnarea banilor (Withdrawal Pattern)
- **Aplicație Web3 (Front-end):**
  - Conectare wallet (MetaMask) prin `ethers.js` / `web3.js`
  - Vizualizare campanii, donare și retragere fonduri

## Tehnologii
- Solidity (Remix IDE / Hardhat)
- Ethereum Testnet / Rețea locală
- HTML / JavaScript + ethers.js
