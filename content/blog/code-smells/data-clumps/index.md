---
title: "Data Clumps"
description: "Data Clumps in Java: groups of values that always travel together, how to spot them with the take-one-away test, and how Introduce Parameter Object and Extract Class fix them."
summary: "Two dates passed separately, nine times, until one call swaps them and two families book the same cottage. Learn to spot data clumps and give them a name."
date: 2026-11-25T00:00:00-05:00
lastmod: 2026-11-25T00:00:00-05:00
draft: false
weight: 50
categories: ["Code Smells"]
tags: ["data-clumps", "refactoring", "introduce-parameter-object", "extract-class", "records", "java"]
contributors: []
pinned: false
homepage: false
params:
  seo:
    title: "Data Clumps Explained: Introduce Parameter Object, Extract Class & Java Records"
    description: "Data Clumps in Java: groups of values that always travel together, how to spot them with the take-one-away test, and how Introduce Parameter Object and Extract Class fix them."
    canonical: ""
    robots: ""
---

Two families arrive at the same holiday cottage on the same afternoon, and both of them have a
confirmation email. Nothing in the code looks wrong. The dates are right. They were passed in the
wrong order. That's the smell called **Data Clumps**.

Prefer to watch? The narrated video covers the same lesson (about 8 minutes). The article follows
it section by section, with diagrams and a little extra depth.

{{< lesson-video youtube="WFO9AOwPo5E" title="Data Clumps" >}}

## Two families, one cottage

Fern Cottage is booked from the 10th to the 14th of July by the Smiths. The Lees ask for the 12th
to the 15th, and they get a confirmation. Here's the call that checked it:

```java
if (bookings.isFree(fern, checkOut, checkIn)) {
    bookings.confirm(guest, checkIn, checkOut);
}
```

Check-out sits where check-in belongs. Search the project for that pair of dates and you find it
in nine method signatures across four classes: `isFree`, `price`, `confirm`, `cancelFee`,
`cleaningDay`, `invoice`, `reminder`, `calendarEntry` and `review`. Two values that always travel
together, carried separately.

```mermaid {alt="The pair LocalDate checkIn, LocalDate checkOut appears in nine signatures across four classes: Bookings (isFree, price, confirm), Billing (cancelFee, invoice), Mailer (reminder, review) and Calendar (cleaningDay, calendarEntry)." caption="One pair of dates, nine signatures, four classes."}
flowchart LR
  P["checkIn, checkOut"]
  P --> B["Bookings<br/>isFree · price · confirm"]
  P --> BI["Billing<br/>cancelFee · invoice"]
  P --> M["Mailer<br/>reminder · review"]
  P --> C["Calendar<br/>cleaningDay · calendarEntry"]
  class P hl
```

## Socks in the laundry

Think about a pair of socks on laundry day. They go from the drawer to the washer, to the dryer,
and into the suitcase. Carry them loose, and sooner or later one goes missing, or it comes back
with the wrong partner.

In code, a **data clump** is the same small group of values turning up together again and again:
in signatures, in fields, side by side. Martin Fowler and Kent Beck describe it in *Refactoring*:
the same few data items keep hanging around together, as fields in several classes and as
parameters in many method signatures (paraphrased). Our pair of socks is `checkIn` and `checkOut`.

```mermaid {alt="The analogy mapped onto code: a pair of socks is checkIn and checkOut; carrying them loose is passing them as separate parameters; a lost or mismatched sock is a forgotten or swapped argument; rolling the pair into a ball is a Stay type." caption="The laundry, mapped onto the code."}
flowchart LR
  A["a pair of socks"] --> A2["checkIn + checkOut"]
  B["carried loose"] --> B2["two separate parameters"]
  C["lost or mismatched sock"] --> C2["swapped or forgotten argument"]
  D["rolled into a ball"] --> D2["one Stay type"]
  class A2,B2 c6
  class C2 bad
  class D2 good
```

## What it looks like

Here's the booking class. To be fair, it's good code. The dates are real date types, not strings.
`isFree` checks every existing booking for an overlap; `price` counts the nights and multiplies by
the nightly rate.

