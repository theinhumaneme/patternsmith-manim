---
title: "Currency Arbitrage as a Negative Cycle"
slug: "currency-arbitrage"
description: "Detect currency arbitrage in O(n³): take logs, flip the sign, and run Bellman–Ford for a negative cycle, with pseudocode, both proofs and the running time."
summary: "Three currencies, no fees, and a loop of trades that turns 1 unit into 6/5. Take logs, flip the sign, find the negative cycle: arbitrage detection with Bellman–Ford as a black box."
date: 2026-11-26T00:00:00-05:00
lastmod: 2026-11-26T00:00:00-05:00
draft: false
weight: 50
categories: ["Algorithms"]
tags: ["graphs", "bellman-ford", "negative-cycle", "arbitrage", "logarithms"]
contributors: []
pinned: false
homepage: false
params:
  seo:
    title: "Currency Arbitrage as a Negative Cycle: Logs, Bellman–Ford and Proofs"
    description: "Detect currency arbitrage in O(n³): take logs, flip the sign, and run Bellman–Ford for a negative cycle, with pseudocode, both proofs and the running time."
    canonical: ""
    robots: ""
---

Three currencies, no fees, and a loop of trades that quietly turns one unit into six fifths of a unit. How do
you find such a loop in a market with *n* currencies, without listing every loop? The trick is to turn a money
machine into a **negative cycle**, and then use a tool you already built.

This lesson solves Problem 2 of CS 5800 Practice Set 6 (optional and ungraded). It uses the Bellman–Ford
procedure from [Problem 1](/blog/algorithms/bellman-ford-dp/) as a black box. Prefer to watch? The narrated
video (about 11 minutes) follows the same sections with the same table, numbers and code.

{{< lesson-video youtube="M4-a_QDbytE" title="Currency Arbitrage as a Negative Cycle" >}}

## Free money in three trades

Here's the exchange table from the practice set. Three currencies, called A, B and C. Each entry says how many
units of the **column** currency you get for one unit of the **row** currency.

| From \ to | A | B | C |
|---|---|---|---|
| A | 1 | 2 | 5 |
| B | 1/2 | 1 | 3 |
| C | 1/5 | 1/3 | 1 |

For example, 1 A buys 2 B. Every exchange is available, there are no fees, and you can trade fractions of a
unit.

Start with one unit of A. Trade it for two units of B. Trade those for six units of C. Then trade those back
to A, at one fifth each.

```mermaid {alt="A loop of trades. 1 A becomes 2 B at rate 2, then 6 C at rate 3, then 6/5 A at rate 1/5." caption="One lap: 1 A becomes 6/5 A."}
flowchart LR
  a1["1 A"]:::c1 -->|"× 2"| b["2 B"]:::c5 -->|"× 3"| c["6 C"]:::c4 -->|"× 1/5"| a2["6/5 A"]:::good
```

You end with six fifths of a unit, and you started with one. Go around again, and it grows again (36/25 A).

That loop is an **arbitrage opportunity**: a loop of trades that turns 1 unit into more than 1. The task is
an algorithm that runs in O(n³) time and says whether such a loop exists.

We also owe a construction, pseudocode, a proof in both directions, and the running time. The trick:
**take logs, flip the sign, find the negative cycle.**

## Use the tool you have

How to think about it. First, the obvious approach, shown fairly: list every loop of trades, multiply its
rates, and check for a product above one.

| Loop | Product |
|---|---|
| A B A | 1 |
| A C A | 1 |
| B C B | 1 |
| A B C A | **6/5** |
| A C B A | 5/6 |

With three currencies there are only five simple loops. With *n* currencies there are at least (n − 1)!.
Listing them is hopeless.

So don't invent a new algorithm. Problem 1 already built us a tool, and the practice set lets us use it as a
black box.

```mermaid {alt="The black box. Input: a graph G, weights w and a source s. Output: NEGATIVE_CYCLE when a negative cycle is reachable from s, and the distances d of v otherwise." caption="BellmanFord's promise."}
flowchart TD
  I["graph G, weights w, source s"]:::muted --> BF["BellmanFord"]:::c6
  BF -->|"negative cycle reachable"| N["NEGATIVE_CYCLE"]:::bad
  BF -->|"otherwise"| D["distances d(v)"]:::good
```

Here's its promise: give it a graph with real weights and a source, and it returns `NEGATIVE_CYCLE` when a
negative cycle is reachable, and the distances otherwise.

The time bound is a hint as well. A graph with an edge for every pair of currencies has about n² edges. The
tool costs n times that, which is n³: the bound points at the tool.

