---
okf_version: "0.2"
type: GameTopic
title: "Combat Stats"
description: "A player's statistics related to their ability in battle"
tags: [warera, wiki, military, combat]
generated:
  by: process:extract_wiki.mjs
  at: "2026-07-20T13:04:25.068Z"
sources:
  - id: warera-wiki-upstream
    resource: "https://warera.wiki/en/combat-stats"
status: stable
stale_after: "2027-01-01"
---

# Combat Stats

Combat Stats are values that determine how well a player will do in a [Battle](/battle). They can be increased through [Skills](/skills) and by wearing Equipment.

## Attack

The Attack stat determines how much “base” damage a hit will do, if the player does not miss or land a critical hit.

Attack can be increased by:

- adding points to the [Attack Skill](/skills#attack)
- using a better [Weapon](/equipment/weapon)
- using a better type of [ammo](/t/ammo)
- consuming a [Pill](/items/pill)

## Precision

The Precision stat determines the average percentage of base-damage hits, out of the total amount of hits attempted. In case of a miss, a “Missed!" message shows up and half of the base damage is dealt – this will still consume ammo (if equipped), and will still damage the equipment worn by the player.

Precision can be increased by:

- adding points to the [Precision Skill](/skills#precision)
- wearing [Gloves](/equipment/gloves)

## Crit Chance

The Crit Chance stat determines the average percentage of critical hits, out of the total amount of hits attempted. A critical hit is indicated by an exclamation mark ("!") next to the damage number in the battle interface. Critical hits do 50% more damage than a normal, base-damage hit, but that can be increased by [Crit Damage](#crit-damage).

If a hit is a critical and a miss at the same time, the miss takes priority: the player deals half of his Attack as damage.

Crit Chance can be increased by:

- adding points to the [Crit Chance Skill](/skills#crit-chance)
- using a better [Weapon](/equipment/weapon)

## Crit Damage

The Crit Damage stat determines the amount of extra damage that a critical hit will do, in percentages, calculated with [Attack](#) as the base value.

Crit Damage can be increased by:

- adding points to the [Crit Damage Skill](/skills#crit-damage)
- wearing a [Helmet](/equipment/helmet)

## Armor

The Armor stat determines the amount of damage reduction applied when decreasing a player's [Health](/player-stats#Health) as a result of attempting a hit. This amount is expressed in percentages, and reduces the base health loss value of 10, down to a minimum health loss of 1 (therefore effectively capping the total armor at 90%).

Armor can be increased by:

- adding points to the [Armor Skill](/skills#armor)
- wearing a better [Chest](/equipment/chest) armor
- wearing a better pair of [Pants](/equipment/pants)

## Dodge

The Dodge stat determines the percentage probability that an attempted hit will result in no health loss to the player, and no durability loss to the player's equipment ("a free hit"), with the exception of the weapon. Ammo (if equipped) is still used. This event is represented on the battle interface by displaying “Dodged” instead of the value of health lost when attempting a hit.

Dodge can be increased by:

- adding points to the [Dodge Skill](/skills#dodge)
- wearing a better pair of [Boots](/equipment/boots)

## Loot Chance

Participating in battles gives you a chance to instantly loot rewards with each hit

Every 1% Loot Chance grants:

+1% Case loot chance per hit.

+0.01% Elite Case loot chance per hit.

Loot Chance can be increased by leveling up the Loot Chance skill  
  
Default loot chance is 5% is per hit ( without leveling up the skill itself)

## Example

![](/screenshots/combat-stats.png)

Example Combat Stat Values

In the screenshot above, the player has the following stats:

| Property | Details |
| --- | --- |
| Stat | Attack | Precision | Crit Chance | Crit Damage | Armor | Dodge | Loot Chance |
| Value | 276 | 69% | 24% | 59% | 20% | 10% | 30% |

This means that:

- for every normal hit (not miss, not crit), the player will deal an average of 276 damage
- for every attempted hit, the player will get a normal hit 69% of the time
- for every attempted hit, the player will get a critical hit 24% of the time (including critical hits hidden by missing)
- for every critical hit, the player will deal an average of 439 damage, calculated as follows: `276 + (0.59 * 276) = 276 + 162.84 = 438.84 ≅ 439`
- for every attempted hit, the player will lose 8 health, calculated as follows: `10 - (0.20 * 10) = 10 - 2 = 8`
- for every attempted hit, the player will not take any health loss and any damage to their equipment (except their weapon) by dodging 10% of the time
- for every hit on a battle, the player have a 30% chance to receive a case