```java
class Bookings {
    boolean isFree(Cottage c, LocalDate checkIn,
                   LocalDate checkOut) {
        for (Booking b : c.bookings()) {
            if (checkIn.isBefore(b.checkOut())
                    && b.checkIn().isBefore(checkOut)) {
                return false;
            }
        }
        return true;
    }

    int price(Cottage c, LocalDate checkIn,
              LocalDate checkOut) {
        long nights = DAYS.between(checkIn, checkOut);
        return (int) nights * c.nightlyRate();
    }
}
```

Read one method at a time, and each one is fine. The smell isn't in any line. It's in the pattern
between them.

## Why it hurts

What does the pattern cost you? Three things.

**Swaps compile.** Both values are `LocalDate`s, so the compiler can't tell them apart. Swapped,
the Lees' request runs from the 15th back to the 12th. Is the 15th before the 14th? No. So
`isFree` says yes, and Fern Cottage is double-booked.

**The rules repeat.** The number of nights is worked out in three different classes, and one of
them adds one. The rule that check-out comes after check-in is tested in two places; the other
seven trust their callers.

**Changes ripple.** The owner wants arrival and departure *times*, not just dates. That's nine
signatures to edit.

```mermaid {alt="One change request, times not just dates, forces LocalDate to become LocalDateTime in all nine signatures: isFree, price, confirm, cancelFee, invoice, reminder, review, cleaningDay and calendarEntry." caption="One change request, nine signatures."}
flowchart LR
  R["times, not just dates"] --> A[isFree]
  R --> B[price]
  R --> C[confirm]
  R --> D[cancelFee]
  R --> E[invoice]
  R --> F[reminder]
  R --> G[review]
  R --> H[cleaningDay]
  R --> I[calendarEntry]
  class R warn
  class A,B,C,D,E,F,G,H,I bad
```

## How to spot it

Four tells:

1. **The same group of parameters in several signatures.**
2. **The same group of fields in several classes**, often sharing a prefix, like `pickupLat` and
   `pickupLon`.
3. **The same little calculation sitting next to the group**, like those nights.
4. **The take-one-away test.** Take one value away. If the rest no longer makes sense, they belong
   together. Fowler and Beck call it a sure sign of an object waiting to be born (paraphrased).

Take away check-out, and a check-in on its own is not a booking: that's a lone sock. Take away the
number of guests, and the dates still make perfect sense. So guests travels with the dates, but
it's not part of the clump.

```mermaid {alt="The take-one-away test. Remove one value from the group. If the remaining values no longer make sense, it is a clump: make a type. If they still make sense, the value only travels along and should stay separate." caption="Take one away. If the rest makes no sense, it's a clump."}
flowchart TD
  S["values that travel together"] --> T["take one away"]
  T --> Q{"does the rest<br/>still make sense?"}
  Q -->|no| Y["a clump: give it a type"]
  Q -->|yes| N["just traveling along:<br/>keep it separate"]
  class Y good
  class N muted
```

## The key insight: it's a stay

Check-in and check-out aren't two things that happen to be passed together. They're one thing
with no name yet: a **stay**. Fowler's own example of this smell has the same shape: a start and
an end, waiting to become a range. Give it a name, and every signature shrinks: each pair of
dates becomes a single `Stay`.

> **If they travel together, give them a name.**

## The fix: Introduce Parameter Object

The refactoring is called **Introduce Parameter Object**. In modern Java, the object can be a
record (final since Java 16): it gives you the fields, the accessors, `equals`, `hashCode` and
`toString` from one line. The compact constructor checks the rule once: check-out must come after
check-in. Every `Stay` that exists has passed that check.

```java
record Stay(LocalDate checkIn, LocalDate checkOut) {
    Stay {
        if (!checkOut.isAfter(checkIn)) {
            throw new IllegalArgumentException(
                "check-out must be after check-in");
        }
    }
}
```

Now the signatures take a stay. `isFree` and `price` each lose a parameter, and so do the other
seven.

```java
class Bookings {
    boolean isFree(Cottage c, Stay stay) {
        for (Booking b : c.bookings()) {
            if (stay.overlaps(b.stay())) {
                return false;
            }
        }
        return true;
    }

    int price(Cottage c, Stay stay) {
        return (int) stay.nights() * c.nightlyRate();
    }
}
```

And the swap? Building a stay with check-out first, `new Stay(checkOut, checkIn)`, now throws
`IllegalArgumentException: check-out must be after check-in` the moment it's built. The bug fails
at the door, not at the cottage.