So the plan is a translation. Arbitrage is about a **product** of rates being more than one (∏ r > 1). The
tool is about a **sum** of weights being less than zero (Σ w < 0). We need something that turns products
into sums. The hint names it:

$$\log(xy) = \log x + \log y$$

## Products into sums

Engineers once multiplied with a slide rule. Each number sits on the stick at a distance equal to its log.
Slide one stick along the other, and the lengths add: put the 1 of the lower stick at 2, read above 3, and you
land on 6, because log 2 + log 3 = log 6.

A trade loop is a chain of multiplications, so on the slide rule it's a chain of lengths:

| Trade | Rate | Length (ln) |
|---|---|---|
| A → B | 2 | +0.69 |
| B → C | 3 | +1.10 |
| C → A | 1/5 | −1.61 |
| **Loop** | **6/5** | **+0.18** |

A product above one means a total length above zero:

$$\prod r > 1 \iff \sum \log r > 0$$

One quick check: logs need positive inputs. Every rate in the problem is positive, so every log is defined.

## Flip the sign

One problem remains. Profit makes the log sum **positive**, but our tool hunts for **negative** sums. So flip
the sign. Give the edge from *i* to *j* the weight

$$w(i,j) = -\log r_{ij}$$

Now a profitable loop is exactly a cycle of negative weight. In symbols:

$$\prod r > 1 \iff \sum \log r > 0 \iff \sum w < 0$$

Any log base above one works: changing the base multiplies every weight by the same positive number, so signs
don't change. We'll use natural logs.

Here are the weights for our table. A rate above one gives a **negative** weight (−ln 2 and −ln 3 are both below
zero). A rate below one gives a **positive** weight: −ln(1/5) is about +1.61.

| From \ to | A | B | C |
|---|---|---|---|
| A | · | −0.69 | −1.61 |
| B | +0.69 | · | −1.10 |
| C | +1.61 | +1.10 | · |

## The construction and the pseudocode

Now the construction. There's one vertex per currency, and for every ordered pair of **different** currencies
there's an edge, because every exchange is available.

```mermaid {alt="The complete directed graph on A, B and C with six weighted edges: A to B minus 0.69, A to C minus 1.61, B to A plus 0.69, B to C minus 1.10, C to A plus 1.61, C to B plus 1.10." caption="Six edges: m = n(n − 1) = 6."}
flowchart LR
  A:::c1 -->|"-0.69"| B:::c5
  B -->|"+0.69"| A
  B -->|"-1.10"| C:::c4
  C -->|"+1.10"| B
  C -->|"+1.61"| A
  A -->|"-1.61"| C
```

That makes a complete directed graph with n(n − 1) edges: six for our three currencies. Trading a currency for
itself has rate one, so its weight would be zero. A zero loop never makes a cycle negative, so we leave those
edges out.

The pseudocode is short. Build the graph with those weights. Run Problem 1's procedure from currency one.
Then return true exactly when it reports a negative cycle.

```text
Arbitrage(r[1..n][1..n]):
    build G: vertices 1..n; for all i ≠ j,
             edge (i, j) with w(i, j) = -log r[i][j]
    result = BellmanFord(G, w, s = 1)      // Problem 1
    return (result == NEGATIVE_CYCLE)
```

## The example, traced

Let's check it on the example. Around A, B, C and back to A, the weights add up to −0.69 − 1.10 + 1.61 =
−0.18 = −ln(6/5), slightly below zero: a negative cycle.

The reverse loop, A, C, B and back, multiplies to 5/6. That's a loss, and its weight is +0.18. And two-step
loops, like A to B and back, multiply to exactly one (2 × 1/2 = 1). Their weight is zero.

Here's a detail worth noticing. Every rate in this table is the exact inverse of its partner (r<sub>ji</sub> =
1/r<sub>ij</sub>). So where does the profit come from? **From inconsistency.** Two times three is six, so going
through B gives six C. But the direct rate from A to C is only five.

Now run the tool from A. With three vertices it computes rows 0 to 3, where row 3 is the extra round.

| | A | B | C |
|---|---|---|---|
| D<sub>0</sub> | 0 | ∞ | ∞ |
| D<sub>1</sub> | 0 | −0.69 | −1.61 |
| D<sub>2</sub> | 0 | −0.69 | −1.79 |
| D<sub>3</sub> (extra round) | **−0.18** | −0.69 | −1.79 |

Those numbers mean something. Row two's value for C is −ln 6: at best, two trades turn one A into six C
(1 A → 2 B → 6 C).

In the extra round, A drops below zero, to −ln(6/5). That walk is A, B, C, A, the arbitrage loop itself. A drop
in round n means negative cycle, so the algorithm returns **true**.

## Proof: negative cycle means arbitrage

