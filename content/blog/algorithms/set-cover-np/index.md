---
title: "Set Cover is NP-Complete"
slug: "set-cover-np"
description: "Prove set cover is NP-complete: a certificate and verifier for NP, then a reduction from vertex cover, with a worked translator example."
summary: "Hire at most k translators who together cover every language: easy to check, hard to choose. Part (a) shows set cover is in NP; part (b) reduces vertex cover to it."
date: 2026-11-26T00:00:00-05:00
lastmod: 2026-11-26T00:00:00-05:00
draft: false
weight: 60
categories: ["Algorithms"]
tags: ["np-completeness", "reductions", "set-cover", "vertex-cover", "complexity"]
contributors: []
pinned: false
homepage: false
params:
  seo:
    title: "Set Cover is NP-Complete: Certificate, Verifier and Reduction from Vertex Cover"
    description: "Prove set cover is NP-complete: a certificate and verifier for NP, then a reduction from vertex cover, with a worked translator example."
    canonical: ""
    robots: ""
---

An organization needs one document translated into four languages: French, German, Japanese and Spanish.
Four translators apply. Can you hire just two and still cover every language? That small hiring puzzle is
**set cover**, and proving it is NP-complete takes two parts: show it is easy to *check*, then show it is
hard to *choose*. The slogan to carry into a quiz: **Easy to check. Hard to choose.**

This lesson walks through Problem 3 of CS 5800 Practice Set 6 part by part, and shows how to think about
each part on a quiz. Prefer to watch? The narrated video (about 12 minutes) follows the same story. The
article adds the full pseudocode and a little extra depth. It assumes you know the definitions of P, NP and
a polynomial-time reduction.

{{< lesson-video youtube="ueyXSn3tNWA" title="Set Cover is NP-Complete" >}}

## The hiring puzzle

Translator 1 speaks French and German. Translator 2 speaks German and Japanese. Translator 3, Japanese and
Spanish. Translator 4, French and Spanish.

| Translator | Languages |
|---|---|
| 1 | French, German |
| 2 | German, Japanese |
| 3 | Japanese, Spanish |
| 4 | French, Spanish |

With a budget of two, try translators 1 and 2: French, German and Japanese are covered, but **Spanish is
missing**. Now try 1 and 3: French, German, Japanese, Spanish. Every language is covered, so the answer is
**yes**. With a budget of one, the answer is **no**: nobody speaks all four.

Your practice set asks two things about this question. Show that it is **in NP**. Then show that it is
**hard**.

## The problem, precisely

- There is a finite set U of languages: everything the job needs.
- There are m candidates; candidate i speaks a subset Sᵢ ⊆ U.
- There is a budget k with 0 ≤ k ≤ m.

The question: is there a set of indices I ⊆ {1,…,m} with |I| ≤ k and
the union of Sᵢ over i ∈ I equals U?

It is a yes or no question (a **decision problem**). Notice how big the input is: writing it down takes at
least |U| + Σᵢ |Sᵢ|. Call the input length n; every bound we prove is measured against it.

Our example is U = {French, German, Japanese, Spanish}, m = 4, and k = 2.

## Part (a): what does "in NP" ask for?

The question reads: describe a polynomial-size certificate for a yes instance and a polynomial-time
algorithm that checks it, then explain why that puts the problem in NP.

Before writing anything, ask what NP really wants. It doesn't ask you to *find* the team. It asks whether a
proposed team can be *checked* quickly.

Picture a hiring manager. She doesn't search through candidates; a recruiter hands her a **shortlist**. She
holds a **checklist** with one line per language and ticks each one the shortlist covers. If every line is
ticked, she signs.

```mermaid {alt="The hiring manager analogy. The recruiter hands over a shortlist, which is the certificate and must be short. The manager's checklist is the verifier and must be fast. If every language is ticked, she signs." caption="NP in one picture: a short shortlist, a fast checklist."}
flowchart LR
  R["Recruiter"] -->|"shortlist: 1, 3"| M["Manager's checklist<br/>one tick per language"]
  M -->|"all ticked"| A["sign: accept"]
  M -->|"one missing"| X["reject"]
  class R c1
  class M c5
  class A good
  class X bad
```

The shortlist is the **certificate**, and it must be short. The checklist is the **verifier**, and it must
be fast.

