# Betting Calculators

A single-page, no-dependency HTML tool for sports betting math. Everything runs client-side in the browser — no server, no build step, no external libraries.

**Live site:** https://cftodd.github.io/arb-calculator/

The page has four tabs: **Arbitrage Calculator**, **Odds Converter**, **Kelly Criterion**, and **Wager Calculator**.

---

## Arbitrage Calculator

Given the odds on both sides of an event (e.g. from two different sportsbooks), calculates how to split a total stake so the payout is identical regardless of which side wins — and tells you whether that split is a true arbitrage (guaranteed profit) or a guaranteed loss.

**Inputs:**
- Total stake ($)
- American odds for Bet 1
- American odds for Bet 2

**Outputs:**
- Stake and payout for each bet
- **Total payout** — the guaranteed payout, same for either outcome
- **Total profit** — total payout minus total stake
- **ROI** — profit as a percentage of total stake
- **Combined implied probability** — sum of both bets' implied win probabilities
- A status message: arbitrage found (profit locked in) or no arbitrage (this split guarantees a loss)

**Formulas:**
- Decimal odds: positive → `1 + (odds / 100)`, negative → `1 + (100 / |odds|)`
- Implied probability: `1 / decimal odds`
- Stake per bet: `total stake × (implied probability / combined implied probability)`
- Combined implied probability under 100% = arbitrage opportunity; over 100% = guaranteed loss
- ROI = `(1 − P) / P`, where `P` is the combined implied probability (not `1 − P`)

---

## Odds Converter

Converts between the three common ways of expressing betting odds. Type a value into any one field and the other two update automatically.

**Fields:**
- American odds (e.g. `+150`, `-110`)
- Decimal odds (e.g. `2.50`)
- Implied probability (as a %, e.g. `40`)

**Formulas:**
- Decimal → American: if decimal ≥ 2, `american = (decimal − 1) × 100`; otherwise `american = −100 / (decimal − 1)`
- American → Decimal: positive odds → `1 + odds/100`; negative odds → `1 + 100/|odds|`
- Decimal → Implied probability: `1 / decimal odds` (shown as a %)
- Implied probability → Decimal: `100 / probability`
- Implied probability → American: if probability > 50%, `−(prob / (100 − prob)) × 100`; otherwise `((100 − prob) / prob) × 100`

---

## Kelly Criterion

Calculates how much of your bankroll to stake on a bet, given the odds you're getting and your own estimate of the chance of winning.

**Inputs (in order):**
- **Bankroll ($)** — commas are added as you type (`20000` becomes `20,000`)
- **Odds** — type it any way you like: American, decimal, or a percentage (implied probability)
- **Winning probability** — same: American, decimal, or a percentage
- **Kelly multiplier** — type any value, or tap a preset: `0.1`, `0.25`, `0.5`, `1`

There are no format toggles. Odds and Winning probability read whatever is typed, and a line under each box shows how it was read and the equivalent in all three formats.

| You type | Read as |
|---|---|
| `+150`, `-110`, or any number of 100 or more (`150`) | American odds |
| `40%` or `0.4` | A percentage |
| `2.5x` | Decimal odds |
| `2.5` (Odds box) | Decimal odds |
| `55` (Winning probability box) | A percentage (55%) |

A plain number like `1.82` is genuinely ambiguous in the Winning probability box (1.82% or decimal odds of 1.82), so it is read as a percentage. Add an `x` (`1.82x`) to enter decimal odds there.

**Outputs:**
- **Recommended stake** and **% of bankroll** at the chosen multiplier
- **Full Kelly** — the full-Kelly fraction of bankroll
- **Edge** — expected profit per $1 staked
- A **sizing table** (can be hidden) showing % of bankroll, stake, and profit if the bet wins at each of 0.1×, 0.25×, 0.5×, and 1×, with the current multiplier highlighted
- A "no edge" message when the odds don't beat your win probability (stake is $0)

**Formulas:**
- `b = decimal odds − 1`, `p = win probability`, `q = 1 − p`
- Full Kelly fraction: `f* = (b × p − q) / b`
- Stake: `bankroll × f* × multiplier` (if `f*` ≤ 0, there is no edge and the stake is $0)
- Edge: `p × decimal odds − 1`

Fractional Kelly (e.g. 0.25×) is common because full Kelly assumes your win probability estimate is exact.

---

## Wager Calculator

Tracks up to 10 individual bets at once and rolls them up into totals.

**Inputs (per row):**
- Stake ($)
- American odds (e.g. `+2000`, `-150`)

**Outputs:**
- Payout per bet
- **Total stake** — sum of all stakes entered
- **Total payout** — sum of all individual payouts
- **Total profit** — total payout minus total stake
- **Average odds** — the stake-weighted blend of all bets, shown as American odds

**Formulas:**
- Positive odds: `profit = stake × (odds / 100)`
- Negative odds: `profit = stake × (100 / |odds|)`
- `payout = stake + profit`
- `average odds` = `total payout ÷ total stake` (the stake-weighted average decimal odds), converted back to American odds

Average odds is calculated through decimal odds rather than by averaging the raw American numbers. American odds aren't a linear scale, so averaging them directly can produce values between -99 and +99, which aren't valid American odds.

---

## Tech

Plain HTML, CSS, and vanilla JavaScript — no frameworks, no build tools, no dependencies. Everything recalculates live as you type. Nothing is saved between sessions; refreshing the page clears all fields.
