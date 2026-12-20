# ChainPulse

ChainPulse is a free, browser-based Solana research terminal. It helps traders inspect token market data, provider-reported risk signals, public wallet activity and basic trade scenarios.

## Public website

The ChainPulse website is published through GitHub Pages from this repository.

## Included tools

- **Token scanner:** DEX Screener market pools, liquidity, price, FDV/market cap, volume and buy/sell counts; RugCheck risk report, reported risk entries, authorities and top-holder data where returned.
- **Wallet lookup:** public Solana RPC balance and recent transaction signatures.
- **Trade calculator:** token quantity, estimated exit value and profit/loss with configurable fees.
- **Watchlist:** save and remove token mints locally in the current browser.
- **Shareable reports:** copy a URL containing a token mint so another person can run the report.

## Publish with GitHub Pages

The site is a static HTML application with no build step. In **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/(root)**, then save.

## Data providers and limitations

- DEX Screener API: https://docs.dexscreener.com/api/reference
- RugCheck: https://api.rugcheck.xyz/
- Solana public mainnet RPC: https://api.mainnet-beta.solana.com

These public services can change, be rate-limited, return partial data, or be unavailable. The website does not operate a private backend or guarantee uptime or complete data. A failed or missing response is not a passing safety check. Risk indicators are provider-reported and are not independent wallet-cluster forensics.

## Privacy and safety

- No wallet connection; never enter a seed phrase or private key.
- Watchlist data is stored in this browser's local storage and does not sync between devices.
- Wallet lookup sends the entered public address to the public Solana RPC provider.
- Scanner requests send the entered mint to DEX Screener and RugCheck.
- No account, hosted database, automated trading, continuous monitoring or alerts are included.

ChainPulse is an independent research utility, not an investment adviser. A low risk indicator is not a safety guarantee. Verify token mints, liquidity, authorities and transactions independently.
