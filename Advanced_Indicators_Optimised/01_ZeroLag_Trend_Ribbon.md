# OPT·1 ZeroLag Trend Ribbon

**File:** `01_ZeroLag_Trend_Ribbon.pine` · Pine Script v6 · overlay
**Approach:** trend following — trend flip plus pullback re-entry
**Best in:** directional sessions, post-10:00 trend legs, trend days

All signals and levels are computed on the **underlying** (index spot/future or stock), on **closed bars only**.

---

## 1. Why it exists — what was kept and what was fixed

| Source indicator | Kept | Fixed |
|---|---|---|
| **ProMA+TP/SL** | Style presets, triple-MA trend state, *one signal per trend* ("trend memory"), India session filter, entry / SL / TP lines | Plain EMA 10/20/50 needs a full stack, so the signal arrives many bars into the move. Fixed-percent TP/SL (0.5 % / 0.3 %) ignores volatility and timeframe. Signals fire on the live bar. No exit logic. `lastTrend` never resets, so a long trend gives exactly one entry. |
| **Top Class Indicator** | Low-lag band idea | Its "EHMA" is `ema(2·ema(n) − ema(n))`, which is just an EMA smoothed twice — *more* lag, not less. `HULL > HULL[2]` flips on every 2-bar wiggle. 14 pivot lines clutter the chart. |
| **Infinity Algo** | ATR risk → R-multiple targets, filled ribbon | Signals use the live close. "Strong Buy" is defined by a fast MA *below* a slow MA, which is not a stronger setup. |
| **Avanti Master PRO** | State-gated signals | "Multi-timeframe" rows all show the chart timeframe. Bar-to-bar volume drives the score (unusable on index spot). Stops are fixed points per instrument. |

## 2. Logic and maths

**Zero-lag EMA.** `ZLEMA(n) = EMA(src + (src − src[lag]), n)` with `lag = ⌊(n−1)/2⌋`. An EMA of length *n* lags by about `(n−1)/2` bars; adding the difference against the delayed copy cancels most of that lag. Three lines are computed and only two are drawn:

- **fast** ZLEMA and **mid** ZLEMA — the two edges of the ribbon
- **baseline** EMA (slow) — not drawn; used only for the STRONG test

**Trend state with hysteresis.** `sep = fast − mid`.

- state → **bull** when `sep > band × ATR` **and** the mid line is rising
- state → **bear** when `sep < −band × ATR` **and** the mid line is falling
- otherwise the state keeps its last value

This is a Schmitt trigger: small crossings inside the band do not flip the state, which is what removes most sideways whipsaw. The band scales with ATR, so it adapts to each instrument and timeframe.

**Chop guard.** `rangeN = (highest high − lowest low over the mid length) / ATR`. A random walk covers roughly 5–6 ATR in 21 bars; below 4 ATR price is compressed and trend entries are skipped — unless the trigger is itself an impulse (see below), so a genuine launch out of a tight range is not blocked.

**Impulse.** `(close − close[3]) / ATR` — 3-bar velocity in ATR units.

## 3. Entry rules

| Signal | Conditions (all on the closed bar) |
|---|---|
| **BUY CE — flip** | State changes to bull; chop guard passes |
| **BUY CE — pullback re-entry** | State already bull, `sep > 0`, mid rising; a low touched the ribbon midline within the last 3 bars; close back above the fast line, above the previous high, bullish bar; no open trade; re-entries used this leg < limit (default 2) |
| **BUY PE** | Mirror of the above |

A flip that happens outside the entry window is not chased; the pullback re-entry is the way back into that trend.

## 4. STRONG BUY CE / STRONG BUY PE

All three must hold on the entry bar:

1. **Higher timeframe agrees** — fast ZLEMA above mid ZLEMA on the last *closed* higher-timeframe bar.
2. **Right side of the baseline** — close above the slow EMA.
3. **Impulse** — 3-bar move ≥ 1.0 ATR in the trade direction.

That is a with-trend entry on two timeframes that starts with real velocity, not an extra oscillator vote.

## 5. Exits

| Event | Rule |
|---|---|
| **EXIT CE** | Fast line below mid line **and** close below the mid line (ribbon twist confirmed by price). This comes before the opposite flip, which needs the full hysteresis band. |
| **EXIT PE** | Mirror |
| **Trailed stop** | After T1 the stop moves to entry, after T2 to T1. A trailed-stop hit prints EXIT CE / EXIT PE. |
| **Square-off** | First bar closing at or after 15:15 IST |
| **Reversal** | An opposite entry closes the open trade first |

## 6. Stop loss

Structural reference: lowest low (CE) or highest high (PE) of the last *N* bars (N by preset).
`distance = clamp(|close − reference| + 0.15 ATR, 0.60 ATR, 1.80 ATR)`

The stop is tested on the bar's high/low before targets (conservative when one bar spans both). A stop hit before T1 prints **STOP LOSS**.

## 7. Targets

T1 = 1R, T2 = 2R, T3 = 3R, where R is the stop distance. T3 closes the trade. All three are configurable.

## 8. Underlying vs option premium

Every level on the chart is an **underlying price**. The `opt ≈ ±x` figure on a level label is `delta × underlying points` — a first-order estimate of the premium change that ignores gamma, theta and IV. Set *Assumed option delta* to the strike you trade (≈ 0.50 ATM). Use the underlying level as the trigger, and place the actual premium stop in your broker terminal.

## 9. Instruments and timeframes

NIFTY, BANKNIFTY, SENSEX, FINNIFTY, liquid F&O stocks. No volume is used anywhere.

| Preset | Fast | Mid | Baseline | Stop swing | Auto HTF |
|---|---|---|---|---|---|
| 3m | 8 | 21 | 55 | 6 bars | 15m |
| 5m | 9 | 21 | 50 | 5 bars | 15m |
| 15m | 8 | 18 | 40 | 4 bars | 60m |
| Custom | input | input | input | input | input |

`Auto` selects the row from the chart timeframe. Other intraday timeframes use the nearest row.

**Tuning:** more whipsaw → raise *Flip hysteresis* (0.12–0.15) or *Chop guard* (4.5–5). Too few signals on a quiet stock → lower *Chop guard* to 3.5 or raise *Max pullback re-entries*.

## 10. Alerts

- **alert()** — create one alert with condition *Any alert() function call*. Each event sends one JSON message: `{"indicator","signal","ticker","tf","time","basis":"underlying","close", "entry","stop","t1","t2","t3","assumed_delta","est_premium_risk"}` (levels on entry signals only).
- **alertcondition()** — one entry per signal name in the alert dialog.

Events exist only on closed bars, so no alert repeats or disappears.

## 11. Known limits

- It is a trend follower: in a narrow two-sided session it will take losses until the chop guard engages.
- The first signal after a gap open is deliberately delayed to 09:30.
- No backtest was run and no performance is claimed. Validate on your own instruments before using real capital.
