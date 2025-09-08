![XPILL Banner](banner.png)

# XPILL (Xray Pill) — Documentation

**XPILL** is an advanced toolset for degens to **filter, analyze, and discover** tokens across **Pump.fun** and other launchpads.  
It tracks every bonded token in real time, detects narratives with AI, scores wallet quality, and sends actionable alerts through dedicated channels.

---

## Quick Links
- XPILL Bot (configure your own filters): https://t.me/xpill_bot
- XPILL Channels folder: https://t.me/addlist/MbKr-s17wwkwZWRk
- XPILL X.com: https://x.com/xraypill
- XPILL TG Announcements: https://t.me/xraypill
---

## Table of Contents

1. [What is XPILL?](#what-is-xpill)
2. [Key Benefits](#key-benefits)
3. [XPILL Bot – Custom Queries](#xpill-bot--custom-queries)
   - [Available Parameters](#available-parameters)
   - [Query Rules & Examples](#query-rules--examples)
4. [Channels Overview](#channels-overview)
   - [Pre‑Bond Channels](#pre-bond-channels)
     - [SWI (Strong Wallet Indicator)](#swi-strong-wallet-indicator)
     - [SWI +96](#swi-96)
     - [Viral Runner](#viral-runner)
   - [Bonded Channels](#bonded-channels)
     - [New Bonds](#new-bonds)
     - [Alive (Still Alive)](#alive-still-alive)
     - [Abnormal Volume](#abnormal-volume)
     - [Double Bottom](#double-bottom)
     - [Elon / Narrative Match](#elon--narrative-match)
     - [Uniqueness Check (Name & Ticker)](#uniqueness-check-name--ticker)
5. [Insights & Developer Info](#insights--developer-info)
6. [Commands & Automation](#commands--automation)
7. [Tokenomics](#tokenomics)
8. [FAQ](#faq)

---

## What is XPILL?

**XPILL (Xray Pill)** helps you **cut through the noise** of hundreds of daily launches by combining:
- real-time monitoring of **bonded tokens**,
- **custom query filters** (market, wallet, dev, engagement),
- **AI narrative detection** (e.g., tweets → token link),
- **wallet quality scoring** (**SWI**),
- curated **alert channels** for both **pre‑bond** and **post‑bond** stages.

---

## Key Benefits

- **Monitor Everything** — track every bonded token in real time.  
- **Custom Queries** — create personal filters in the bot with dozens of parameters.  
- **Pre‑Bond Edge** — SWI & Viral Runner help spot quality **before bonding**.  
- **AI Narrative Detection** — catch narrative‑linked tokens (e.g., Elon tweets).  
- **Insights & Dev Info** — sniper/insider counts, supply distribution, dev history.  
- **Performance Tracking** — `/calls` shows ROI vs ATH for your query matches.  
- **Buyback & Burn** — utilities revenue fuels $XPILL buybacks/burns.

---

## XPILL Bot – Custom Queries

**Link:** t.me/xpill_bot  
The bot lets you create your own **queries** to monitor bonded tokens that match your strategy.

### Available Parameters

#### Market & Liquidity
- `mcap` — Market Capitalization  
- `liquidity` — Current market liquidity  
- `bondminutes` — Minutes since bonding  
- `volatility` — `volume / liquidity` ratio  
- `volume5m`, `volume1h`, `volume24h` — Trading volume in timeframes

#### Price Movement
- `pricechange5m`, `pricechange1h`, `pricechange24h`

#### Narrative / AI
- `iselonconnected` — AI checks last 6–8 Elon tweets. If associated → `1`, else `0`

#### Uniqueness
- `namecount` — how many times token **name** was seen in our DB  
- `tickercount` — how many times token **ticker** was seen in our DB

#### Wallet Quality & Holders
- `sniperwalletscount`  
- `insiderwalletscount`  
- `top10`, `top25`, `top50`, `top75` — % of supply held by top holders  
- `insiderwalletssupplyperc` — % supply held by insiders  
- `initialbuyerswalletscount` — initial unique buyers count

#### DexScreener
- `dexscreenerank` — token rank on DexScreener  
- `dexscreenerboost` — boost value

#### Pump.fun Engagement
- `pumpreplycount` — number of replies/comments on Pump.fun

#### Developer Info
- `devdeployedcount`, `devmigratedcount`  
- `devholdingsupplyperc`  
- `devtotalboughtusd`, `devtotalsoldusd`  
- `devsoldsupplyperc`  
- `isdevrug`, `isrenowneddev`, `isdevnew`

### Query Rules & Examples

- Wrap each condition in **parentheses**.  
- Combine rules with `&&` (AND) or `||` (OR).  
- Supported operators: `>`, `<`, `>=`, `<=`, `==`  
- **Example:**
```
(mcap > 100000) && (volume5m > 50000) && (iselonconnected == 1)
```

---

## Channels Overview

XPILL delivers alerts through specialized **Telegram channels**.  
Some channels work **pre‑bond** (before bonding), others **after bonding**.

### Pre‑Bond Channels

#### SWI (Strong Wallet Indicator)

**Goal:** measure the **quality of early holders** for a pre‑bond token on a **0–100** scale.

**Data sources**
- Top holders list (e.g., top 20) for the token.  
- Portfolio performance of the **top 10** holders.  
- Wallet type tags: insider, bundler, sniper, pro user.  
- Optional KOL list matching among top holders.

**How the score is built**
1. **Wallet Types (0–20 pts)**  
   - Too many **insiders** → negative impact.  
   - Too many **bundlers** → negative impact (dump risk).  
   - A few **snipers** → positive (smart money), but too many → small boost only.  
   - **Pro users** present → positive (execution & experience).
2. **Portfolio Performance (0–80 pts)** — main driver  
   - For each top wallet, evaluate **All‑Time PnL** (0–40 pts) and **7‑day PnL** (0–40 pts).  
   - Clamp each wallet’s total to 0–80; average across valid wallets.
3. **Star Performer Bonus (0–≈25 pts, capped by 80‑pt max)**  
   - Extra points for having **1–3+ star wallets** (very strong earners).  
   - Strength bonus scales with the **best PnL** observed (upper millions → larger bonus).  
   - Final portfolio component is **min(average + star bonus, 80)**.
4. **Final SWI**
   - `SWI = WalletTypes (0–20) + Portfolio (0–80)` → **0–100**.  
   - Common interpretation:  
     - `≥ 96` → **SWI +96** channel (elite quality)  
     - `≥ 85` → qualifies for **Viral Runner** (with narrative)  
     - `74–95` → very good  
     - `50–73` → decent / good

**Why it matters**
- Rewards **real, consistent winners** among holders.  
- Penalizes **insiders/bundlers** concentration.  
- Surfaces **high‑quality pre‑bond** opportunities quickly.

#### SWI +96
A **high‑confidence** SWI stream signalling only the **strongest** pre‑bond cases (score ≥ 96).

#### Viral Runner
AI analyzes a provided **tweet/narrative** and pairs it with tokens **pre‑bond**.  
To qualify, a token must pass **SWI ≥ 85** **and** show strong narrative relevance.  
Designed to catch explosive narrative runners **before bonding**.

### Bonded Channels

#### New Bonds
Real‑time posts for tokens that just **bonded**. A good starting stream for broad discovery.
https://t.me/NewBonded

#### Alive (Still Alive)
Highlights tokens that **survived initial launch** and didn’t fully drop.  

#### Abnormal Volume
Flags tokens with **unusual trading activity** (volume spikes, liquidity/volatility anomalies).  

#### Double Bottom
Detects potential **double‑bottom** patterns after bonding — signs of a recovering trend.

#### Elon / Narrative Match
AI‑verified tokens associated with **Elon Musk** (or specific narratives).  

#### Uniqueness Check (Name & Ticker)
Shows how many times a **name** and **ticker** were seen before (e.g., `N:3 | T:10`) — helps avoid **copycats**.

---

## Insights & Developer Info

Every bonded post includes **on‑chain insights** and **dev stats** such as:
- sniper/insider wallet counts, top‑holder concentration,
- insider supply %, initial buyer count,
- dev deployed/migrated counts, rug flag, renowned dev, dev holdings %,
- dev buy/sell USD totals, % of supply sold by dev,
- Pump.fun engagement (reply count),
- DexScreener rank/boost.

These enrichments enable **fast due‑diligence** directly from the alert.

---

## Commands & Automation

- **Query Match Alerts** — get notifications when a token matches your saved query.  
- **`/calls` command** — list your past query matches with **CALL mcap**, **ATH**, and **ROI %**.  
- **Agent Integrations** — connect your own AI agent to your filters for **end‑to‑end automation**.

---

## Tokenomics

Revenue streams that fund **$XPILL buybacks/burns**:
1. **Autolauncher** — auto‑creating tokens on notable tweets; profits shared (50% buybacks).  
2. **Ads on Public Channels** — paid placements; **100% to buybacks**.  
3. **Creator Fees** — dynamic fees on launchpads; **50% to buybacks**.

Holder perks: some utilities are open at first, later **holder‑only**.  
XPILL supports **multiple launchpads**, not just Pump.fun.

---

## FAQ

**Is XPILL only about Pump.fun?**  
No — while Pump.fun is the core, XPILL supports **other launchpads** (pump/bonk/heaven/bags/boop) too.

**Where do I set my filters?**  
In the bot: **https://t.me/xpill_bot** → create queries, save them, and receive alerts.

**Do I need to hold $XPILL to use everything?**  
All utilities are free during the first days. After that, access will be limited to holders of at least **0.2% supply (2M XPILL)**.  

Holders of **0.5% supply or more** will receive **extra benefits**, including access to an exclusive group where we share live findings — directly connected with the XPILL ecosystem.  

**How do you pick pre-bond alerts?**  
We run three dedicated pre-bond channels (described above):  
- **SWI** (Strong Wallet Indicator)  
- **SWI +96**  
- **Viral Runner** (requires SWI ≥ 85 and narrative match)  
