# MemeRadar

A zero-cost static Solana meme coin research workspace. No build step, framework, wallet connection, database, API key, or paid server is required.

## Publish with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then click **Save**.
4. Wait for GitHub Pages to finish publishing. The site URL will be:
   https://demonfuel14-prog.github.io/MemeRadar/

## Tools included

- **Token scanner:** DEX Screener market pools, liquidity, price, FDV/market cap, volume and buy/sell counts; RugCheck risk report, provider-reported risk entries, authorities and top-holder data where returned.
- **Wallet lookup:** public Solana RPC balance and recent transaction signatures.
- **Trade calculator:** token quantity, estimated proceeds and profit/loss with configurable fees.
- **Watchlist:** save and remove token mints locally in the current browser.
- **Shareable reports:** copy a URL containing the token mint so another person can run the report.

## Free data sources

- DEX Screener API: https://docs.dexscreener.com/api/reference
- RugCheck report endpoint: https://api.rugcheck.xyz/v1/tokens/{mint}/report
- Solana public mainnet RPC: https://api.mainnet-beta.solana.com

These third-party services can change, be rate-limited, return partial data, or be unavailable. Missing data is not a passing safety check. Holder and insider analysis reflects provider-reported information; it is not independent wallet-cluster forensics.

## Privacy and limitations

- No wallet connection; never enter a seed phrase or private key.
- Watchlist data stays in this browser's local storage and does not sync between devices.
- Wallet lookup sends the entered public address to the public Solana RPC provider.
- Scanner requests send the entered mint to DEX Screener and RugCheck.
- No backend, user account, hosted database, continuous monitoring, automated alerts, or token-gated holder access is included in this first release.
- Market, liquidity, holder and risk values are provider-reported estimates and may be stale or incomplete.

## Important

MemeRadar is an independent research utility, not an investment adviser. A low risk score is not a safety guarantee. Always verify token mints, liquidity, authorities and transactions independently.
