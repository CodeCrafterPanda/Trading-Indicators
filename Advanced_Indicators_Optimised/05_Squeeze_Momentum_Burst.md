# OPT·5 Squeeze Momentum Burst

**File:** `05_Squeeze_Momentum_Burst.pine` · Pine Script v6 · overlay
**Approach:** volatility expansion — break of a volatility coil with rising momentum
**Best in:** midday consolidations that resolve, pre-move coils, expiry-day range expansions

All signals and levels are computed on the **underlying**, on **closed bars only**.

---

## 1. Why it exists — what was kept and what was fixed

Option buyers are long volatility. Buying a directional move *out of* compression is the one setup where delta and vega work together; buying inside the compression only pays theta.

| Source indicator | Kept | Fixed |
|---|---|---|
| **Brahmastra (MACD + Bollinger block)** | Bollinger-based volatility reading | Signals use `[1]`/`[2]` lags (always a bar late); a new line is drawn on every signal with no state |
| **Brahmastra ("CHOR candle")** | Expansion-bar concept | Depends on lower-timeframe volume — unusable on index spot |
| **Avanti Master PRO** | The idea of a "is it moving" strength reading | ADX(14) is smoothed twice by construction, so it reports expansion after the move has started |
| **SMC Institutional Clean Wave** | Standard-deviation band | A −2.5 SD line is projected as a "target"; it is a statistical extreme, not a trade level |
| **Infinity Algo** | ATR risk model | 61 RSI colour tiers with duplicate and missing entries add nothing to the signal |

## 2. Logic and maths

**Squeeze.** `BBmult × stdev(close, n) < KCmult × ATR(n)` — the Bollinger band is inside the Keltner channel. Close-to-close dispersion has shrunk inside the average true range. Volume is not involved.

**Coil.** Consecutive squeeze bars form a coil. The indicator records:

- its **length** in bars (stored energy)
- its **box** — highest high and lowest low of the squeeze bars

A short pause in the squeeze (≤ release window) does not reset the coil.

**Momentum.** `linreg(close − (DonchianMid + SMA)/2, n) / ATR` — the least-squares value of price relative to the centre of its recent range, in ATR units. Its sign gives direction and its slope gives acceleration.

**Breakout.** While the coil is live (still squeezed, or within the release window) and long enough, a bar must:

1. **close** beyond the box by `0.05 ATR` — tested against the box as it stood *before* that bar
2. close in the outer part of its own range (*close location* ≥ 0.60 for CE)
3. have momentum on the breakout side and rising

One signal per coil. The next squeeze bar starts a new coil, so a prolonged squeeze whose first break fails can set up again.

The ribbon is **grey while the market coils** and takes a colour only when momentum and the ribbon agree. A dashed line labelled **Squeeze** marks the broken edge of the box.

## 3. Entry rules

| Signal | Conditions |
|---|---|
| **BUY CE** | Live coil of at least the minimum length; quality close above the box high; momentum > 0 and rising |
| **BUY PE** | Mirror below the box low |

## 4. STRONG BUY CE / STRONG BUY PE

All must hold:

1. **Long coil** — squeeze bars ≥ the STRONG length (10 on 5m). The premise: the longer the compression, the more stops and breakout orders build up at its edges.
2. **Thrust bar** — breakout bar range ≥ 1.3 ATR.
3. **Close at the extreme** — close in the top 25 % of the bar for CE (bottom 25 % for PE).

## 5. Exits

| Event | Rule |
|---|---|
| **EXIT CE** | Momentum falling for two bars **and** close below the ribbon fast line; **or** momentum below zero |
| **EXIT PE** | Mirror |
| **Trailed stop** | Entry after T1, T1 after T2; a hit prints EXIT CE / EXIT PE |
| **Square-off** | First bar closing at or after 15:15 IST |
| **Reversal** | An opposite coil breakout closes the open trade first |

The momentum-fade exit is the earliest in the suite. An expansion that stalls is exactly when option premium starts to bleed.

## 6. Stop loss

Structural reference: the higher of the box midpoint and the breakout bar's low (CE); mirror for PE. A breakout that returns to the middle of its coil has failed.
`distance = clamp(|close − reference| + 0.15 ATR, 0.60 ATR, 1.80 ATR)`

ATR is depressed inside a squeeze, so stops here are small in points. A stop hit before T1 prints **STOP LOSS**.

## 7. Targets

T1 = 1R, T2 = 2R, T3 = 3R. T3 closes the trade. Because R is small after a squeeze, 2R–3R is a normal expansion rather than a stretch.

## 8. Underlying vs option premium

Chart levels are **underlying prices**. `opt ≈ ±x` on a label is `delta × points`, a first-order premium estimate that ignores gamma, theta and IV. If IV rises with the expansion the real premium gain can exceed the estimate; the estimate deliberately does not assume that.

## 9. Instruments and timeframes

NIFTY, BANKNIFTY, SENSEX, FINNIFTY, liquid F&O stocks. No volume is used.

| Preset | Squeeze length | Minimum coil | STRONG coil |
|---|---|---|---|
| 3m | 20 | 6 bars | 14 bars |
| 5m | 20 | 4 bars | 10 bars |
| 15m | 14 | 3 bars | 6 bars |
| Custom | input | input | input |

**Tuning:** too few signals → raise *Keltner multiplier* to 1.8–2.0 (looser squeeze). Too many small coils → lower it to 1.2 or raise *Minimum coil*.

## 10. Alerts

Same scheme as the rest of the suite: one JSON message per event through `alert()` (*Any alert() function call*), plus one `alertcondition()` entry per signal name. Events exist only on closed bars.

## 11. Known limits

- No coil, no signal. On a day that trends from the open it may stay silent.
- A coil can break one way, fail and break the other. The momentum-fade exit and the "one signal per coil" rule limit the damage but do not prevent the first loss.
- No backtest was run and no performance is claimed.
