# GTE Trader Radar — Unofficial

**Live: https://habib54y.github.io/gte-trader-radar/**

![GTE Trader Radar](og-thumbnail.jpg)

A single-file, read-only wallet checker showing a wallet's **real public trading
activity on Hyperliquid and LayerZero ATLAS** — the venues
[GTE](https://app.gte.xyz) routes orders to.

**Built by [@Novelp99](https://x.com/Novelp99)** · Official GTE:
[@GTE_XYZ](https://x.com/GTE_XYZ) · [app.gte.xyz](https://app.gte.xyz)

> **Unofficial community tool. Not affiliated with GTE, Hyperliquid or LayerZero.
> The numbers are not GTE-only stats.**

## Read this first — what the numbers are

GTE is an AI trading app / frontend that routes to Hyperliquid and LayerZero
ATLAS. It has **no public per-user API**, and there is **no public GTE-only
attribution**: ATLAS builder IDs are anonymous addresses, and Hyperliquid fills
can show a `builderFee` without naming which builder sent them. GTE's
Twitter / Google (Privy) login cannot be used by a third-party site.

So this site, honestly and by design:

- Checks **by wallet address**. Paste a wallet that traded **directly** on
  Hyperliquid or ATLAS. ⚠️ A GTE X / Google / email (Privy) embedded wallet is
  only a **deposit wallet** — funds are forwarded to a separate trading account
  GTE does not publish, so pasting it will usually show **0** even if you traded
  on GTE. That was verified with a real GTE account on 19 Dec 2026.
- Shows that wallet's **real activity on the venues GTE routes to**
  (Hyperliquid + ATLAS).
- **Includes trades made through other apps** on those venues. GTE-only
  activity **cannot be separated publicly**, and nothing here is labelled GTE-only.
- The Activity Score is this site's own documented formula — **not GTE points,
  not an airdrop score**, and not a promise of anything.
- No login, no wallet connect, never asks for a seed phrase or private key.

## What it shows

Combined + per-venue breakdown: Activity Score 0–100 with full breakdown,
total / perp / spot volume (USD notional), spot & perp trades, total
transactions (defined below), deposits and withdrawals (count + stablecoin $),
active days, first seen, last active, wallet age, fees, reported realized PnL,
markets traded, current balances / open positions, top markets, trades by
month, latest trades, builder-fee fills (shown without attributing them to any
app), elapsed scan time, a downloadable share-card PNG, a copyable
`?address=` report link, a Post-on-X button, and a Demo button that loads a
real active ATLAS wallet.

A TAP TO ENTER splash (full-body Novelp99 character, "Built by @Novelp99"
directly under the button) plays the builder's own song
(`ride-the-edge.mp3` — "Ride The Edge", plain `<audio>`, started synchronously in the tap
handler) with a mute toggle. No lyrics on screen, no click sounds, no fallback
track. The hero character dances frame by frame when tapped (8 full-body limb
poses, `dance-1.webp` … `dance-8.webp`, adapted from Base Orbit 3D) with a
gentle idle sway, and coloured DJ corner spotlights sweep the corners —
beams move, the page never shakes, and text stays readable.

## Data sources (live in the browser, no backend, nothing stored)

### Hyperliquid — `POST https://api.hyperliquid.xyz/info`

- `userFillsByTime` — paginated oldest-first (2,000 rows/page, continue from
  last `time + 1`, deduped by `tid`), **capped at the earliest 12,000 fills**.
  Spot = coin starting with `@` or containing `/`; everything else is perp,
  including `xyz:` HIP-3 markets.
- `userNonFundingLedgerUpdates` — deposits, withdrawals and other ledger rows,
  capped at 10,000. Funding payments are not included.
- `clearinghouseState` + `spotClearinghouseState` — current account value,
  open positions, spot balances.

### ATLAS (LayerZero) — `POST https://api.atlas.layerzero.network`

- `/account/rpc`: `atlas.getFills`, `atlas.getTransfers`,
  `atlas.getWithdrawals`, `atlas.getTransactions`, `atlas.getBalances`.
  Cursor pages of 500, newest-first, **capped at 10 pages / 5,000 rows per list**.
  Error `-12015` is shown as **"No ATLAS account"** (not zero history);
  `-20003` is retried once.
- `/market/rpc`: `atlas.getSymbols` (marketId → symbol, kind, multiplier) and
  `atlas.getAssets` (assetId → symbol; 1 = USDT).

Both venues are fetched in parallel with per-request timeouts and per-venue
loading states. **Errors are shown as unavailable, never as zero**; if one
venue fails, the report is labelled partial and uses only the venue that
answered. If a cap is hit, the report says so and numbers cover only the
scanned window.

## Definitions

- **Total transactions** = Hyperliquid fills + Hyperliquid ledger rows +
  ATLAS transactions. A defined total, not a blockchain transaction count.
- **Volume** = Σ |price × size × multiplier| per fill (USD notional).
- **Deposits $** = Hyperliquid USDC deposits + ATLAS stablecoin transfers in.
  **Withdrawals $** = Hyperliquid USDC withdrawals + ATLAS stablecoin
  withdrawals. Non-stablecoin ATLAS transfers are counted but kept out of the
  $ total; ATLAS transfers-out are not added on top of withdrawals (that could
  double-count).
- **Realized PnL** is as reported (Hyperliquid `closedPnl` + ATLAS
  `realizedPnl`), excluding funding and unrealized PnL. Spot closed PnL can
  reflect airdropped/transferred tokens — it is **not total profit**.
- **Fees** are the venues' reported stablecoin fill fees; builder fees are
  shown separately and never attributed to any app.
- **First seen** is the earliest public activity in the scanned data — **not a
  GTE signup date**. Active days are distinct UTC days with a fill, ledger row,
  transfer or transaction in the scanned data.
- **Activity Score (0–100):** Volume 30 (log-scaled, full at $1M) + Trades 25
  (log, full at 5,000 fills) + Active days 20 (log, full at 180) + Wallet age
  15 (full at 730 days since first seen) + Market diversity 10 (full at 25
  markets).

## Files / deploy

Static, no build step. Deploy these files together (e.g. GitHub Pages):

- `index.html` — the whole site (inline CSS + JS, no external dependencies)
- `ride-the-edge.mp3` — the builder's own "Ride The Edge" song
- `og-thumbnail.jpg` — 1600×900 share-preview image
- `novelp99-character.png` — full-body Novelp99 character (splash + hero)
- `dance-1.webp`, `dance-2.webp`, `dance-3.webp`, `dance-4.webp`,
  `dance-5.webp`, `dance-6.webp`, `dance-7.webp`, `dance-8.webp` — the 8
  frame-by-frame dance poses
- `README.md` — this file

All assets must sit next to `index.html`; everything is referenced by relative
path. 

Text branding only — no copied GTE, Hyperliquid or LayerZero logos.

## License

MIT — see [LICENSE](LICENSE). The builder's song and character art are not covered by the MIT license.