Fields can clump too. The `Booking` class held the same two dates as fields, so now it holds one
`Stay`. For fields, the same move is called **Extract Class**. Fowler suggests starting with the
fields: once the class exists, the parameter lists have something to be replaced with.

```mermaid {alt="Before and after. Before: Bookings, Billing and Mailer each take checkIn and checkOut separately and each computes nights. After: each takes one Stay, and Stay owns the check-out-after-check-in rule, nights and overlaps." caption="Before: the pair everywhere. After: one type that owns its rules."}
flowchart LR
  subgraph before["Before"]
    direction TB
    B1["isFree(c, in, out)"]
    B2["price(c, in, out)"]
    B3["invoice(g, in, out)"]
  end
  subgraph after["After"]
    direction TB
    A1["isFree(c, stay)"]
    A2["price(c, stay)"]
    A3["invoice(g, stay)"]
    S["Stay<br/>check<br/>nights()<br/>overlaps()"]
    A1 --> S
    A2 --> S
    A3 --> S
  end
  before ~~~ after
  class B1,B2,B3 bad
  class S c6
  class A1,A2,A3 good
```

## The behavior moves in

Now the stay has a home for the rules that were scattered around it. `nights` moves in, and so
does `overlaps`. The three copies of the nights calculation become one, and the stray `+ 1` is
gone, because there's nowhere left to put it.

```java
record Stay(LocalDate checkIn, LocalDate checkOut) {
    Stay {
        if (!checkOut.isAfter(checkIn)) {
            throw new IllegalArgumentException(
                "check-out must be after check-in");
        }
    }

    long nights() {
        return DAYS.between(checkIn, checkOut);
    }

    boolean overlaps(Stay other) {
        return checkIn.isBefore(other.checkOut)
            && other.checkIn.isBefore(checkOut);
    }
}
```

This is the part people skip. They make a holder with two getters, and stop there. Fowler's point
is that the interesting work starts when behavior moves into the new object. **A bag of getters is
only half the fix** (and on its own it becomes another smell, [Data Class](/blog/code-smells/data-class/)).

And two values are enough. Fowler notes that replacing even two fields with one object pays off.

`overlaps` treats a stay as half-open: the morning you leave isn't a night you stay. A guest
leaving on the 14th and one arriving on the 14th don't overlap, which is exactly what a cleaner
wants.

## A second example: four doubles on an order

Here's a second clump, from a delivery app. An order has four doubles:

```java
class Order {
    double pickupLat;
    double pickupLon;
    double dropOffLat;
    double dropOffLon;
}
```

The shared prefixes are the clump announcing itself. And four doubles in a row are four chances to
swap latitude and longitude. Extract Class gives you a `GeoPoint`. It checks its own range, so a
latitude of 200 is rejected on the spot:

```java
record GeoPoint(double lat, double lon) {
    GeoPoint {
        if (lat < -90 || lat > 90 || lon < -180 || lon > 180) {
            throw new IllegalArgumentException("not on Earth");
        }
    }
}

class Order {
    GeoPoint pickup;
    GeoPoint dropOff;
}
```

The order now holds two points instead of four numbers, and the distance calculation has an
obvious new home: `pickup.distanceKm(dropOff)`.

```mermaid {alt="Class diagram after Extract Class: Order has two GeoPoint fields, pickup and dropOff. GeoPoint has lat and lon, validates its range and is the home for distanceKm." caption="Two points instead of four numbers."}
classDiagram
  class Order {
    GeoPoint pickup
    GeoPoint dropOff
  }
  class GeoPoint {
    double lat
    double lon
    distanceKm(GeoPoint to) double
  }
  Order o--> GeoPoint : pickup, dropOff
```

## Commonly confused: long parameter list and primitive obsession

Data Clumps has two close neighbors, and they're easy to mix up.

- **[Long Parameter List](/blog/code-smells/long-parameter-list/)** is one method asking for too
  much. A clump is a group that repeats across many methods. `isFree` takes only three parameters,
  but it's still clumped. A clump is often the reason lists are long, and fixing it shortens many
  lists at once.
- **[Primitive Obsession](/blog/code-smells/primitive-obsession/)** is a single value that deserves
  its own type. A clump is several values that belong together. Fowler calls groups of primitives
  that appear together data clumps.

