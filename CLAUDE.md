# CLAUDE.md

Guidance for working on this repo. Read this before making changes.

## What this is

A single self-contained web app for practicing options trading intuition. It has two tabs:

1. **Drill** — an options mental-math game (a Zetamac-style speed drill) for put–call parity, combos, straddles, and buy-writes.
2. **Mock Mock Trading** — a market-making simulator: you quote option markets, then trade a stock ladder against incoming customer orders while the stock moves in response to order flow.

Everything lives in **`index.html`** — all HTML, CSS, and JS inline, no build step, no dependencies. `options-zetamac.html` (if present) is a byte-for-byte mirror of `index.html`; keep them identical if you maintain both.

## Running / hosting

- Open `index.html` directly in a desktop browser, or host it (GitHub Pages: put `index.html` at the repo root, enable Pages on `main`/root).
- iOS Safari cannot open a local `file://` HTML file; it must be hosted (that's why GitHub Pages is used).

## Conventions & constraints

- **Vanilla JS, ES5-flavored** (`var`, `function`; no framework, no modules). Keep it that way — it must run as one static file.
- **No browser storage.** All state is in-memory (module-scoped vars inside one IIFE). Do not add `localStorage`/`sessionStorage`.
- **Prices are integer cents everywhere internally** (e.g. `8505` = \$85.05). Convert to dollars only for display (`(c/100).toFixed(2)`).
- **Aesthetic:** plain white, Helvetica, minimal — deliberately Zetamac-like. Match it.
- **Quote/market separator is `@`** (e.g. `8.40 @ 9.00`), not `/`.

## Verification workflow (do this after every change)

There is no test runner; verify manually with Node:

```bash
# 1. Syntax check: extract the <script> and compile it
node -e "const h=require('fs').readFileSync('index.html','utf8');
new Function(h.match(/<script>([\s\S]*)<\/script>/)[1]); console.log('OK');"

# 2. For anything statistical (impact, probabilities, fill logic), Monte-Carlo it.
#    eval the relevant function(s) out of index.html and simulate.
```

Whenever you touch the impact/resolution/risk math, re-run a Monte-Carlo to confirm the distributions still make sense (this is how every tuning decision in here was made).

---

## Drill tab

- Checkbox **modes** (any combination): put–call parity, combos (C−P), straddles (C+P), buy-writes & puts+stock.
- Duration radios (30/60/120/300/600s). Range inputs for strike, |S−K|, r/c, option price.
- **Sign convention:** `C − P = (S − K) + r/c`, where `r/c` is the reversal/conversion. From that: buy-write `= P + r/c`, put+stock `= C − r/c`, straddle `= C + P`.
- Auto-advances on an exact-cent match. A `±` button lets you enter negatives (iOS numeric pad has no minus).
- Session-best only; nothing persists.
- Constrained to a narrow centered column; the wide container exists for the Mock tab's 3-column layout.

---

## Mock Mock Trading tab

This is the bulk of the code. The flow per scenario: **deal → make 3 markets (or Skip) → customer orders arrive one at a time → you trade the stock ladder and/or respond to the customer**.

**Difficulty** (`diffCfg`, read live from the radios above the Deal button): only affects the first- and second-move delays, and whether the pre-move loading bar is visible. Hard mode is faster **and** hides the countdown — you get no visual cue for when the next move fires. Read fresh per call, so mid-order changes take effect on the next timer/bar.

**Graceful refresh:** on every mode, `moveFairAndRefresh` triggers a brief `fairPulse` on the tape and BBO values and smooth-scrolls the ladder to the new center, so the redraw doesn't feel like a hard flash.

### Core invariant: constant combos

`deal()` uses a Black–Scholes engine (`normCdf`, `bs`) with a put skew to set initial call/put prices and deltas. **After the deal, the buy-write (`bw = P + r/c`), put+stock (`ps = C − r/c`), and straddle (`C + P`) are held CONSTANT.** As the stock moves, option theos are re-derived *purely by parity* — never re-run through Black–Scholes.

- Effective delta is **1 on each wing**, **½ ATM**.
- `optTheoAt(r, fair, center, rc)` returns an option's theo at any fair: low-strike call `= bw + (fair−K)`, high-strike put `= ps + (K−fair)`, ATM `= (straddle ± (fair−K) ± rc)/2`.
- A combo `C−P = (S−K) + r/c` moves 1:1 with the stock while the fixed OTM leg stays put.

If you add option repricing anywhere, go through `optTheoAt` / the constant combos — do not reintroduce a live BS reprice.

### Scenario generation (`deal`)

- Stock `S` ~ uniform **73.5–96.5**. `center` (the ATM strike) = nearest multiple of 5. Strikes = `center ± {0, 5, 10}`.
- `DELTA_MULT = 100`: **1 option contract = 100 shares of delta.** A 100-lot = 10,000 delta. This multiplier is what makes customer sizes matter against the ~15–20k-deep stock book.

### Market-making phase

- `buildRequests` → 3 quote requests, shown one at a time by `showRequest`: highest-delta call, highest-delta put, then a near wing or the ATM.
- Quote input format: `8.40 @ 9.00 50 up ref 85.15` (or `30x50` for split sizes; `ref` required). `parseQuote`/`submitQuote` validate nickel/dime ticks (nickels < \$3, dimes ≥ \$3) and that theo sits centered in the market.
- `revealBBO` reveals the market (drawn widths/sizes, `pickWidth`/`pickSizes`), then starts customer orders. **Skip market-making** (`#skipMM`) jumps straight here.

### Customer orders (`customerOrder` → `genCustomerOrder` → `displayCustomerOrder`)

- 65% option (a quoted **wing**, never ATM) / 35% combo (`C−P`; flips to a "K puts over combo" = `P−C` with the side flipped if the price would be negative).
- Aggressiveness via `pickDisplacement` (signed cents off theo; ~25% "bad/passive", ~75% "good/aggressive", up to 30c through). Sizes from `CUST_SIZES` weighted by `CUST_SIZEW` (skewed large); sweeps use `CUST_SWEEP_W` and `SWEEP_BOOST` (~45% of option orders sweep the BBO).
- Two derived fields drive everything downstream:
  - `o.impliedFair` — the stock level the customer's price implies (delta-1 inversion of theo).
  - `o.stockBuy` — the **implied stock direction** (side × delta sign). **A put buyer is an implied stock _seller_.** All direction/edge/risk logic keys off `o.stockBuy`, never the raw option side.
- **Each customer order is a fresh round:** on a new order, `customerOrder` clears `myBid/myOff/myBuys/mySells` (see "stock tests last one order").

### The two-period impact model (the heart of it)

The whole path is **predetermined at order arrival** so the market-makers can price off the *final* stock value from the start:

1. `impactedFair(g, o, fair)` → **interFair** (first-move target). Impact fraction
   `f = 1.2·r^1.2/(r^1.2+1.45) · (0.7 + rand·0.65)`, where `r = o.size·DELTA_MULT / sideLiq` (total resting liquidity on the pressure side). `f` can exceed 1 (overshoot) for big orders. Also stores `o.impactR = r`. Only fires when the order is through fair on the pressure side.
2. **mispriced?** = the stock undershot the implied (`|impliedFair − interFair| > 0.02` in the pressure direction).
3. Predetermine **finalFair** + **resolution**:
   - mispriced → with prob `pMove = clamp(r^1.5/(r^1.5+1), .04, .85)` → `'move'` (finalFair = impliedFair, and with prob `pOver = clamp(r^1.6/(r^1.6+0.6), .03, .9)` it runs **2–10c past** the implied → filling was strictly bad); else `'fill'` (finalFair = interFair, another dealer takes it, stock stays).
   - not mispriced → `'stay'` (stock stays; nobody trades the customer).
4. `g.mmFairC = round(finalFair·100)` — MMs judge stock tests against the **final** value throughout, even before the first move.

**Timeline (timers):**
- `impactTimer` (**8–14s**) → `applyImpact` → `moveFairAndRefresh(interFair)` (first move) → `startResolutionLoading`.
- `resolutionTimer` (**6–10s**, `g.secondDelay`, fixed at arrival) → `applyResolution`. **Single resolution, no repeating cycles.**
  - `'move'` → `moveFairAndRefresh(finalFair)`.
  - `'fill'` → another dealer lifts whatever's left of the customer order ("traded away by another dealer"). **Dealers only trade at the end of the second period** — you can fill the customer yourself any time up to then.
  - `'stay'` → nothing.
- The same loading bar (`startImpactBar`/`resetImpactBar`) runs on **both** periods regardless of outcome — this is deliberate disguise, so the loading itself leaks nothing.

`moveFairAndRefresh` = setFair + reprice/regen option BBOs + regenerate stock liquidity + `mmFills` + `reshapeAroundMyOrders` + render. **Only the market liquidity regenerates; your resting orders and fills persist** (within the order).

### Stock ladder

- `genLiquidity` builds ±75c of penny levels around `g.Sc` as discrete round-lot orders; cumulative depth shown at each level. Fair = `midMarket` (mid of best bid/offer).
- Armed only once trading starts (`g.trading`, set in `revealBBO`). Before that it's display-only.
- Interactions: double-click My-bid/My-off posts a clip (`getClip`, `postBid`/`postOff`); right-click cancels (`cancelBid`/`cancelOff`). Your own bids/offers net out instead of crossing (no self-cross).
- **Shift** locks the view to the fair captured at key-down (`centerOn`, `lockMid`), staying centered there even as fair drifts.

### Stock testing (the key skill)

- Post a resting stock order. The **marketable part** lifts the shown book immediately (edge grabbed at displayed prices); the **resting remainder** is the actual "test."
- `mmFills(g)` — stock MMs probabilistically fill your resting orders at **full size**, referenced to `g.mmFairC` (the final fair). `fillProb(aggrCents) = 1/(1+exp(-0.8·aggr))`, aggr = cents your price is through the final fair (steep, centered at fair: at fair ~50%, +4c ~96%).
- Pre-first-move rests are judged at the first update; post-move rests get a `scheduleStockTest` timer (**~1.5s**). Either way, judged against the **final** value — so a fill means the stock is staying (you can turn around and hit the customer), no fill means it's about to move.
- `reshapeAroundMyOrders` — when liquidity regenerates on a move, it's shifted so it never quotes *through* your resting order (prevents a crossed book when the stock moves past your bid/offer; your order becomes the best bid/offer instead).
- **Stock tests only last one customer order.** State resets each order, so you must re-test to de-risk a new order.

### Responding to the customer (`submitAction`, action box)

- Format: `4.00 bid for 50` or `100 offered at 5.00` (or `@`).
- Crossing the customer's price fills them (you sell to their bid / buy from their offer, at their price); otherwise it's a counter (no trade); same-side is rejected.
- Partial fills leave the remainder; a `'fill'` resolution takes whatever you left. If you take the whole thing, a dealer can't.

### Wrong-trade & risk flags

Two surfaces, both keyed off `o.stockBuy` (implied stock direction).

Both `custNotAggressive` and `reachRatio` read from `g.snapLiq`, a **frozen snapshot** of `g.liq` taken at each full ladder replenishment (customer-order arrival, first move, second move). Your in-between taker activity doesn't shift the label — otherwise sweeping the book would leak information via a flipped edge/risk classification.

- **Stock ladder** (`stockTradeWarning`, red banner `#stockWarn`):
  - "Nothing to do" — customer's implied is at/below best bid (buy) or at/above best offer (sell) → `custNotAggressive`.
  - "Wrong direction" — trading the opposite side of the implied stock direction.
  - "Arbing yourself" — bidding above / offering below the customer's implied level.
- **Action box fill label** (`fillLbl`, appended to the fill confirmation):
  - **No edge** (red) — `custNotAggressive` (keyed off **best bid/offer**, not the mid, so a mid-market bid is still tradeable). Takes priority.
  - **Risky fill** (amber) — `reachRatio(g) ≥ 1`, where `reachRatio = o.size·DELTA_MULT / (liquidity between here and the implied level)`. Captures size *and* aggressiveness *and* the liquidity in the way: a small less-aggressive order into a thin level can still be risky. Flagged regardless of how it actually settles (no outcome spoiler).
  - **Covered** (green) — `hedgedTest`: the MMs *filled your resting* stock test (tracked in `testBuys`/`testSells`, separate from `myBuys`/`mySells`) at a reasonable level (buys at/below the implied, sells at/above — no self-arb) totaling **≥ ¼ of the fill's delta**. Only stock the MMs came and filled you on counts — lifting the shown book as a **taker** does NOT (that's not a test). This flips a risky fill to safe.
  - Otherwise green (good fill).

