---
title: "Parallel Inheritance Hierarchies"
slug: "parallel-inheritance-hierarchies"
description: "Parallel Inheritance Hierarchies in Java: two class families that must grow in lockstep. Spot them, fold one into the other with Move Method, and tell them from Bridge."
summary: "An insurance app where every Policy needs a matching Pricer, until someone forgets one. Learn to spot families that grow in lockstep, merge them, and tell them apart from Bridge."
date: 2026-11-26T00:00:00-05:00
lastmod: 2026-11-26T00:00:00-05:00
draft: false
weight: 50
categories: ["Code Smells"]
tags: ["parallel-inheritance-hierarchies", "change-preventers", "refactoring", "move-method", "move-field", "bridge", "shotgun-surgery", "java"]
contributors: []
pinned: false
homepage: false
params:
  seo:
    title: "Parallel Inheritance Hierarchies: Move Method, Move Field and Bridge (Java)"
    description: "Parallel Inheritance Hierarchies in Java: two class families that must grow in lockstep. Spot them, fold one into the other with Move Method, and tell them from Bridge."
    canonical: ""
    robots: ""
---

An insurance app sells policies. There's a policy for cars, one for homes, and one for travel. Next
to them lives a second family: a pricer for each policy, a car pricer, a home pricer and a travel
pricer. Look at the names: the prefixes match one to one. Every policy has exactly one pricer. Now
the team adds pet insurance. Someone writes the pet policy, and forgets the pet pricer. So pet
quotes quietly fall back to a default price. Nothing crashes, and nobody notices until a customer
complains. That's a smell called **Parallel Inheritance Hierarchies**: every time one family grows,
the other must grow too.

Prefer to watch? The narrated video covers the same lesson (about 8 minutes). The article follows
it section by section, with diagrams and a little extra depth.

{{< lesson-video youtube="8gt9I8LNogM" title="Parallel Inheritance Hierarchies" >}}

## Two families, one name

Here is the app before and after the fix this lesson builds.

```mermaid {alt="Before and after. Before: four Policy classes (car, home, travel, pet) each paired with a Pricer class (car, home, travel), and the pet pricer is missing. After: one family of four Policy classes that each know their own price." caption="Before: two families. After: one."}
flowchart LR
  subgraph Before["Before: two families"]
    direction LR
    CP["CarPolicy"] --- CR["CarPricer"]
    HP["HomePolicy"] --- HR["HomePricer"]
    TP["TravelPolicy"] --- TR["TravelPricer"]
    PP["PetPolicy"] -.- PR["PetPricer?<br/>forgotten"]
  end
  subgraph After["After: one family"]
    direction TB
    A1["CarPolicy<br/>price()"]
    A2["HomePolicy<br/>price()"]
    A3["TravelPolicy<br/>price()"]
    A4["PetPolicy<br/>price()"]
  end
  Before ~~~ After
  class CP,HP,TP,PP c1
  class CR,HR,TR c5
  class PR bad
  class A1,A2,A3,A4 good
```

## Doors and keys

Think of a building where every new door needs a matching key. You fit the door, and the locksmith
cuts its key. Door two, key two. Door three, key three. The two lists grow together, one for one.
Forget one key, and that door is useless. Nothing looks broken until someone tries to open it.

Our pet policy is the new door. The pet pricer is the missing key. The danger is the rule you have
to remember: a new door always means a new key. A rule that lives only in people's heads will get
broken.

A **hierarchy** is a family of classes under one parent. This smell is two families that must grow
in **lockstep**.

## What it looks like

Here are the policies. A small interface, and a record for each kind.

```java
interface Policy {
    double value();
}

record CarPolicy(double value) implements Policy { }
record HomePolicy(double value) implements Policy { }
record TravelPolicy(double value) implements Policy { }
```

Here are the pricers. An interface with one method, and a class for each policy. Each pricer is tiny:
it reads the policy's value and multiplies it by a rate.

```java
interface PolicyPricer {
    double price(Policy p);
}

class CarPricer implements PolicyPricer {
    public double price(Policy p) { return p.value() * 0.04; }
}

class HomePricer implements PolicyPricer {
    public double price(Policy p) { return p.value() * 0.01; }
}

class TravelPricer implements PolicyPricer {
    public double price(Policy p) { return p.value() * 0.10; }
}
```

The quoter finds the right pricer in a map, keyed by the policy's class. And if the map has no entry,
it falls back to a default rate. That's the pet bug, waiting to happen.

```java
class Quoter {
    private static final Map<Class<?>, PolicyPricer> PRICERS = Map.of(
        CarPolicy.class, new CarPricer(),
        HomePolicy.class, new HomePricer(),
        TravelPolicy.class, new TravelPricer());

    double quote(Policy p) {
        PolicyPricer pricer = PRICERS.get(p.getClass());
        if (pricer == null) {
            return p.value() * 0.05;
        }
        return pricer.price(p);
    }
}
```

