---
title: "Bellman–Ford as Dynamic Programming"
slug: "bellman-ford-dp"
description: "Build Bellman–Ford as dynamic programming: the recurrence, why n − 1 rounds suffice, the extra-round negative-cycle test, and two-array pseudocode."
summary: "A negative edge breaks Dijkstra, not the question. Build Bellman–Ford from scratch as dynamic programming: name the last edge, cut the loop, sum around the cycle, keep two rows."
date: 2026-11-26T00:00:00-05:00
lastmod: 2026-11-26T00:00:00-05:00
draft: false
weight: 50
categories: ["Algorithms"]
tags: ["graphs", "shortest-paths", "dynamic-programming", "bellman-ford", "negative-cycle"]
contributors: []
pinned: false
homepage: false
params:
  seo:
    title: "Bellman–Ford as Dynamic Programming: Recurrence, Proofs and Pseudocode"
    description: "Build Bellman–Ford as dynamic programming: the recurrence, why n − 1 rounds suffice, the extra-round negative-cycle test, and two-array pseudocode."
    canonical: ""
    robots: ""
---

Here is a small graph with one awkward edge: going from *b* to *a* costs **minus four**. What is the cheapest
way from *s* to every other vertex, and what if some loop of edges keeps getting cheaper every time you go
around it? Bellman–Ford answers both, and it falls out of one dynamic-programming question: **how does the
best walk end?**

This lesson solves Problem 1 of CS 5800 Practice Set 6 (optional and ungraded, and the maths here is worked
out to match it). It goes part by part: first the question, then how to *think* about it, only then the
answer. Prefer to watch? The narrated video (about 12 minutes) follows the same sections in the same order,
with the same graph, the same numbers and the same code.

{{< lesson-video youtube="ww9MyNE16aI" title="Bellman–Ford as Dynamic Programming" >}}

## A negative edge

Here is the graph from the practice set: four vertices, five edges, and one negative weight.

```mermaid {alt="A directed graph with vertices s, a, b and t. Edges: s to a weighs 2, s to b weighs 5, b to a weighs minus 4, a to b weighs 5, a to t weighs 2." caption="The practice-set graph: n = 4 vertices, m = 5 edges."}
flowchart LR
  s -->|"2"| a
  s -->|"5"| b
  b -->|"-4"| a
  a -->|"5"| b
  a -->|"2"| t
```

What is the cheapest way from *s* to *a*? The direct edge costs 2. But going through *b* costs 5, then
−4, which is **1**.

A greedy rule that settles the closest vertex first goes wrong here. Dijkstra's algorithm settles *a* at 2,
then *t* at 4. The true distance to *t* is **3**.

The true distances are 0, 1, 5 and 3. The cheapest walk to *t* is *s → b → a → t*, which weighs
5 − 4 + 2 = 3.

```mermaid {alt="The same graph with the true distances written in the vertices: s is 0, a is 1, b is 5, t is 3. The cheapest walk s, b, a, t is highlighted." caption="True distances d(v): 0, 1, 5, 3."}
flowchart LR
  s["s: 0"]:::good -->|"2"| a["a: 1"]:::good
  s -->|"5"| b["b: 5"]:::good
  b -->|"-4"| a
  a -->|"5"| b
  a -->|"2"| t["t: 3"]:::good
```

The task is to compute those distances, **or** to report `NEGATIVE_CYCLE` when a negative cycle is
reachable from *s*, because then no answer exists.

We'll build Bellman–Ford from scratch, as dynamic programming, one part of the problem at a time:

| Part | Question |
|---|---|
| (a) | a recurrence for the subproblem |
| (b) | why n − 1 edges are enough |
| (c) | why one more round detects a negative cycle |
| (d) | bottom-up pseudocode with O(n) extra space |

## The subproblem

Every dynamic program starts with the right subproblem. Here the practice set hands it to us:

> **D<sub>i</sub>(v)** is the minimum weight of an *s → v* **walk that uses at most i edges**. If no such
> walk exists, it is +∞.

