# OPT·2 Opening Range Breakout

**File:** `02_Opening_Range_Breakout.pine` · Pine Script v6 · overlay
**Approach:** session breakout — first quality close outside the opening range
**Best in:** the first half of the session, gap days, trend days that start from a tight open

All signals and levels are computed on the **underlying**, on **closed bars only**.

---

## 1. Why it exists — what was kept and what was fixed

None of the source indicators models the Indian opening auction. They treat 09:15 like any other bar, so the opening gap distorts their moving averages and ATR and they fire into the first, most random minutes.

| Source indicator | Kept | Fixed |
|---|---|---|
| **ProMA+TP/SL** | India session window, entry / SL / TP lines | A 09:15–15:15 window with no opening-range concept; fixed-percent stops |
| **Avanti Master PRO** | Break of the prior bar's high as a trigger | Volume spike is mandatory (unusable on index spot); fixed-point stops |
| **BS-GR-Combo** | Range box and "ranging / trending" idea | Range is recomputed on the last bar only (repaints); depends on an external library |
| **SMC Engine** | Daily reset of intraday state | Reset clears only part of the state |

## 2. Logic and maths

**Opening range (OR).** High and low of the first *N* minutes of the session (15 or 30 by preset). The range is frozen when the window ends and drawn as two dotted lines labelled *OR High* / *OR Low*.

**Session statistics** are built from the chart's own bars — no `request.security` call:

- previous close (`pdc`)
- average range of the last five completed sessions

**Armed breakout.** Each side starts the day *armed*. A side fires when the bar:

1. **closes** beyond the range by at least `0.10 ATR`
2. closes in the outer part of its own range (*close location* ≥ 0.60 for CE) — this rejects wick-only pokes
3. is not already extended more than `1.5 ATR` beyond the range (no late entries)
4. passes the optional volume test (off by default; ignored when the symbol has no volume)

After firing, the side is disarmed. It re-arms only after price has **closed back inside the range**, and only while the daily limit (default 2 per side) allows. That gives one signal per genuine attempt and no repeats while price sits outside the range.

## 3. Entry rules

| Signal | Conditions |
|---|---|
| **BUY CE** | OR complete; upside armed; quality close above OR High as defined above |
| **BUY PE** | Mirror below OR Low |

## 4. STRONG BUY CE / STRONG BUY PE

All three must hold:

1. **Narrow range** — OR width ≤ 0.30 × average day range. A tight open leaves room for the day to expand and gives a small stop relative to the potential move.
2. **First attempt** — no breakout on either side has fired yet today. A side that already failed has shown there is opposing interest.
3. **Right side of yesterday's close** — close above `pdc` for CE, below for PE. The breakout is with the day's net direction rather than merely filling a gap.

## 5. Exits

| Event | Rule |
|---|---|
| **EXIT CE** | Close back below `OR High − 0.10 ATR` (failed breakout), **or** ribbon fast line below slow line with close below the slow line |
| **EXIT PE** | Mirror |
| **Trailed stop** | Entry after T1, T1 after T2; a hit prints EXIT CE / EXIT PE |
| **Square-off** | First bar closing at or after 15:15 IST |
| **Reversal** | An opposite breakout closes the open trade first |

## 6. Stop loss

Structural reference: the lower of the breakout bar's low and OR High (CE); the higher of the bar's high and OR Low (PE). The classic "other side of the range" stop is far too wide for an option buyer, so it is not used.
`distance = clamp(|close − reference| + 0.15 ATR, 0.60 ATR, 1.80 ATR)`

A stop hit before T1 prints **STOP LOSS**.

## 7. Targets

T1 = 1R, T2 = 2R, T3 = 3R. T3 closes the trade. Configurable.

## 8. Underlying vs option premium

Chart levels are **underlying prices**. `opt ≈ ±x` on a label is `delta × points`, a first-order premium estimate that ignores gamma, theta and IV. On opening breakouts IV is often still falling from the open, so the real premium gain can be smaller than the estimate.

## 9. Instruments and timeframes

NIFTY, BANKNIFTY, SENSEX, FINNIFTY, liquid F&O stocks. For stocks, *Require volume expansion* is worth enabling.

| Preset | Opening range | First possible signal |
|---|---|---|
| 3m | 15 min (5 bars) | close of the 09:30–09:33 bar |
| 5m | 15 min (3 bars) | close of the 09:30–09:35 bar |
| 15m | 30 min (2 bars) | close of the 09:45–10:00 bar |
| Custom | input minutes | first bar after the window |

**Tuning:** too many failed breaks → raise *Breakout buffer* (0.15–0.20) or *Close location* (0.70). Volatile stock → lower *Max distance beyond the range* to 1.0.

## 10. Alerts

Same scheme as the rest of the suite: one JSON message per event through `alert()` (*Any alert() function call*), plus one `alertcondition()` entry per signal name. Events exist only on closed bars.

## 11. Known limits

- Needs one completed session on the chart before it signals, and one more for the STRONG test.
- On a wide-range open (large gap, event day) the range is already most of the day's move; signals still fire but will not be STRONG.
- Afternoon signals are rare by design. Use OPT·1 or OPT·5 for later-session moves.
- No backtest was run and no performance is claimed.