They often come together: four doubles in a row on a delivery order are all three at once.

```mermaid {alt="Three neighboring smells by symptom: one method that asks for too much is Long Parameter List; a group of values that repeats across methods or classes is Data Clumps; one value with no type of its own is Primitive Obsession. Four doubles in a row on an order show all three." caption="Same family, different symptoms."}
flowchart TD
  Q{"what do you see?"}
  Q -->|"one method asks too much"| L["Long Parameter List"]
  Q -->|"a group that repeats"| D["Data Clumps"]
  Q -->|"one value, no type"| P["Primitive Obsession"]
  X["four doubles in a row"] -.-> L
  X -.-> D
  X -.-> P
  class D c6
  class X hl
```

| Smell | What repeats or grows | Typical fix |
|---|---|---|
| Data Clumps | the same group of values, in many places | Introduce Parameter Object, Extract Class |
| Long Parameter List | the number of parameters of one method | Preserve Whole Object, Replace Parameter with Query, Introduce Parameter Object |
| Primitive Obsession | a domain value kept as a raw `double`, `int` or `String` | Replace Primitive with Object |

## When it's not a smell

- **Coincidence, not a concept.** Values can happen to appear together without being one thing. A
  sock and a shoe go out the door together, but you don't wash them as one. That's the number of
  guests: `quote(Stay stay, int guests)` takes a stay and a guest count, and that's exactly right.
- **At the edges of the system, flat is fine.** A booking form posts two date fields, a JSON payload
  has two strings, a database row has two columns. The controller turns them into a `Stay` at the
  boundary.
- **Don't tie a general helper to your domain.** A shared date library shouldn't need to know what
  a stay is. Passing the whole object can create a dependency you don't want.

```mermaid {alt="Should this group become a type? If one value makes sense without the others, keep them separate. If the code is at the system boundary, such as a form, JSON or a database row, keep it flat and convert there. If the function is a general helper that must not depend on the domain, keep plain values. Otherwise give the group a name." caption="Group what is one thing; leave coincidences and boundaries alone."}
flowchart TD
  A{"does each value make<br/>sense on its own?"} -->|yes| K1["keep them separate"]
  A -->|no| B{"at the boundary?<br/>form, JSON, DB row"}
  B -->|yes| K2["stay flat, convert at the edge"]
  B -->|no| C{"general helper that must<br/>not know the domain?"}
  C -->|yes| K3["keep plain values"]
  C -->|no| G["give the group a name"]
  class G good
  class K1,K2,K3 muted
```

## Recap

A data clump is a group of values that travels together, but gets carried loose. Test it by
taking one away: if the rest makes no sense, it's one thing. Name it with Introduce Parameter
Object or Extract Class, check the rule once, and let the behavior move in. Swaps fail at the door,
the rules live in one place, and nine signatures get shorter.

```mermaid {alt="Recap chain: spot the group, take one away, name it, move the behavior in." caption="If they travel together, give them a name."}
flowchart LR
  A["spot the group"] --> B["take one away"] --> C["name it"] --> D["move the behavior in"]
  class D good
```

Checklist before you open a pull request:

- Does the same pair or trio of parameters appear in more than one signature?
- Do two classes share a set of fields with the same prefix?
- Is the same small calculation repeated next to those values?
- Would one value be meaningless without the others?
- If you made the type, does it check its own rule and own its own calculations?

> **If they travel together, give them a name.**

Related lessons: [Large Class](/blog/code-smells/large-class/) (clumped fields are often the seams
to split a big class along), [Feature Envy](/blog/code-smells/feature-envy/) (once `Stay` exists,
methods that keep reaching into its dates should move into it), and
[Long Method](/blog/code-smells/long-method/) (Introduce Parameter Object shortens long methods too).

## Further reading

- Martin Fowler and Kent Beck, *Refactoring* (2nd ed., 2018), chapter 3, "Data Clumps".
- Martin Fowler, [DataClump](https://martinfowler.com/bliki/DataClump.html) (bliki).
- Refactoring catalog: [Introduce Parameter Object](https://refactoring.com/catalog/introduceParameterObject.html),
  [Extract Class](https://refactoring.com/catalog/extractClass.html).
- [JEP 395: Records](https://openjdk.org/jeps/395).