(Imports are left out of the snippets; the rates and names are invented examples.)

Honestly, it's reasonable code. Pricing rules stay out of the policy data, and each pricer is easy
to test.

## Why it hurts

Now the app grows. Pet insurance is next, so someone adds the pet policy.

```java
record PetPolicy(double value) implements Policy { }
```

That compiles, and the tests pass. Nothing says a pricer is missing. The quoter finds no pet pricer,
and quietly charges the default rate. Every pet customer is priced by accident.

A correct change touches three places: a new policy, a new pricer, and a map entry. Nothing connects
them except a naming habit, so the compiler can't help. The rule lives in people's heads.

It's a special case of [Shotgun Surgery](/blog/code-smells/shotgun-surgery/): one change, edits in
many places. Here the places sit in two families at once.

## How to spot it

- **The names.** Prefixes that match across two families, one to one, are a strong hint.
- **A new subclass needs a partner.** If you must add a partner somewhere else, you've found it.
- **The pairs look alike.** They look alike, and a change to one prompts a change to the other.
- **The history.** Commits that always touch a policy and its pricer together
  (`add CarPolicy, CarPricer`, `add HomePolicy, HomePricer`) are one family in disguise.

The Code Smells Reference says the cause is often unconscious: when you design one hierarchy, you
build matching ones for the objects it uses. It also adds that the arrangement is manageable while
the hierarchies are small, and gets harder to maintain as classes multiply.

## The key insight: one concept, split in two

Two hierarchies that must grow in lockstep are really one concept, split in two. A policy and its
pricer are not two things: pricing is part of what a policy is.

So make one family refer to the other. The pricer should hold its policy, and then the pricer can
collapse into it. In practice, move the pricing methods and fields into each policy, and delete the
pricer family.

> **If two families grow in lockstep, they're one family.**

## The fix: Move Method and Move Field

The recipe has two steps (refactoring.guru describes it that way). First, make one family refer to
the other. Our pricers already take a policy, so that step is done. Second, move the methods and
fields. Fowler's catalog calls it **Move Function**, also known as **Move Method**, and the Code
Smells Reference pairs it with **Move Field**.

Start with the policy interface. It gets a price method. Then each pricer's body moves into its
policy: the car rate goes into `CarPolicy`, and the home rate into `HomePolicy`.

```java
interface Policy {
    double value();
    double price();
}

record CarPolicy(double value) implements Policy {
    public double price() { return value * 0.04; }
}

record HomePolicy(double value) implements Policy {
    public double price() { return value * 0.01; }
}

record TravelPolicy(double value) implements Policy {
    public double price() { return value * 0.10; }
}
```

Now the pricer family is empty, so delete it. The map goes too, and callers just ask the policy for
its price.

```java
double quote = new Quoter().quote(policy);
```

```java
double quote = policy.price();
```

```mermaid {alt="Class diagram after the fix. The Policy interface has value() and price(). CarPolicy, HomePolicy, TravelPolicy and PetPolicy each implement it. There is no Pricer family any more." caption="One family, one place to edit."}
classDiagram
  direction TB
  class Policy {
    <<interface>>
    value()
    price()
  }
  class CarPolicy
  class HomePolicy
  class TravelPolicy
  class PetPolicy
  Policy <|.. CarPolicy
  Policy <|.. HomePolicy
  Policy <|.. TravelPolicy
  Policy <|.. PetPolicy
```

## Replay the pet policy

Now replay the pet policy. We write the pet record, and implement the interface:

```java
record PetPolicy(double value) implements Policy { }
```

If we forget the `price` method, the code does not compile: a class that isn't abstract must
implement every abstract method of its interfaces (Java Language Specification, section 8.1.5, and
records may implement interfaces). The compiler now holds the rule that used to live in people's
heads. So we write the price, and the pet quote is correct by construction. There is no default
branch left to fall into.

```java
record PetPolicy(double value) implements Policy {
    public double price() { return value * 0.03; }
}
```

One family, one edit, and the pricing sits right next to the data it prices. The cost is that
policies now know about pricing. That is fine, because pricing is part of a policy.

## A second example: data, not behavior

Here's a second shape. A game has vampires and ghouls, and each needs its own weapon class. But look
inside the weapons: they differ only in a name and a damage number. That is data, not behavior. So
the second family doesn't need subclasses at all. One weapon record with fields will do, which is
what the course page does with its enemy and weapon example.

```java
record Weapon(String name, int damage) { }

record Enemy(String name, Weapon weapon) { }
```

Ask of each pair whether they differ in behavior or in data. Behavior moves into the family you
keep. Data becomes fields.

## Not every pair is a smell: Bridge

Now an important question. [Bridge](/blog/patterns/bridge-pattern/) also has two hierarchies. So is
every pair of hierarchies a smell?