## The certificate

The simplest thing that proves "yes" is the list of translators you would hire: the indices I, for
example I = [1, 3].

How long is that list? At most k numbers, each at most m. Each index takes about ⌈ log₂ m ⌉
bits, so the whole certificate takes O(k log m) bits. And k ≤ m ≤ n, so the certificate is
polynomial in the input; in fact it is shorter than the input.

One detail matters: if someone hands over a list longer than k, the verifier rejects it at once, without
reading further. That is what keeps the certificate short.

## The verifier

Here is the verifier, in pseudocode.

```text
Verify(U, S, k, I):
    if |I| > k: reject
    for each i in I:
        if i is not in 1..m: reject
    covered = empty set
    for each i in I:
        for each l in S[i]:
            add l to covered
    if covered = U: accept
    else: reject
```

First, two sanity checks: is the list at most k long, and is every index a real candidate, between 1 and
m? Then start with an empty set of covered languages. For each chosen translator, add every language they
speak. Finally, accept if the covered set equals U; otherwise reject.

Run it on [1, 3]. Translator 1 adds French and German. Translator 3 adds Japanese and Spanish. All four
are covered, so the verifier **accepts**.

Now hand it [1, 2]. French, German, then Japanese. But no one adds Spanish. The verifier **rejects**.

Notice what the verifier never does: it never tries other teams. It only checks the one it was given.

## It runs in polynomial time

Count the work. The sanity checks take about k steps. The real cost is the nested loop.

- The inner line runs once per language per chosen translator: at most Σᵢ |Sᵢ| times.
- Even with a plain list, each "add" scans U once: at most |U| comparisons.
- So the total is at most |U| · Σᵢ |Sᵢ|.

Both factors are at most the input length n, so the verifier takes at most n² steps. That is polynomial.

On our example, |U| = 4 and the subsets have 8 entries in total, so the bound is 4 · 8 = 32
comparisons, for an input of size 12 (and 32 ≤ 12²).

A dictionary or a sort would make it faster. But on a quiz, any polynomial is enough. Don't optimize what
the question doesn't ask for.

## Why that means NP

Now the part students often skip: why does this show NP? The definition has two sides, and you should check
both.

- **Yes instance.** Some team of at most k covers U. Hand the verifier that team, and it accepts.
- **No instance.** Every list of at most k translators misses some language, so the verifier rejects
  every certificate. No shortlist can fool it.

In our example, with k = 2 the list [1, 3] passes. With k = 1 the four possible lists all fail:
[1] misses Japanese and Spanish, [2] misses French and Spanish, [3] misses French and German, and
[4] misses German and Japanese.

A certificate of polynomial size, checked in polynomial time, accepted exactly on yes instances: that is
the definition of NP. **Part (a) is done.**

A common slip: **NP does not mean "not polynomial".** It means *nondeterministic* polynomial time. Every
problem we can solve fast is also in NP.

Checking a team was easy. Choosing one is the hard part. Easy to check. Hard to choose.

## Part (b): which direction?

The question reads: show that a polynomial-time algorithm for set cover would give one for vertex cover, and
say what that would mean for P versus NP.

A quick reminder. In **vertex cover** you get a graph and a budget k. You want at most k vertices so
that every edge touches at least one of them. Vertex cover is known to be NP-complete.

```mermaid {alt="A square graph with vertices 1, 2, 3 and 4 joined 1 to 2, 2 to 3, 3 to 4 and 4 to 1. Vertices 1 and 3 are highlighted: together they touch all four edges." caption="Vertices 1 and 3 touch all four edges."}
flowchart LR
  v1((1)) --- v2((2))
  v2 --- v3((3))
  v3 --- v4((4))
  v4 --- v1
  class v1,v3 c2
  class v2,v4 c1
```

Now the most important decision in the whole proof: **which way does the reduction go?**

Think of a costume. We take any vertex cover question and dress it up as a set cover question with the same
answer. If set cover could answer every costumed question fast, vertex cover would fall too. So set cover
is at least as hard.