## Key state (`g` / `mockGame`)

`S, Sc` (fair, cents), `mmFairC` (final fair MMs price off), `center, rc, days, rows, requests`, `liq{bid,off}` (market depth), `snapLiq{bid,off}` (frozen copy of `liq` for edge/risk labels; refreshed at each replenishment), `myBid, myOff` (resting), `myBuys, mySells` (fills), `trading`, `custOrder`, `interFair, finalFair, resolution, secondDelay`. Order carries `impliedFair, stockBuy, impactR, remaining, sweep/resting`.

## Tuning knobs (current values)

| Knob | Value / formula | Where |
|---|---|---|
| Stock range | 73.5–96.5 | `deal` |
| Contract multiplier | `DELTA_MULT = 100` | top of mock section |
| First-move impact | `f = 1.2·r^1.2/(r^1.2+1.45)·(0.7+rand·0.65)` | `impactedFair` |
| P(stock moves) | `r^1.5/(r^1.5+1)`, clamp .04–.85 | `customerOrder` |
| P(move overshoots) | `r^1.6/(r^1.6+0.6)`, clamp .03–.9; 2–10c past | `customerOrder` |
| First-move delay | easy 15–24s · medium 8–14s · hard 4–7s | `customerOrder` (via `diffCfg`) |
| Resolution delay | easy 12–18s · medium 6–10s · hard 3–6s | `customerOrder` (`secondDelay`, via `diffCfg`) |
| Loading bar | shown on easy/medium; **hidden on hard** | `startImpactBar` reads `diffCfg().hideBar` |
| Stock-test response | ~1.5s | `scheduleStockTest` |
| MM fill prob | `1/(1+exp(-0.8·aggr))` (aggr = cents through final fair) | `fillProb` |
| Risk threshold | `reachRatio ≥ 1` | `submitAction` |
| Hedge threshold | reasonable filled stock ≥ ¼ of fill delta | `hedgedTest` |
| Customer mix | 65% option / 35% combo; sweep boost 0.30 | `genCustomerOrder` |

