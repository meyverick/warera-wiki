---
okf_version: "0.2"
type: GameTopic
title: "Congress"
description: ""
tags: [warera, wiki, politics, governance]
generated:
  by: process:extract_wiki.mjs
  at: "2026-07-18T19:33:58.554Z"
sources:
  - id: warera-wiki-upstream
    resource: "https://warera.wiki/en/congress"
status: stable
stale_after: "2027-01-01"
---

# Congress

The **Congress** is the balance of power of a country's laws

Congress members are elected through the **Congress Election**, which begins on the **4th day of every month**

## Congress Size/Seats

The number of Congress seats is determined by the country's active population using the following formula:

```
clamp(⌈activePop / 20⌉ + 2, 5, 50)
```

This means a country will always have at least **5** Congress seats and at most **50** seats

For example, if **Country X** has **73 active citizens**:

```
⌈73 / 20⌉ + 2
= ⌈3.65⌉ + 2
= 4 + 2
= 6
```

Country X would therefore have **6 Congress seats**

## Passing Laws

Congress laws require a **majority vote** to pass

The required majority depends on the size of the country's congress, the president and their Vice President also participate in law voting, each contributing **one vote** for each one

For example, if a country has a Congress consisting of **5 members**, passing an **Impeach President** law requires **4 votes** in favor of

Congress may propose the following laws

## Military Laws

- Declare War
- Propose Peace
- Define a Sworn Enemy
- Propose Defensive Pact
- Break Defensive Pact
- Remove Enemy

## Economic Laws

- Change Tax
- Transfer Money
- Set Specialization Item

## Political Laws

- Start Presidential Election
- Start Congress Election
- Impeach President
- Impeach Congress Member
- Create Alliance
- Leave Alliance
- Propose to Buy a Region
- Liberate a Region
- Set Welcome Article
- Set Country Color
- Set Discord Link
