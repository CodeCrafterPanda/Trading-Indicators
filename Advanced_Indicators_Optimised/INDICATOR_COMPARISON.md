# Advanced_Indicators_Optimised — Suite Comparison

Five Pine Script v6 overlay indicators for **Indian intraday options buying**, built after auditing the 15 scripts in `Advanced Indicators/` and `Indicators/ProMA+TP_SL`. Each one trades a different market behaviour. They share one trade engine, one signal vocabulary and one visual design.

> **Status.** The scripts were written and statically checked (structure, indentation, bracket balance, undeclared and duplicate identifiers). They have **not** been compiled inside TradingView from this environment, and **no backtest was run**. No profitability or win-rate claim is made anywhere in this folder. Suitability ratings below are *expected by design*, not measured.

---

## 1. At a glance

| | OPT·1 ZeroLag Trend | OPT·2 Opening Range | OPT·3 Liquidity Sweep | OPT·4 Break & Retest | OPT·5 Squeeze Burst |
|---|---|---|---|---|---|
| **Approach** | Trend following | Session breakout | Reversal | Pullback continuation | Volatility expansion |
| **Trigger** | Zero-lag ribbon state flip, or pullback into the ribbon | First quality close outside the opening range | Pierce of a liquidity pool → reclaim → displacement | Close through a swing (BOS/CHoCH) → retest holds | Close out of a volatility coil with rising momentum |
| **Enters** | Early in a new leg / on pullbacks | On the break | Against the last push | After the break, on the pullback | On the break |
| **Stop anchored to** | Recent swing low/high | Breakout bar / range edge | Sweep extreme | Retest low / broken level | Coil midpoint / breakout bar |
| **STRONG means** | HTF agrees + baseline side + 3-bar impulse | Narrow range + first attempt + right side of prior close | Large displacement + major level, cluster, or with-trend | Displacement break + HTF agrees | Long coil + thrust bar closing at its extreme |
| **Own exit rule** | Ribbon twist confirmed by price | Close back inside the range / ribbon turns | Close back through the swept level | Opposite structure break / level gives way | Momentum fade / sign change |
| **Higher timeframe** | Yes (closed bars) | No | No | Yes (closed bars) | No |
| **Volume** | Not used | Optional filter, auto-ignored if absent | Not used | Not used | Not used |
| **Chart marker** | — | OR High / OR Low | "Sweep" line | "BOS" / "CHoCH" line | "Squeeze" line |
| **Signal frequency** | Medium | Low (≤ 2 per side per day) | Medium | Low–medium | Low |

---

## 2. What is identical in all five

### Signal vocabulary

`BUY CE` · `STRONG BUY CE` · `BUY PE` · `STRONG BUY PE` · `EXIT CE` · `EXIT PE` · `STOP LOSS` · `TARGET 1` · `TARGET 2` · `TARGET 3`

CE = long the underlying, PE = short the underlying. Signals come from the underlying's price action, never from an option premium chart.

### Trade engine

| Rule | Detail |
|---|---|
| One trade at a time | A same-direction signal while in a trade is ignored (no repeated entries). An opposite signal closes the trade (`EXIT`) and opens the new one on the same bar. |
| Stop | `distance = clamp(structural distance + 0.15 ATR, 0.60 ATR, 1.80 ATR)`. Structure decides where; ATR keeps it outside noise and caps it so an option buyer never carries a distant stop. |
| Targets | 1R / 2R / 3R of the stop distance. T3 closes the trade. |
| Trail | Stop to entry after T1, to T1 after T2. A trailed-stop hit prints `EXIT CE` / `EXIT PE`; only the initial stop prints `STOP LOSS`. |
| Bar order | On a bar that touches both the stop and a target, the stop is taken first (conservative). |
| Session | First entry when a bar closes at or after 09:30 IST, last at 14:45, square-off at 15:15. All three are inputs; the filter can be switched off for 24-hour symbols. |

Waiting until 09:30 is how the suite handles **opening gaps**: the gap bar and the first 15 minutes cannot trigger a trade, and OPT·2 turns that same window into its setup.

### Underlying levels vs option premium

Every line on the chart is an **underlying price**. Level labels add `opt ≈ ±x`, which is `assumed delta × underlying points`. It is a first-order estimate: it ignores gamma, theta and IV change. Use it to size the trade and to sanity-check the premium stop you place with your broker; do not treat it as a premium target.

Worked example (illustrative numbers): entry 24,820, stop 24,790, delta 0.50 → risk 30 underlying points ≈ 15 premium points; T1 at 24,850 ≈ +15, T2 at 24,880 ≈ +30.

### Non-repainting construction

