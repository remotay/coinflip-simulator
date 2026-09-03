# Coin Flip Bankroll Simulator

A single-file HTML5 toy for learning **optimal bet sizing** by discovering it the hard way.

You start with **$25** and a coin you can rig. Reach **$1,000,000,000,000** to win; drop below **$0.25**
and you're out. Two sliders are the whole game:

- **P(heads)** — how biased the coin is, 0–100%
- **Bet size** — what fraction of your bankroll you wager on every flip

Flip one at a time, or turn on auto-flip (up to 1,200 flips/sec) and watch the bankroll chart compound.

A **Strategy** dropdown picks how the bet slider is applied:

- **Fixed fraction** — wager the same fraction of your bankroll on every flip.
- **Martingale** — the slider sets a *base* bet; every loss doubles the wager, every win resets it to base.
  When the doubled wager exceeds what you have, you go all-in. The chart draws the wager on every flip
  alongside the bankroll, so the doubling staircase is visible each time a streak builds.

## The point

Most people set a big edge, bet most of their bankroll, and go broke in a dozen flips. A 55% coin is a
genuinely winning game — and at a 90% bet size it still ruins you, because expected *growth* is
negative even though expected *value* is positive.

So the site tells you nothing up front. No formulas, no advice. Only after you bust does it unlock a
post-mortem: the Kelly criterion panel, and a chart of long-run growth rate against every possible bet
size with your bet marked on it. Win instead, and it stays hidden — you clearly didn't need it.

## The math (spoilers)

Each flip pays even money, so bankroll growth per flip is

```
g(f) = p·ln(1 + f) + (1 − p)·ln(1 − f)
```

which is maximised at the Kelly fraction `f* = 2p − 1`. Betting above `f*` grows slower *and* risks more;
past roughly `2f*` growth turns negative and ruin becomes near-certain regardless of your edge.

## Running it

Open `index.html` in any browser. No build, no dependencies, no network — the charts are hand-drawn
on `<canvas>`.

Keys: <kbd>Space</kbd> flip · <kbd>A</kbd> auto · <kbd>R</kbd> reset
