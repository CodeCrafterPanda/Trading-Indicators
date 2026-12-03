# OPT·4 Structure Break & Retest

**File:** `04_Structure_Break_Retest.pine` · Pine Script v6 · overlay
**Approach:** pullback continuation — BOS / CHoCH, then entry on the retest that holds
**Best in:** stair-step trends, sessions that break a level and come back to it, post-breakout continuation

All signals and levels are computed on the **underlying**, on **closed bars only**.

---

## 1. Why it exists — what was kept and what was fixed

| Source indicator | Kept | Fixed |
|---|---|---|
| **SMC order block + BOS/CHoCH with SL/TP** | Confirmed-bar swings, retest-with-trend trigger, ATR-buffered structural stop, R-multiple targets | No exits at all; no signal state (alerts repeat); order-block search loops up to 100 bars per break |
| **SMC Engine (FVG, POI, Breakaway)** | BOS/CHoCH by close through the swing, fair-value-gap displacement | 7-bar symmetric pivots (every level 7 bars late); duplicated alerts; FVG and "breakaway" tests are identical; dashboard and watermark |
| **Full Trendline + SMC** | Structure trend state | Confluence score with double counting; loops over all zones on every bar |
| **EMA RSI SMC Zone Tracker** | Stop tested before targets, sequential TP hits | Fixed-point targets (`tpStep = 10`); an opposite signal overwrites an open trade without an exit |
| **Brahmastra** | Zigzag structure idea | Six unrelated tools in one script; arrays modified while being iterated; labels created on every bar |

The order-block and FVG *boxes* of the source scripts are not drawn. The level that was actually broken is the zone, which needs no loops and no boxes.

## 2. Logic and maths

**Swings.** Asymmetric pivots (`left` > `right`) confirm a swing 2–3 bars after it forms instead of 5–10. A swing is adopted on its confirmation bar and never back-dated.

**Break of structure.** A bar **closes** beyond the last confirmed swing by `0.05 ATR`.

- with the prevailing structure → **BOS**
- against it → **CHoCH** (change of character)

The swing is consumed, so one swing cannot produce two breaks. A dashed line from the swing to the break bar is labelled BOS or CHoCH.

**Displacement flag.** The break is marked as displacement when the break bar has range ≥ 1.2 ATR with a body ≥ 60 % of that range, or when it leaves a fair value gap (`low > high[2]` for an up-break).

**Retest.** After the break the broken level is expected to act as support (up-break) or resistance (down-break):

1. **Tag** — price returns to within `0.25 ATR` of the level.
2. **Hold and resume** — a bar closes on the breakout side of the level, in the trade direction, and beyond the previous close.
3. **Cancel** — the window expires, or a bar closes more than `0.5 ATR` back through the level (the break failed).

One entry per break.

## 3. Entry rules

| Signal | Conditions |
|---|---|
| **BUY CE** | Up-break (BOS or CHoCH) → tag of the broken swing high → bullish close above it, above the prior close, inside the retest window |
| **BUY PE** | Mirror after a down-break |

Entering on the retest rather than the break gives a stop a short distance below a tested level, which is what an option buyer needs.

## 4. STRONG BUY CE / STRONG BUY PE

Both must hold:

1. **The break was a displacement** — range + body, or a fair value gap. Institutional-size breaks tend to hold their retest; drift-through breaks often do not.
2. **Higher timeframe agrees** — ribbon direction on the last *closed* higher-timeframe bar.

## 5. Exits

| Event | Rule |
|---|---|
| **EXIT CE** | A down-break of structure (close below the last swing low), **or** a close more than `0.5 ATR` below the retested level |
| **EXIT PE** | Mirror |
| **Trailed stop** | Entry after T1, T1 after T2; a hit prints EXIT CE / EXIT PE |
| **Square-off** | First bar closing at or after 15:15 IST |
| **Reversal** | An opposite retest entry closes the open trade first |

While a CE trade is open, a newer up-break and held retest raises the reference level used by the exit rule. The exit therefore trails the structure upward without printing a second entry.

## 6. Stop loss

Structural reference: the lower of the 3-bar low and the broken level (CE); mirror for PE.
`distance = clamp(|close − reference| + 0.15 ATR, 0.60 ATR, 1.80 ATR)`

A stop hit before T1 prints **STOP LOSS**.

## 7. Targets

T1 = 1R, T2 = 2R, T3 = 3R. T3 closes the trade. Configurable.

## 8. Underlying vs option premium

Chart levels are **underlying prices**. `opt ≈ ±x` on a label is `delta × points`, a first-order premium estimate that ignores gamma, theta and IV.

## 9. Instruments and timeframes

NIFTY, BANKNIFTY, SENSEX, FINNIFTY, liquid F&O stocks. No volume is used.

| Preset | Swing left / right | Retest window | Auto HTF |
|---|---|---|---|
| 3m | 6 / 3 | 15 bars | 15m |
| 5m | 5 / 2 | 12 bars | 15m |
| 15m | 4 / 2 | 8 bars | 60m |
| Custom | inputs | input | input |

**Tuning:** entries feel late → raise *Retest tolerance* to 0.35–0.40 so shallow pullbacks count. Too many failed retests → lower *Invalidation depth* to 0.35 or trade STRONG signals only.

## 10. Alerts

Same scheme as the rest of the suite: one JSON message per event through `alert()` (*Any alert() function call*), plus one `alertcondition()` entry per signal name. Events exist only on closed bars.

## 11. Known limits

- A break that never comes back to its level gives no entry. That is the cost of the tighter stop; OPT·2 and OPT·5 cover no-retest moves.
- Swings are known 2–3 bars after they form. This is confirmation delay, not repainting: nothing is drawn or signalled in the past.
- No backtest was run and no performance is claimed.