- All signal, stop, target and exit logic runs inside `barstate.isconfirmed`.
- Swings (`ta.pivothigh/low`) are used from their confirmation bar onward and are never drawn or signalled in the past.
- Higher-timeframe values use `expression[1]` with `lookahead_on` — the last *closed* higher-timeframe bar, with no future data.
- Previous-day and opening-range statistics are built from the chart's own bars.
- When a stop trails, the old stop line is ended and a new segment starts, so the drawn history matches what was known at the time.

### Visual design (from `Reference-Look.png`)

- One smooth ribbon: five interpolated edges, four graded fills, bright leading edge. Green = bullish state, red = bearish, grey = neutral / coiling. Colour intensity scales with ribbon width in ATR units.
- Entry labels on the bar: solid green below for CE, solid red above for PE; STRONG is larger and fully saturated.
- Dark event labels for `TARGET n`, `EXIT`, red for `STOP LOSS`.
- Dashed white entry line, red stop line, green target lines with dark labels (`Target 1 (1R)` …) for the **current trade only**; they are replaced by the next trade.
- One short dashed setup marker where the method has one (BOS, Sweep, Squeeze, OR High/Low).
- No dashboards, tables, panels, watermarks, bar colouring or background washes.

### Alerts and automation

- **`alert()`** — create one alert with condition *Any alert() function call* and paste your webhook URL. Each event sends one JSON object:

```json
{"indicator":"OPT1 ZeroLag Trend Ribbon","signal":"STRONG BUY CE","ticker":"NIFTY","tf":"5",
 "time":1764676500000,"basis":"underlying","close":24820.00,
 "entry":24820.00,"stop":24790.00,"t1":24850.00,"t2":24880.00,"t3":24910.00,
 "assumed_delta":0.5,"est_premium_risk":15.00}
```

  Exit, stop and target events carry the first seven fields only.
- **`alertcondition()`** — one entry per signal name, for traders who want separate alerts.
- Events exist only on closed bars, and the engine holds one trade at a time, so duplicates cannot occur.

---

## 3. Strengths and weaknesses

### OPT·1 ZeroLag Trend Ribbon
**Strengths.** Catches a new leg within a few bars of the turn; pullback re-entry keeps it involved in long trends; hysteresis and the chop guard remove most small crossings.
**Weaknesses.** Still a trend follower — a wide, two-sided session produces losing flips. Zero-lag lines overshoot on sharp spikes.

### OPT·2 Opening Range Breakout
**Strengths.** Built around the one structural event every Indian session has. Clear levels, at most two attempts per side, failed-breakout exit.
**Weaknesses.** Useful mainly before midday. On a wide opening range the move is often spent. Nothing to trade on a day that stays inside its range.

### OPT·3 Liquidity Sweep Reversal
**Strengths.** Tightest stop in the suite, so a small premium risk per trade. Turns the false breakouts that hurt the other four into setups.
**Weaknesses.** Counter-trend by nature; against a one-way trend it can be wrong several times. Depends on a clean reclaim within a few bars.

### OPT·4 Structure Break & Retest
**Strengths.** Enters after confirmation yet close to a tested level. The exit reference trails with structure. Reads cleanly on stair-step trends.
**Weaknesses.** Misses breaks that never retest. Swing confirmation adds 2–3 bars before a level exists.

### OPT·5 Squeeze Momentum Burst
**Strengths.** Trades the moment an option buyer wants — expansion out of compression. Small stops because ATR is depressed. Earliest exit on a stall.
**Weaknesses.** Fewest signals. Silent on days that trend from the open. A coil can break one way, fail, and break the other.

---

## 4. Expected market suitability

● designed for it · ◐ usable with care · ○ expect poor results

| Condition | OPT·1 | OPT·2 | OPT·3 | OPT·4 | OPT·5 |
|---|---|---|---|---|---|
| Trend day | ● | ● | ○ | ● | ◐ |
| Range / sideways day | ○ | ◐ | ● | ○ | ◐ |
| Gap and go | ◐ | ● | ○ | ◐ | ○ |
| Gap and fade / reversal | ◐ | ◐ | ● | ◐ | ○ |
| Tight consolidation resolving | ◐ | ○ | ○ | ◐ | ● |
| False breakouts / stop-hunts | ○ | ○ | ● | ◐ | ○ |
| First 45 minutes | ○ | ● | ◐ | ○ | ○ |
| Midday | ◐ | ○ | ● | ◐ | ● |
| After 13:30 trend leg | ● | ○ | ◐ | ● | ● |
| Expiry day (fast premium decay) | ◐ | ● | ◐ | ◐ | ● |

---

## 5. Recommended usage

