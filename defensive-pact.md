---
okf_version: "0.2"
type: GameTopic
title: "Defensive Pact"
description: ""
tags: [warera, wiki, politics, governance]
generated:
  by: process:extract_wiki.mjs
  at: "2026-08-03T03:07:26.827Z"
sources:
  - id: warera-wiki-upstream
    resource: "https://warera.wiki/en/defensive-pact"
status: stable
stale_after: "2027-01-01"
---

# Defensive Pact

A **Defensive Pact** is a treaty between two countries

Unlike a [Sworn Enemy](./sworn-enemy.md), a country may have **multiple Defensive Pacts** at the same time

## Creating a Defensive Pact

A country may propose a Defensive Pact by passing the **Propose Defensive Pact** law

The treaty becomes active only after both countries approve it.

## Breaking a Defensive Pact

Either country may end the treaty at any time by passing the **Break Defensive Pact** law

Breaking a Defensive Pact is **free**

## Battle Bonus

Bonus: applies only when you fight to defend a pact partner's land (not your own land, not a non-pact ally) In a resistance battle it applies to the side reclaiming its homeland.

The damage bonus starts at **+1%** and increases by **+1% per day**, up to a maximum of **+10%** after 9 days

**Defensive Pact partners **do not receive region upgrade bonuses** from the country they are defending..  
For example, the **Bunker** defense bonus only applies to the country's own citizens, while allied countries receive only **50%** of the bonus and Defensive Pact partners receive **no bonus** at all**

## Maintenance

Each active Defensive Pact requires a daily Paper upkeep

The maintenance cost is calculated as:

```text
floor(average development / 10)
```