```mermaid {alt="Two reduction arrows. Left: vertex cover, the known hard problem, reduces to set cover, the new problem. This is the correct direction and is marked good. Right: the reverse arrow, set cover to vertex cover, is marked as a mistake because it only shows set cover is no harder." caption="Reduce from the known hard problem, to the new one."}
flowchart LR
  subgraph right["Correct"]
    direction TB
    a1["Vertex cover<br/>known NP-complete"] -->|"dress up"| a2["Set cover<br/>the new problem"]
  end
  subgraph wrong["Common mistake"]
    direction TB
    b1["Set cover"] -->|"dress up"| b2["Vertex cover"]
  end
  right ~~~ wrong
  class a1,a2 good
  class b1,b2 bad
```

The common mistake is the reverse arrow: dressing set cover up as vertex cover. That shows set cover is no
harder than vertex cover, which proves nothing here.

So the rule for quizzes: **reduce from the known hard problem, to the new one.**

## Building the instance

Here is the costume. Start with a graph G = (V, E) and a budget k.

- Every **edge** becomes a **language** that needs covering: U = E.
- Every **vertex** becomes a **translator**, and that translator speaks exactly the edges that touch their
  vertex: Sᵥ = {edges with v as an endpoint}.
- The **budget stays the same**: a team of k translators is a set of k vertices.

Let's dress up our square. Name its edges after languages: the edge from 1 to 2 is German, 2 to 3 is
Japanese, 3 to 4 is Spanish, and 4 back to 1 is French.

```mermaid {alt="The square graph with its edges named after languages: edge 1 to 2 is German, 2 to 3 is Japanese, 3 to 4 is Spanish, 4 to 1 is French." caption="The square, with edges named after languages."}
flowchart LR
  v1((1)) ---|German| v2((2))
  v2 ---|Japanese| v3((3))
  v3 ---|Spanish| v4((4))
  v4 ---|French| v1
  class v1,v2,v3,v4 c1
```

Vertex 1 touches French and German. Vertex 2, German and Japanese. Vertex 3, Japanese and Spanish. Vertex 4,
French and Spanish.

| Vertex (translator) | Edges it touches (languages it speaks) |
|---|---|
| 1 | French, German |
| 2 | German, Japanese |
| 3 | Japanese, Spanish |
| 4 | French, Spanish |

Look familiar? It is the exact table from the problem. **The translator puzzle was a vertex cover question
all along.** And the answers agree: the square has no single vertex touching every edge, just like no
single translator speaks all four.

## Why the answers match

A match on one example isn't a proof. So let's prove the answers always agree, in both directions.

Take any set of vertices, and call it C. Hire the matching translators. Together they speak exactly the
edges that touch C. So:

**the union of Sᵥ over v ∈ C equals E ⇔ every edge touches C ⇔ C is a vertex cover.**

- **Forward:** a vertex cover of size at most k gives a team of the same size that covers everything.
- **Backward:** a covering team of size at most k is a set of vertices that touches every edge. Same set,
  same size.

And a failure fails on both sides. Pick vertices 1 and 2: the edge from 3 to 4 is untouched, and Spanish is
missed.

```mermaid {alt="Side by side, the graph view and the translator view of the same choice C equals 1 and 2. In the graph, edge 3 to 4 is not touched by any chosen vertex. In the table, the language Spanish is not spoken by any chosen translator. Both are marked as failures." caption="One choice, two views, the same failure."}
flowchart LR
  subgraph g["Graph view: C = {1, 2}"]
    direction TB
    g1["edge 3-4 touches<br/>neither 1 nor 2"]
  end
  subgraph t["Translator view: team 1, 2"]
    direction TB
    t1["Spanish is spoken<br/>by neither 1 nor 2"]
  end
  g ~~~ t
  class g1,t1 bad
```

On a quiz, **write both directions**. Graders look for the backward one, and it is the one students drop.

## Polynomial size, and composing the polynomials

One more requirement: the costume has to be **cheap**. If building it took exponential time, a fast set
cover algorithm wouldn't help.

Count it. Every edge has two endpoints, so it lands in exactly two subsets. The subset sizes add up to twice
the number of edges: Σᵥ |Sᵥ| = 2|E|.

Careful, the square can fool you. There, every *subset* also has two languages. That's a coincidence. Add a
diagonal from 1 to 3 and call it Italian:

| Translator | Languages | Size |
|---|---|---|
| 1 | French, German, Italian | 3 |
| 2 | German, Japanese | 2 |
| 3 | Italian, Japanese, Spanish | 3 |
| 4 | French, Spanish | 2 |

The sizes are 3, 2, 3, 2. They add up to 10, which is twice the 5 edges. It is each *language* that appears
twice, not each *set* that has two. And the answers still agree: with a budget of 2, only 1 and 3 work, as a
vertex cover and as a team.

So the instance has size linear in |V| + |E|, and one pass over the edges builds it.

Now the algorithm for vertex cover: **build the costume, run the set cover algorithm A on it, and return
its answer.**

```mermaid {alt="The vertex cover algorithm as a pipeline: a graph G and a budget k are turned into a set cover instance by the build step, which takes n to the a time. The set cover algorithm A then runs on it in N to the b time. Its yes or no answer is the answer for G." caption="Vertex cover through set cover: build, run A, return its answer."}
flowchart LR
  G["G, k"] -->|"build: n^a"| I["set cover<br/>instance"]
  I -->|"A: N^b"| Y["yes / no"]
  class G c1
  class I c5
  class Y good
```

Say building takes n^a steps, and A takes N^b on an input of length N. The built input has length
at most n^a. So A takes at most (n^a)^b = n^(ab). A polynomial of a polynomial is still a
polynomial.

## What it would mean: P = NP

So a fast set cover algorithm gives a fast vertex cover algorithm. What does that say about P versus NP?

Vertex cover is NP-complete, which means every problem in NP reduces to it in polynomial time. Chain one more
costume on the end: every NP problem becomes vertex cover, and vertex cover becomes set cover.

```mermaid {alt="A fan of NP problems such as SAT, 3-coloring and Hamiltonian cycle, each with an arrow into vertex cover, with one more arrow from vertex cover into set cover." caption="Every NP problem, through vertex cover, into set cover."}
flowchart LR
  P1["SAT"] --> VC["Vertex cover"]
  P2["3-coloring"] --> VC
  P3["Hamiltonian cycle"] --> VC
  VC --> SC["Set cover"]
  class P1,P2,P3 c1
  class VC c5
  class SC c4
```

So a polynomial-time set cover algorithm would solve every problem in NP in polynomial time. That would
mean **P equals NP**.

Read it the other way, too. If P is not equal to NP, and most researchers expect that, then no such
algorithm exists. The question is still open.

Put the two parts together. Part (a) says set cover is **in NP**. Part (b) says it is **NP-hard**.
Together, set cover is **NP-complete**.

## Quiz checklist and recap

Here is the recipe to take into the quiz:

1. **Show it's in NP:** a short certificate, a verifier, and its running time. For us: the shortlist and
   the checklist.
2. **Pick a known NP-complete problem.** We picked vertex cover.
3. **Reduce from it, to the new problem.** Edges became languages, and vertices became translators.
4. **Prove the answers match, in both directions.**
5. **Bound the size and the time of the reduction.**

```mermaid {alt="The five steps of an NP-completeness proof as a chain: in NP, pick a known hard problem, reduce from it, prove the answers match both ways, bound the size and time." caption="The recipe."}
flowchart TD
  s1["1. In NP: certificate, verifier"] --> s2["2. Pick a known hard problem"] --> s3["3. Reduce from it, to the new one"] --> s4["4. Prove the answers match both ways"] --> s5["5. Bound size and time"]
  class s1,s2,s3,s4,s5 c1
```

**Easy to check. Hard to choose.**

## References

- Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, Clifford Stein. *Introduction to Algorithms*,
  3rd ed., MIT Press, 2009: §34.2 (verification algorithms, the definition of NP), §34.3 (proving NP-hardness
  by reducing a known NP-complete problem; Lemma 34.3 on composing polynomials; Theorem 34.4), and
  Theorem 34.12 (vertex cover).
- Richard M. Karp. "Reducibility among combinatorial problems." In *Complexity of Computer Computations*,
  Plenum Press, 1972, pp. 85–103 (vertex cover and set covering among the 21 problems).
- Jon Kleinberg and Éva Tardos. *Algorithm Design*, Addison-Wesley, 2006, §8.1 (vertex cover to set cover).
- CS 5800 Practice Set 6, Problem 3 (optional, ungraded).