**Load one or two, not five.** Each adds a ribbon, labels and five level lines. Two complementary methods on one chart is the practical limit.

| If you want… | Use |
|---|---|
| One general-purpose tool | **OPT·1** on 5m |
| A morning plan | **OPT·2**, then switch to OPT·1 or OPT·4 after the first hour |
| Trend + pullback discipline | **OPT·1** (direction) with **OPT·4** (entry at a level) |
| Protection against traps on range days | **OPT·3** alone, or beside OPT·2 — a failed opening breakout is frequently an OPT·3 signal the other way |
| Fewer, higher-quality expansion trades | **OPT·5**, taking STRONG signals only |

**Timeframes.** 5m is the default for all five. Use 3m on BANKNIFTY or for faster scalps and accept more noise. Use 15m for fewer trades with wider stops in points; ATR scaling keeps the logic the same. `Timeframe preset = Auto` picks the profile for you.

**Instruments.** Because every threshold is in ATR units, the same settings carry across NIFTY, BANKNIFTY, SENSEX and FINNIFTY. For F&O stocks, enable the volume filter in OPT·2 and consider a higher *Minimum stop distance* (0.75 ATR) on thin names.

**Automation.** Route each indicator to its own webhook or tag by the `indicator` field. The indicators do not know about each other's positions; if two are automated on the same symbol, your execution layer must decide which one owns the position.

**When two indicators disagree.** Treat it as information: OPT·1 bullish with an OPT·3 `BUY PE` usually means price has just taken liquidity above a high inside an up-trend — reduce size or wait for OPT·4 to show which side holds.

**Strike and premium.** ATM or one strike ITM keeps delta near the assumed 0.5–0.65, so the on-chart estimate stays meaningful. Far OTM options break the delta approximation and decay fastest.

---

## 6. Cross-cutting flaws found in the source indicators

| Flaw | Where it appeared | How the suite avoids it |
|---|---|---|
| Signals on the live bar | ProMA, Infinity Algo, Avanti Master | Everything inside `barstate.isconfirmed` |
| Labels back-dated to the pivot bar | Clean Wave PRO, Reversal Detection v3.2 | Swings used from confirmation onward only |
| Recalculated on the last bar | BS-GR-Combo range and candles | No `barstate.islast` logic |
| Fake multi-timeframe | Avanti Master (four rows, one value) | Real `request.security`, closed HTF bars |
| Mandatory volume | Avanti Master, Brahmastra "CHOR" | Volume unused, or optional and auto-ignored |
| Fixed-point / fixed-percent stops and targets | ProMA, Avanti Master, SMC Zone Tracker | Structure + ATR clamp, R-multiple targets |
| No exit logic | ProMA, SMC OB + BOS/CHoCH, Full Trendline + SMC | Stop, three targets, trail, method-specific exit, square-off |
| No signal state → repeats | SMC OB + BOS/CHoCH, Clean Wave PRO, SMC Engine | One-trade state machine, consumed levels |
| "Strong" that is not stronger | Infinity Algo | Each STRONG rule is a stated structural reason |
| Inflated confluence scores | Full Trendline + SMC, Avanti Master | No scores; explicit conditions |
| Heavy loops every bar | Brahmastra, Full Trendline + SMC, SMC OB | A handful of pools per side (default 6); no box scans |
| Lagging "low-lag" maths | Top Class EHMA (EMA of EMA) | True zero-lag EMA |
| Dashboards, watermarks, external libraries | Most SMC scripts, BS-GR-Combo, Infinity Algo | None |

---

## 7. Maintenance notes

- Each `.pine` file is standalone. The blocks marked **SUITE COMMON · PART A** and **PART B** are byte-identical in all five files; a change to the trade engine, visuals or alerts must be made in all five.
- The section between them (**INDICATOR LOGIC**) is unique to each file and only has to supply: `sigCE`, `sigPE`, `strongCE`, `strongPE`, `stopRefCE`, `stopRefPE`, `exitCE`, `exitPE`, `ribFast`, `ribSlow`, `ribState`.
- To install: open the Pine Editor, paste one file, *Add to chart*.

## 8. Files

| File | Purpose |
|---|---|
| `01_ZeroLag_Trend_Ribbon.pine` / `.md` | Trend following |
| `02_Opening_Range_Breakout.pine` / `.md` | Session breakout |
| `03_Liquidity_Sweep_Reversal.pine` / `.md` | Reversal |
| `04_Structure_Break_Retest.pine` / `.md` | Pullback continuation |
| `05_Squeeze_Momentum_Burst.pine` / `.md` | Volatility expansion |
| `INDICATOR_COMPARISON.md` | This document |
