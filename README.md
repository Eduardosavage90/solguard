# SolGuard — Pre-Swap Token Safety & Solana Pay Quote

Plain-English pre-swap safety checker and multi-currency Solana Pay quote generator built for the CoinGecko API x Superteam Long Tail Hackathon (Consumer Apps Track).

## How CoinGecko API is Used
- **Onchain Solana Token Metadata & Liquidity (`/onchain/networks/solana/tokens/{mint}`):** Retrieves real-time USD price, FDV, market cap, and total DEX reserve liquidity.
- **Onchain Top DEX Pools (`/onchain/networks/solana/tokens/{mint}/pools`):** Fetches primary pool name, 24h volume, 24h price change, and pool creation timestamp to calculate pool age.
- **Multi-Currency Fiat Rates (`/simple/price`)�� Converts USD quotes into EUR, GBP, BRL, NGN, and AOO.
- **Secure Backend Proxy:** All CoinGecko API calls run through a serverless function (`/api/token-check`) so API keys are never exposed in client-side code.

## How Solana is Used
- **On-Chain SPL Token Authority Inspection:** Queries Solana Mainnet RPC (`getAccountInfo` with `jsonParsed`)�to check whether `mintAuthority` and `freezeAuthority` are revoked or active.
- **Solana Pay URI & QR Code Generation:** Generates standard `solana:` payment URIs with live token output quotes.

## Setup & Local Run
1. Copy `.env.example` to `.env` and optionally add your `COINGECKO_API_KEY`.
2. Run `nzx netlify-cli dev` to start the frontend and serverless API proxy locally.