Think of a **rail pass with i punches**. Every edge you ride uses one punch. D<sub>i</sub>(v) is the cheapest
trip to *v* before the pass runs out.

With zero punches you can't leave *s*. So D<sub>0</sub>(*s*) = 0 (the empty walk) and every other vertex
starts at +∞:

| | s | a | b | t |
|---|---|---|---|---|
| D<sub>0</sub> | 0 | ∞ | ∞ | ∞ |

Two conventions keep the algebra honest:

- +∞ + *c* = +∞ for any number *c*, and
- the minimum of an empty set is +∞.

One more detail. A walk may **repeat vertices**. That freedom matters later, because a walk around a
negative cycle keeps getting cheaper.

## Part (a): the recurrence

Part (a) asks for a recurrence for D<sub>i</sub>(*v*), for i ≥ 1. Before writing anything, ask one question:
**how does the best walk end?**

```mermaid {alt="A decision tree. The question how does the best walk to v end splits into two cases. Case one: at most i minus 1 edges, which costs D sub i minus 1 of v. Case two: exactly i edges, ending with an edge from u to v after a walk to u with at most i minus 1 edges, which costs D sub i minus 1 of u plus w of u, v. Both cases feed the minimum." caption="Two cases, then take the better one."}
flowchart TD
  Q{"How does the best walk to v end?"}:::hl
  Q -->|"at most i − 1 edges"| A["D_{i−1}(v)"]:::c1
  Q -->|"exactly i edges, last edge u → v"| B["D_{i−1}(u) + w(u,v)"]:::c1
  A --> R["D_i(v) = the better of the two,<br/>over every edge into v"]:::good
  B --> R
```

There are two cases.

1. The walk uses **at most i − 1 edges**. Then the smaller budget already covers it: D<sub>i−1</sub>(*v*).
2. The walk uses **all i edges**, so it ends with some edge from *u* to *v*. Everything before that edge is a
   walk to *u* with at most i − 1 edges: D<sub>i−1</sub>(*u*) + *w*(*u*, *v*).

Take the better of the two cases, over every edge into *v*:

$$D_i(v) = \min\Big( D_{i-1}(v),\ \min_{(u,v)\in E} \big(D_{i-1}(u) + w(u,v)\big) \Big)$$

**Why is it correct?** Two inequalities.

- **≥** : every walk with at most i edges falls into one of the two cases, so the minimum is at least the
  right side.
- **≤** : every term on the right is the weight of a *real* walk with at most i edges, so the right side
  can't beat the true minimum. Infinite terms never win.

A useful fact comes for free: D<sub>i</sub>(*v*) ≤ D<sub>i−1</sub>(*v*). It never increases as i grows,
because a bigger budget only adds walks.

> **Quiz habit: name the last edge.** Most path recurrences come from asking what the final step was.

## The table on the example

Let's fill the table for our graph, one row per edge budget.

| | s | a | b | t |
|---|---|---|---|---|
| D<sub>0</sub> | 0 | ∞ | ∞ | ∞ |
| D<sub>1</sub> | 0 | 2 | 5 | ∞ |
| D<sub>2</sub> | 0 | 1 | 5 | 4 |
| D<sub>3</sub> | 0 | 1 | 5 | 3 |
| D<sub>4</sub> | 0 | 1 | 5 | 3 |

- **Row zero** is 0, then ∞ three times.
- **Round one.** From *s*, the two edges give *a* = 2 and *b* = 5. And *t* is still out of reach.
- **Round two.** Now *a* can arrive from *b*: 5 − 4 = 1, which beats 2. And *t* gets 2 + 2 = 4.
- **Round three.** Now *t* uses the new value of *a*: 1 + 2 = 3. Nothing else improves.
- **Round four** is round n, and it changes nothing. The row for three edges is the answer: 0, 1, 5, 3.

Notice that **each row reads only the row above it**. That's the reason two arrays will be enough later.

