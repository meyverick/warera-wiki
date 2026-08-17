---
okf_version: "0.2"
type: GameTopic
title: "Player Stats"
description: ""
tags: [warera, wiki, character, progression]
generated:
  by: process:extract_wiki.mjs
  at: "2026-07-17T13:30:22.459Z"
sources:
  - id: warera-wiki-upstream
    resource: "https://warera.wiki/en/player-stats"
status: stable
stale_after: "2027-01-01"
---

# Player Stats

Every Player (or User) has four main resources which they can use in various ways. These are:

- Health
- Hunger
- Energy
- Entrepreneurship

These are represented by colored bars, in the upper-right corner of the game's interface. Their values can be between 0 and a maximum which is controlled by the player's [Skills](/player-skills).

## Obtaining

Every whole hour, all stats will regenerate by 10% of their maximum value. This means that it takes 10 hours to go from 0 to the maximum, for all player stats.

If the stat bar is full, or a regeneration would put the stat's value over the maximum allowed, it will be set to the maximum value, instead of going over it – all stats are capped to the maximum value.

## Health

Health is a player stat which determines if a player can participate in a [Battle](/battle) or not.

Every time a player supports a country (or “hits”) in a battle, the Health stat will be decreased by 10. Health loss can be diminished by [Armor](/combat-stats#armor) down to a minimum of 1.

If a player's Health is below 10, they will not be able to participate in any battle until it regenerates over 10 – even if participating would not put the player's Health below 0 (thanks to Armor).

Maximum Health can be increased by adding points to the [Health Skill](/player-skills#health). This will also increase the per-hour regeneration rate.

## Hunger

Hunger is a player stat which determines if they are able to consume a food item or not. Food items can be one of:

- [Bread](/items/bread)
- [Steak](/items/steak)
- [Cooked Fish](/items/cooked-fish)

Consuming a food item will decrease 1 Hunger, but will increase Health by an amount tied to the food item consumed as percentage of your max health

| Property | Details |
| --- | --- |
| **Food item** | Bread | Steak | Cooked Fish |
| **Health replenished** | 10% | 15% | 20% |

Therefore, it is more efficient (but more costly) to consume Cooked Fish, rather than Bread, for example, in order to maximize the amount of hits that a player is able to do.

Maximum Hunger can be increased by adding points to the [Hunger Skill](/player-skills#hunger). This will also increase the per-hour regeneration rate.

## Energy

Energy is a player stat which determines if they are able to work as an employee at another player's [Company](/company). Every time a player works at a company as an employee, 10 Energy is consumed. A player will not be able to work if Energy is below 10.

Maximum Energy can be increased by adding points to the [Energy Skill](/player-skills#energy). This will also increase the per-hour regeneration rate.

## Entrepreneurship

Entrepreneurship is a player stat which determines if they are able to self-work at a [Company](/company) that they own.

A player will not be able to self-work if Entrepreneurship is below 10.

Maximum Entrepreneurship can be increased by adding points to the [Entrepreneurship Skill](/player-skills#entrepreneurship). This will also increase the per-hour regeneration rate.
