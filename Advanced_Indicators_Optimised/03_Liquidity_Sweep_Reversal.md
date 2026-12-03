# OPT·3 Liquidity Sweep Reversal

**File:** `03_Liquidity_Sweep_Reversal.pine` · Pine Script v6 · overlay
**Approach:** reversal — stop-hunt through a liquidity pool, reclaim, displacement
**Best in:** range days, false breakouts, intraday turning points, V-reversals at session levels

All signals and levels are computed on the **underlying**, on **closed bars only**.

---

## 1. Why it exists — what was kept and what was fixed

| Source indicator | Kept | Fixed |
|---|---|---|
| **Liquidity Sweep Confirmation Zones** | Pivot liquidity rails, sweep-then-reclaim, ATR-normalised response, each rail consumed once, closed-bar state machine | Draws zones only — no entries, stops or targets. Dashboard, watermark table, background wash. |
| **Liquidity Hunter + PRO SMC** | Sweep followed by confirmation inside an expiry window | Waits for a full swing-high break after the sweep (late). Stop is the raw sweep wick with no buffer or cap. Dashboard. |
| **Reversal Detection v3.2** | ATR-scaled reversal threshold | Labels are drawn back on the pivot bar after confirmation (retrospective). EMA-smoothed highs/lows add lag. |
| **SMC Institutional Clean Wave** | — | BUY/SELL badges are placed 10 bars in the past. |
| **Full Trendline + SMC** | Sweep definition (`wick beyond, close back`) | Confluence score double-counts and always adds +1 for "closed candle". |

## 2. Logic and maths

**Liquidity pools.** Resting stops cluster beyond obvious levels. The indicator tracks, per side (up to 6):

- **Swing pools** — confirmed swing highs/lows (`left` / `right` bars by preset). A swing is adopted on the bar it is confirmed and used only from then on.
- **Major pools** — previous-day high/low and opening-range high/low. They are replaced at each new session.

**Sweep state machine** (per pool, shown for a low → CE):

1. **Pierce** — a low trades more than `0.05 ATR` below the pool.
2. **Depth check** — if price goes more than `1.2 ATR` below, it is a breakdown, not a stop-hunt; the pool is dropped.
3. **Reclaim** — within the window (pierce bar included) a bar **closes** back above the pool by `0.03 ATR`.
4. **Displacement** — on that bar `close − sweep extreme ≥ 0.7 ATR` and the bar is bullish.

All four → signal, and the pool is consumed. No reclaim inside the window → the pool is dropped silently. A bar that sweeps and reclaims **both** sides is ambiguous and produces no signal.

The entry is the reclaim bar itself. The source indicators wait for a later swing break; here displacement on the reclaim bar is the confirmation, which removes several bars of delay.

A dashed line labelled **Sweep** marks the swept level from its origin to the signal bar.

## 3. Entry rules

| Signal | Conditions |
|---|---|
| **BUY CE** | A low-side pool is pierced, reclaimed and displaced as above (sell-side liquidity taken) |
| **BUY PE** | Mirror on a high-side pool (buy-side liquidity taken) |

## 4. STRONG BUY CE / STRONG BUY PE

Both must hold:

1. **Forceful rejection** — displacement ≥ 1.2 ATR.
2. **Significant liquidity** — at least one of: a major pool (previous-day or opening-range level); two or more pools swept by the same move (equal lows/highs cluster); or the sweep is *with* the ribbon trend (a stop-hunt pullback inside a trend).

## 5. Exits

| Event | Rule |
|---|---|
| **EXIT CE** | Close back below the swept level by `0.03 ATR` — the reclaim failed, leave before the stop |
| **EXIT PE** | Mirror |
| **Trailed stop** | Entry after T1, T1 after T2; a hit prints EXIT CE / EXIT PE |
| **Square-off** | First bar closing at or after 15:15 IST |
| **Reversal** | An opposite sweep signal closes the open trade first |

## 6. Stop loss

Structural reference: the **sweep extreme** (the low of the stop-hunt for CE). If price returns there the idea is wrong.
`distance = clamp(|close − extreme| + 0.15 ATR, 0.60 ATR, 1.80 ATR)`

This is normally the tightest stop in the suite. A stop hit before T1 prints **STOP LOSS**.

## 7. Targets

T1 = 1R, T2 = 2R, T3 = 3R. T3 closes the trade. For counter-trend sweeps, booking most of the position at T1/T2 is the realistic plan; T3 is usually reached only when the sweep is with the trend.

## 8. Underlying vs option premium

Chart levels are **underlying prices**. `opt ≈ ±x` on a label is `delta × points`, a first-order premium estimate that ignores gamma, theta and IV.

## 9. Instruments and timeframes

NIFTY, BANKNIFTY, SENSEX, FINNIFTY, liquid F&O stocks. No volume is used.

| Preset | Swing left / right | Reclaim window | Pool lifetime |
|---|---|---|---|
| 3m | 6 / 3 | 4 bars | 250 bars |
| 5m | 5 / 2 | 3 bars | 150 bars |
| 15m | 4 / 2 | 2 bars | 75 bars |
| Custom | inputs | input | input |

**Tuning:** too many weak signals → raise *Displacement* to 0.9–1.0. BANKNIFTY and high-beta stocks hunt deeper → raise *Maximum sweep depth* to 1.5. To trade only session levels, set *Pools tracked per side* to 2 and keep both major options on.

## 10. Alerts

Same scheme as the rest of the suite: one JSON message per event through `alert()` (*Any alert() function call*), plus one `alertcondition()` entry per signal name. Events exist only on closed bars.

## 11. Known limits

- It fades moves. On a one-way trend day a sweep against the trend can fail repeatedly; the 1.2 ATR depth cap and the early EXIT keep those losses small but do not remove them.
- A sweep that takes more bars than the reclaim window is ignored.
- No backtest was run and no performance is claimed.