Correctness needs both directions. Take the easy one first: if the tool returns `NEGATIVE_CYCLE`, is there
really an arbitrage opportunity?

The tool says that only when the graph has a cycle of negative weight, Σ w < 0. Read the identity from right to
left: a negative weight means a product above one. Trading around that cycle turns one unit into more than one.
That's arbitrage, so true is the right answer.

## Proof: arbitrage means a negative cycle

The other direction has a trap. An arbitrage opportunity is *any* sequence of trades that ends where it started.
It may visit a currency twice.

First, drop any trade of a currency for itself. It multiplies by one, so the product doesn't change. What's left
is a closed **walk** in the graph, and its weight is negative.

But the tool's promise is about **cycles**, not walks. So we need one more fact:

> **Every closed walk of negative weight contains a simple cycle of negative weight.**

Here's an example. The walk A, B, C, A, B, A is still profitable: 6/5 × 2 × 1/2 = 6/5. A shows up in the middle,
so split the walk there. You get two shorter closed walks, and their weights add up to the total.

```mermaid {alt="The closed walk A, B, C, A, B, A is split at the middle A into two closed walks. A, B, C, A has weight minus 0.18 and is kept. A, B, A has weight 0 and is set aside." caption="Split at a repeat; keep the negative half."}
flowchart LR
  W["A B C A B A<br/>total −0.18"]:::hl --> P1["A B C A<br/>−0.18"]:::bad
  W --> P2["A B A<br/>0"]:::muted
```

If the total is negative, at least one piece is negative. Here it's A, B, C, A. Keep that piece, and repeat.
Each split makes the walk shorter, so the process ends, at a closed walk with no repeated vertex. That's a simple
cycle, and it's negative. Formally, it's induction on the length.

> **Quiz habit: split at a repeat, and keep the negative half.** When a promise is about cycles but your object
> is a walk, this is the move.

## Why any source works

One gap is left. The tool only finds negative cycles that are **reachable from its source**. So why is currency
one good enough?

Because the graph is complete. There's an edge from currency one to every other currency, so every cycle is
reachable.

If some exchanges were missing, a fixed source could miss a cycle. The standard fix adds a new source with a
zero-weight edge to every vertex, as Johnson's algorithm does.

```mermaid {alt="A new source s prime with zero-weight edges to every vertex of a sparse graph, so every cycle becomes reachable." caption="Only needed when the graph isn't complete."}
flowchart TD
  S["s′"]:::hl -->|"0"| X1["s"]
  S -->|"0"| X2["u"]
  S -->|"0"| X3["x"]
  S -->|"0"| X4["y"]
  S -->|"0"| X5["z"]
  X3 --> X4 --> X5 --> X3
```

Our graph doesn't need it. Putting both directions together, **the algorithm returns true exactly when an
arbitrage opportunity exists.**

## Running time: O(n³)

Building the graph takes about n² logs and arithmetic steps. The graph has n vertices and about n² edges, so the
tool's bound O(n(n + m)) becomes O(n(n + n²)), and that's

$$O(n^3)$$

The cube comes from n rounds over a dense graph with about n² edges.

## What to watch for

- **Running the tool from every currency.** One run is enough here, and n runs would cost O(n⁴).
- **Forgetting the minus sign.** With w = +log r, a profitable loop is a *positive* cycle, and a shortest-path
  tool can't see positive cycles.
- **Floating point.** The problem lets us treat logs as exact. Computer logs are rounded, so a loop that
  multiplies to exactly one can show a tiny nonzero sum. So real code counts a drop only when it beats a small
  tolerance (below −ε).
- **A confusion to drop:** this isn't a *best rate* problem. We never need the best way from A to C. We only ask
  whether some loop beats one.

## Recap: three moves

```mermaid {alt="Three moves: translate the question into the tool's language; logs turn products into sums and a minus sign turns profit into a negative weight; split a walk at a repeat to find a cycle and check it is reachable." caption="Three moves to remember."}
flowchart TD
  M1["1. Translate into the tool's language"]:::c1 --> M2["2. Logs: products → sums. Minus: profit → negative"]:::c5 --> M3["3. Split at a repeat: walk → cycle. Check it's reachable"]:::c4
```

> **Take logs. Flip the sign. Find the negative cycle.**

## References

- Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, Clifford Stein. *Introduction to Algorithms*,
  3rd ed., MIT Press, 2009, §24.1 (Bellman–Ford) and Problem 24-3 "Arbitrage".
- Donald B. Johnson. "Efficient algorithms for shortest paths in sparse networks." *Journal of the ACM* 24(1),
  1977, pp. 1–13 (the added zero-weight source).
- CS 5800 Algorithms, Practice Set 6, Problem 2 (Northeastern University).