## Part (b): n − 1 edges are enough

Part (b). If no negative cycle is reachable from *s*, show that every reachable vertex has a shortest walk
with at most n − 1 edges. Then conclude that D<sub>n−1</sub> gives every shortest distance, that is,
D<sub>n−1</sub>(*v*) = d(*v*).

**How to think about it:** a long walk must repeat a vertex (the pigeonhole principle). A walk with k ≥ n
edges lists k + 1 ≥ n + 1 vertices. There are only n vertices, so one appears twice.

Here's one in our graph. The walk *s, a, b, a, t* has four edges and weighs 5. And *a* appears twice.

```mermaid {alt="Before and after. Before: the walk s, a, b, a, t with four edges and weight 5, where the middle part a, b, a is a cycle of weight 1. After cutting the cycle: the walk s, a, t with two edges and weight 4." caption="Cut the cycle: the walk gets shorter and, if the cycle isn't negative, no heavier."}
flowchart LR
  subgraph B["before: 4 edges, weight 5"]
    direction TB
    b1["s"] --> b2["a"] --> b3["b"]:::muted --> b4["a"]:::muted --> b5["t"]
  end
  subgraph A["after: 2 edges, weight 4"]
    direction TB
    a1["s"] --> a2["a"] --> a3["t"]:::good
  end
  B ~~~ A
```

Between the two visits sits a **cycle**, *a* to *b* and back. Its weight is 5 − 4 = **1**.

**Cut it out.** What's left, *s, a, t*, is still a walk to *t*, with fewer edges. Its weight drops by the
cycle's weight: 5 − 1 = 4.

Here's the key step. Every vertex on that cycle is reachable, since the walk passed through it. So the cycle
isn't negative, and **cutting it never makes a walk heavier**.

Each cut removes at least one edge, so repeating it must stop. It stops at a walk with **at most n − 1
edges**, and no heavier than where we began.

So every walk *W* to *v* weighs at least as much as some short walk, so *w*(*W*) ≥ D<sub>n−1</sub>(*v*).
And there are finitely many short walks, so that minimum belongs to a real one. A lower bound that some walk
achieves is the minimum:

$$D_{n-1}(v) = d(v)$$

and it is +∞ when *v* is out of reach.

> **Quiz habit: pigeonhole, then cut the loop.** When a proof needs short walks, find the repeated vertex and
> cut what's between.

## Part (c): one more round

Part (c) is the detector. Prove that a negative cycle is reachable from *s* **if and only if** some entry
drops in one more round:

$$\text{negative cycle reachable} \iff D_n(v) < D_{n-1}(v)\ \text{ for some } v$$

Picture a staircase drawn by Escher. Every step goes down, and yet the loop brings you back to where you
started. Walk it again, and you're lower still.

```mermaid {alt="A loop of four laps. Each pass around the negative cycle lowers the value by one: 0, minus 1, minus 2, minus 3, and it keeps going with no floor." caption="A reachable negative cycle is that staircase: distances have no floor."}
flowchart TD
  L0["0"] -->|"lap 1"| L1["−1"]:::bad -->|"lap 2"| L2["−2"]:::bad -->|"lap 3"| L3["−3"]:::bad -->|"…"| L4["no floor"]:::bad
```

A reachable negative cycle is that staircase. Distances have no floor, so the table never settles. And an
if-and-only-if needs **both directions**.

```mermaid {alt="The two directions of part c. Forward direction, proved by contrapositive: no reachable negative cycle implies no entry drops in round n, using part b. Backward direction, also by contrapositive: no entry drops implies no reachable negative cycle, by summing the inequalities around the cycle." caption="Both directions are proved by contrapositive."}
flowchart TD
  P["negative cycle reachable ⇔ some D_n(v) &lt; D_{n−1}(v)"]:::hl
  P --> F["⇐ no reachable negative cycle<br/>⇒ nothing drops"]:::c1
  P --> G["⇒ nothing drops<br/>⇒ no reachable negative cycle"]:::c5
  F --> F2["use part (b)"]:::muted
  G --> G2["sum around the cycle"]:::muted
```