No. Look at how they vary. In Bridge, a notification is an alert, a reminder or a digest, and it goes
out by email, text or push. Any kind can use any channel. An alert by text, a digest by push, a
reminder by email. The two sides vary **independently**.

In our insurance app, a car policy has exactly one pricer, the car pricer. Never the home one.
That's the test. If any item on the left can pair with any item on the right, it's Bridge. If each
has exactly one partner, it's lockstep.

```mermaid {alt="Two patterns compared. Bridge: the group of kinds (alert, reminder, digest) links to the group of channels (email, text, push), and any kind pairs with any channel, so the sides vary independently. Lockstep: CarPolicy, HomePolicy and TravelPolicy are each linked to exactly one pricer, three links." caption="Any with any is Bridge. One with one is lockstep."}
flowchart TB
  subgraph B["Bridge: any with any"]
    direction LR
    K["Alert · Reminder · Digest"] -->|"any kind, any channel"| C["Email · Text · Push"]
  end
  subgraph L["Lockstep: one with one"]
    direction LR
    P1["CarPolicy"] --> R1["CarPricer"]
    P2["HomePolicy"] --> R2["HomePricer"]
    P3["TravelPolicy"] --> R3["TravelPricer"]
  end
  B ~~~ L
  class K c4
  class C c5
  class P1,P2,P3 c1
  class R1,R2,R3 bad
```

Lockstep is the smell. Bridge turns a multiplication into an addition (three kinds and three
channels are three plus three classes, not nine), while lockstep only doubles the work: every class
twice. A handy question: when I add a new item, must I add one specific partner? If yes, it's
lockstep.

## When to leave it

When should you leave parallel hierarchies alone? When the second family must live in a different
layer. Say each policy has a row mapper for the database. The domain must not depend on database
code, so the policy can't own its mapper. The Code Smells Reference agrees that the pairing is
sometimes acceptable, and refactoring.guru calls it the lesser evil when removing it would make the
code uglier.

Then accept the pairing, and guard it with a test. Make the policy interface `sealed`, and ask for
its permitted subclasses (`Class.getPermittedSubclasses()`, Java 17):

```java
@Test
void everyPolicyKindHasAMapper() {
    for (Class<?> kind : Policy.class.getPermittedSubclasses()) {
        assertTrue(PolicyMappers.MAPPERS.containsKey(kind), kind.getSimpleName());
    }
}
```

The test fails the moment a new policy has no mapper. The rule stops living in people's heads.

```mermaid {alt="Decision flow. If adding a subclass in one family does not force one in the other, leave it. If it does, is each item paired with exactly one partner? If not, it is Bridge, so leave it. If so, must the second family live in another layer? If yes, accept the pairing and add a test. If no, apply Move Method and Move Field and delete the second family." caption="When to merge the families."}
flowchart TD
  Q1{"does a new subclass here<br/>force one there?"} -->|no| L["leave it"]
  Q1 -->|yes| Q2{"one partner each?"}
  Q2 -->|no, any with any| B["Bridge: leave it"]
  Q2 -->|yes| Q3{"must the second family<br/>live in another layer?"}
  Q3 -->|yes| T["accept it, add a test"]
  Q3 -->|no| X["Move Method, Move Field,<br/>delete the second family"]
  class X good
  class L,B,T muted
```

## Recap

Two hierarchies that must grow in lockstep are one concept, split in two. Spot it by matching
prefixes and paired edits. Fix it with Move Method and Move Field, then delete the second family. It
isn't Bridge, where any item pairs with any other, and it's a special case of Shotgun Surgery.

```mermaid {alt="Recap chain: two families in lockstep, spot it by prefixes and paired edits, then Move Method and Move Field." caption="One concept, one family."}
flowchart LR
  A["two families<br/>in lockstep"] --> B["spot it: prefixes,<br/>paired edits"] --> C["Move Method,<br/>Move Field"]
  class C good
```

Checklist:

- Do two families share matching name prefixes?
- Does a new subclass in one family force a partner in the other?
- Is every item paired with exactly one partner (lockstep), or can any pair with any (Bridge)?
- Is the difference between the pairs behavior (move it in) or data (make it a field)?
- Must the second family live in another layer? Then accept it, and add a test.

> **If two families grow in lockstep, they're one family.**

## Further reading

- Code Smells Reference: [Parallel Inheritance Hierarchies](https://refactoring-assistant.github.io/change-preventers/parallel-inheritance-hierarchies).
- Refactoring catalog: [Move Function](https://refactoring.com/catalog/moveFunction.html) (also known as Move Method).
- refactoring.guru: [Parallel Inheritance Hierarchies](https://refactoring.guru/smells/parallel-inheritance-hierarchies).
- Java Language Specification, SE 17, [section 8.1.5](https://docs.oracle.com/javase/specs/jls/se17/html/jls-8.html#jls-8.1.5) (superinterfaces).