## Known simplifications & roadmap

- **No cross-order position/P&L.** Buys/sells reset each customer order; each order is self-contained. The natural next feature: option fill → position (×100 delta) → net against stock trades → mark-to-market P&L. This is also what would let the "Covered/Risky/Bad" flags become realized dollars instead of just labels.
- The **risk label** uses reach-to-implied liquidity while the underlying **move/overshoot mechanics** use total-side liquidity — they can occasionally disagree. Align if you build out positions.
- `badFill` and `netStock` are defined but no longer used by the live label path (superseded by `reachRatio`/`hedgedTest`); safe to remove.
- `crossFills` is largely superseded by `reshapeAroundMyOrders`.
- The risk flag is a heuristic surfaced at fill time; it does not spoil the settle (it reads risk ex-ante, not the predetermined outcome).
- **TODO: freeze the MM-fill fair to ladder-refresh moments.** Taking available liquidity should not be able to shift the fair the market-makers use to judge my stock tests — otherwise sweeping the book becomes a way to move fill probabilities. For simplicity, make `g.mmFairC` (the fair `mmFills` reads) update only when the stock ladder is refreshed: at a new customer order, after the first (impact) move, and after the second (resolution) move — i.e. it just tracks `g.S` at those three moments. Between refreshes it stays put no matter what I do to the book. Note this is also a mechanic change: today `g.mmFairC` is pinned to `finalFair` from arrival (tests leak the final value); under the new rule the pre-move test is judged against the pre-move fair, so filling a resting bid before the first move no longer telegraphs the settle.