**First direction.** Suppose no negative cycle is reachable. Then part (b) says D<sub>n−1</sub> is already the
minimum over every walk. D<sub>n</sub> is a minimum over *some* of those walks, so D<sub>n</sub>(*v*) ≥
D<sub>n−1</sub>(*v*). It can't be larger either, because the values never increase: D<sub>n</sub>(*v*) ≤
D<sub>n−1</sub>(*v*). So **nothing drops**.

**Second direction**, also by contrapositive. Suppose nothing drops in round n. Then for every edge from *u*
to *v*, the recurrence gives an inequality:

$$D_{n-1}(v) = D_n(v) \le D_{n-1}(u) + w(u,v)$$

For reachable vertices, every value here is a finite number, so there is no ∞ − ∞. (A path to a reachable
vertex with the fewest edges is simple, so it fits within n − 1 edges.)

Now the move to remember: **sum that inequality around a reachable cycle.** Let's try it on *a, b, a* in our
graph, using row D<sub>3</sub> (a = 1, b = 5):

- Into *b*, via *a → b*: 5 ≤ 1 + 5.
- Into *a*, via *b → a*: 1 ≤ 5 − 4.

Add them up: 6 ≤ 6 + 1. Each vertex appears once on each side, so the D terms cancel. In general, for a cycle
*C* with vertices v<sub>0</sub>, …, v<sub>k</sub> = v<sub>0</sub>:

$$\sum_{j=1}^{k} D_{n-1}(v_j) \le \sum_{j=1}^{k} D_{n-1}(v_{j-1}) + w(C)$$

What's left is **0 ≤ w(C)**. That holds for every reachable cycle, so none of them is negative.

> **Quiz habit: sum around the cycle, and the D's cancel.** It's the classic way to turn edge facts into a
> cycle fact.

## Watching the detector fire

Change one weight. Going from *a* to *b* now costs **3**, so the cycle *a, b, a* weighs 3 − 4 = **−1**.

```mermaid {alt="The graph with the weight of a to b changed to 3. The cycle a, b, a now weighs minus 1 and is highlighted as a negative cycle." caption="The variant: a → b now costs 3, so the cycle a, b, a weighs −1."}
flowchart LR
  s --> |"2"| a
  s -->|"5"| b
  b -->|"-4"| a
  a -->|"3"| b
  a -->|"2"| t
  class a,b bad
```

| | s | a | b | t |
|---|---|---|---|---|
| D<sub>0</sub> | 0 | ∞ | ∞ | ∞ |
| D<sub>1</sub> | 0 | 2 | 5 | ∞ |
| D<sub>2</sub> | 0 | 1 | 5 | 4 |
| D<sub>3</sub> | 0 | 1 | 4 | 3 |
| D<sub>4</sub> | 0 | **0** | 4 | 3 |

Rounds one and two match the old table. In round three, *b* improves to 4, by going through *a* (and *t*
to 3). So far, it looks like normal progress.

Round four is the extra round, and *a* **drops from 1 to 0**, by going around the cycle once more.

Any drop in round n means the answer is `NEGATIVE_CYCLE`. Keep running rounds, and the values keep sinking.
That's the staircase, in numbers.

## Part (d): two arrays

Part (d). Turn the recurrence into bottom-up pseudocode. It has to run in **O(n(n + m)) time**, with **O(n)
extra space**.

**How to think about space.** Each row reads only the row above. So keep **two arrays**: `prev` for row
i − 1, and `cur` for row i.

```mermaid {alt="Two arrays. prev holds row i minus 1 and cur holds row i. Each round copies prev into cur, relaxes every edge reading prev, then the roles roll forward: prev becomes cur." caption="Two rows, rolled forward each round."}
flowchart LR
  P["prev = D_{i−1}"]:::c1 -->|"copy, then relax every edge<br/>(reading prev)"| C["cur = D_i"]:::c5
  C -->|"prev = cur"| P
```

Here's the procedure.

```text
BellmanFord(G = (V, E), w, s):
    prev[v] = +∞ for every v in V       // prev = D_0
    prev[s] = 0
    for i = 1 to n:
        cur = copy of prev              // the D_{i-1}(v) term
        for each u in V:
            if prev[u] ≠ +∞:
                for each edge (u, v) in Adj[u]:
                    if prev[u] + w(u, v) < cur[v]:
                        cur[v] = prev[u] + w(u, v)
        // now cur = D_i and prev = D_{i-1}
        if i == n:
            for each v in V:
                if cur[v] < prev[v]:
                    return NEGATIVE_CYCLE
            return prev                 // D_{n-1}: the distances
        prev = cur
```

Walking through it:

- `prev` starts as row zero: 0 at *s*, and ∞ everywhere else (lines 2–3).
- Each round starts with `cur` as a **copy of `prev`**. That copy is the first term of the recurrence, the
  walks that don't need another edge (line 5).
- Then every edge gets **one relaxation, read from `prev`**. Scanning each vertex's outgoing list reaches
  every edge exactly once (lines 6–10).
- **Why read `prev`, and not `cur`?** Reading `cur` could chain two new edges in one round (for example
  *s → a → t* in a single round). Then `cur` would no longer be exactly D<sub>i</sub>, and part (c) compares
  exactly row n with row n − 1. So every row has to be exact, or the test proves nothing.
- The finite check on `prev[u]` only skips useless work, since ∞ plus a weight never wins (line 7).
- In round n, the code runs the detector (lines 12–16): any drop returns `NEGATIVE_CYCLE`. Otherwise it
  returns `prev`, row n − 1, which holds the distances.

## Time and space

There are n rounds. Each round copies n entries and touches every edge once, so one round costs
O(n + m). Multiply by n rounds:

$$O\big(n(n+m)\big)$$

The copy is why the inner *n* is there, and it matters when a graph has few edges (when m < n, the copy
dominates).

Space is two arrays of length n, so **O(n) extra**, not counting the graph. The full table would need about
n² entries.

| | Dijkstra (Fibonacci heap) | Bellman–Ford |
|---|---|---|
| Time | O(m + n log n) | O(n(n + m)) |
| Edge weights | w ≥ 0 only | any real weights |
| Negative cycle | not handled | detected in round n |

For comparison, with no negative weights, Dijkstra's algorithm with a Fibonacci heap runs in
O(m + n log n). Bellman–Ford pays more, and handles negative edges.

## Recap: four moves

```mermaid {alt="Four moves for the quiz: part a, name the last edge; part b, pigeonhole then cut the loop; part c, sum around the cycle so the D terms cancel; part d, each row reads one row so keep two." caption="Four moves to remember."}
flowchart TD
  A["(a) Name the last edge"]:::c1 --> B["(b) Pigeonhole, cut the loop"]:::c2 --> C["(c) Sum around the cycle: D's cancel"]:::c5 --> D["(d) Each row reads one row: keep two"]:::c4
```

And one misconception to drop: **negative edges are fine.** Only a *reachable negative cycle* leaves the
question without an answer. The same detector will find free money in the next problem,
[currency arbitrage](/blog/algorithms/currency-arbitrage/).

> **n − 1 rounds to answer. One more round to check.**

## References

- Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, Clifford Stein. *Introduction to Algorithms*,
  3rd ed., MIT Press, 2009, §24.1 "The Bellman-Ford algorithm" (§22.1 in the 4th ed., 2022).
- Richard Bellman. "On a routing problem." *Quarterly of Applied Mathematics* 16(1), 1958, pp. 87–90.
- Lester R. Ford Jr. *Network Flow Theory*, RAND Corporation paper P-923, 1956.
- CS 5800 Algorithms, Practice Set 6, Problem 1 (Northeastern University).
