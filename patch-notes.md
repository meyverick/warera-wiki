---
okf_version: "0.2"
type: GameTopic
title: "Patch Notes"
description: "A history of all changes in all updates of the game"
tags: [warera, wiki, game-mechanics]
generated:
  by: process:extract_wiki.mjs
  at: "2025-10-05T10:50:35.747Z"
sources:
  - id: warera-wiki-upstream
    resource: "https://warera.wiki/en/patch-notes"
status: stable
stale_after: "2027-01-01"
---

# Patch Notes

This page presents an almost-exhaustive list of patch notes for game updates. There are some gaps in time where the patch lost were lost.

## v0.17.7-beta

_Released 2025-10-04_

- Battle ranking loot chance system
    - For every ranking in battles, damages generates a pool of loot chance (1k dmg = 3% chance).
    - This pool is then redistributed to the top 30% of the ranking depending on their damages at end of every battles/rounds.
    - Ranking is a bit improved, with pagination and showing your current position +1 & -1.
- Sets of equipments
    - You can now save your current equipment in a set.
    - 1 set for non-premium, 5 sets for premium.
- Increasing battle badges rewards (also buffing referrals btw)
    - TOP 1 BATTLE, from 3 => 10.
    - TOP 1 ROUND, from 1 => 5.
- New "Official" article category for admins only.
- Filtering broken items from the battle equipment selection.
- Clicking an empty food on battle will auto-buy it and consume it at current price.
- Tips are disabled after 3 days from publication (to prevent boosting abuse).
- Tips are limited to 1 per tipper/author pair in the last 24 hours.
- Vice president can vote/propose laws again. (Only one vcp can vote a law, preventing abuse changing vcp)
- Added an enacting cost of 50 money on "Accept region transfer" law.
- Replaced the country ranking of region diff => Production bonus.
- List of active battles on country page.
- Resistance bonus in battles is divided by 2 for non-citizens.
- Pill nerf: from 24h buff/24h debuff => 8h buff/16h debuff.
- Users cant leave company 24h after joining (if company is not full/owner has money)
- Company owners can now hire x workers per day depending on break room upgrade (preventing the fire abuse)
- Optimizing global (client-side) app performance, especially on battle switching.
- Globe is now the default projection mode of the map
- Started to save map data every day to later maybe show an history
- Option to hide flags on map.
- No filter on your equipments offers (preventing confusion when you put a not 100% on market and it does not show up)
- Other fixes & improvements

#### Casino

After some tests on dev, we decided to disable casino for now. We want to add something more fun and less scammy in the future.

##### Rules

- We are currently reworking the rules, it will be updated soon.
- So I wanted to tell you all that boosting even when leaving the game is PROHIBITED.
- It wasn't that clear until now, so we gonna unban/unfine the accounts that were sanctioned for this and throw to void the given items.

## v0.17.6-beta

_Released 2025-09-04_

- Mu commanders can now manage upgrades.
- Merge items cost from money => steel
- Move/Change company, cost from money => concrete
- Mu help now gives 1=>2 hp, asking for help remove all your previous asks.
- Block region transfer/liberation law when at war with target country
- Fixes: hide blocked user notifs, fix some push notifs wording, fix mu page 404 on refresh...

## v0.17.5-beta

_Released 2025-08-31_

- Reset strategic resources type/position every month (reset tonight)
- Added 4 new color schemes (olive, lightOrange, sand, violet)
- Improved chat conversation switch
- MU Help system
    - You can ask help (10 health) in mu every 12h
    - Helpers can give +1 health at no cost.
- Displaying your ranking in /ranks
- Other UX/UI Improvements
- Also dont forget, tonight there is the weekly rankings reward!

## v0.17.4-beta

_Released 2025-08-26_

- Updated upgrades maintenance oil cost values for:
    - HQ: levels 1, 2, 3→5, 4→10
    - Bunkers: levels 1, 2, 3→5, 4→10, 5→25
    - Military Bases: levels 1, 2, 3→5, 4→10, 5→15
- Different fixes, QoL changes

## v0.17.3-beta

_Released 2025-08-25_

- Added fighter jet as new MYTHIC weapon with 0.01% chance to drop
    - Attack 200-280
    - Critical chance 20-40%
- Display of drop chances in case opening modal
- Fixed military tutorial
- Possibility to reset tutorials in your /settings
- Replaced User by Inventory in bottom menu
- Grouped items in item selector
- Display current price on tradable items tooltips
- Added stats range in weapon/equipments tooltips

## v0.17.2-beta

_Released 2025-08-24_

- Region deposits deplete from -50 per hour => -0.5% of total initial deposit quantity per hour
- Regen deposits every 24h => 12h
- Fix country dmg per citizen ranking, considering only country where active pop >= 10
- Fixed the rules (they are updated now!)

## v0.17.1-beta

_Released 2025-08-21_

- Rankings now have tiers:
    - Top 1%: Master
    - Top 5%: Diamond
    - Top 20%: Platinum
    - Top 40%: Gold
    - Top 60%: Silver
    - Other: Bronze
- Cases rewarded for weekly damages rankings depending on tiers:
    - 10,8,5,3,2,1 cases for all users depending on USER weekly dmg
    - 10,5,4,3,2,1 cases for all MU members depending on MU weekly dmg
    - 6,5,4,3,2,1 cases for all citizens depending on COUNTRY weekly dmg
    - New ranking country dmg per citizen (require at least 10 citizens):
        - 6,5,4,3,2,1 cases for all citizens depending on COUNTRY weekly dmg / citizen
- Deplete all deposit by -50 every hour
- Cooldown in citizenship change (5 days)
- Cooldown in region trade (5 days after owner change)
- \-30% debuff when fighting for countries occupying at least one of your country regions
- Loosing revolt divide current resistance / 2 instead of removing it completely
- First user company have exploit random raw

## v0.17.0-beta

_Released 2025-08-15_

- Battle Loot rework
    - Every hit in a battle increases your chance of looting a box depending on your loot skill.
    - Cases can stack if you go at more than 100% so if you have 220% you will get 2 cases + 20% chance of getting a 3rd
    - Loot skill has changed so we reseted pts invested in this skill only
- Can’t change citizenship while candidate on election
- When country has <5 active citizens, citizenship are automatically accepted
- Wages are automatically restricted to +30%/-30% of the last 24h average wage.
- Raise of mercenary contract limit per 1k dmg 1 => 2
- New law for country to change color
- You can zoom on region: from battle & region page
- Ability to block user
- User actions logs (change username, citizenship..)
- Map changes
    - New development filter.
    - Depositor resource filter show remaining deposit quantity
- Fixed Slovenia missing capital
- Fixed responses in chat
- Improved perf on page change
- Some other UI/UX improvement

## v0.16.13-beta

_Released 2025-08-05_

- Active population count only players with lvl >= 3
- Added market equipment state filters
- Some fixes
- Chat mention notifications

## v0.16.12-beta

_Released 2025-08-04_

- Chat is now in real time
- Added emotes to chat and article for premium users
- You can mention users with “@username” in chat
- Hijacked worker income taxes from 0.5% => 1% per resistance pt in region
- Increasing deposit resource bonus from 20% prod => 30% prod
- Display income tax amount in work offers and company tags
- Added min of foreign affairs in gov members (no right, only symbolic for now)
- More visible daily reward notification badge

## v0.16.11-beta

_Released 2025-07-29_

- Removed temporary links from 0.16.0 update
- Removed duplicate capitals & ghost regions
- Added simple "move to top" reorder option for companies
- Fixed produce all button still disabled after a work

## v0.16.10-beta

_Released 2025-07-28_

- Fixed bugged region development
- Added color name/badge/header choice for premium users (we will test it if it looks bad it may change)
- Added company dynamic link support

## v0.16.9-beta

_Released 2025-07-28_

- Adding dynamic links of elements in messages & articles:
    - Users
    - Battle
    - Region
    - Country
    - Mu
    - Article
- Moved the daily reward into /shop

## v0.16.8-beta

_Released 2025-07-27_

- Added a basic tutorial when new players join covering:
    - First "self work" in company
    - Find a job/work
    - Open cases
    - Upgrade skills
    - Fight, eat, fight
- You can now gift premiums to your crushes
- Added gift stats, ranking and badge!

## v0.16.7-beta

_Released 2025-07-23_

- New War page. (Will still improve in next weeks, with more stats)
- Battles available in region page.
- Premium users can set a short description
- Fix a bug on equipment market tax
- I changed my database provider, should be 2 times cheaper, thanks to Crudak who helped me a lot ![❤️](/_assets/svg/twemoji/2764.svg). So please tell us if you notice the game is slower or anything

## v0.16.6-beta

_Released 2025-07-21_

Added to the map:

- Andorra
- Bahrein
- Azores (Portugal)
- Madeira (Portugal)

Thanks to yousef!

Also bonus: Added jobs list in region pages

## v0.16.5-beta

_Released 2025-07-21_

- When you hit with 1% equipments, it will automatically unequip before your hit is calculated. No possible destruction of item.
- ~You can hit without bullet again.~ _This was reverted_
- Miss divides damages by 2 instead of doing no dmg (No possible crit)

## v0.16.4-beta

_Released 2025-07-21_

- Wages taxes are now shared with the region of company (depending on resistance, 30 resistance => 15% taxes hijacked)
- Added Wiki link on the layout
- Added warning & mute system for admins
- Fix account details trading market spendings/income. Now added in account only when orders actually matches
- Fixed election date displayed in /elections
- Fixed transaction bug on articles likes
- Fixed trading order not showing the Check Icon when matching
- Other changes

As planned in the v0.16.0, We gonna remove temporal links in 1 week:

- Kodi and edo - Recife
- Buenos aires - Canary islands
- Kenyan coast - Cabo delgado and niassa

## v0.16.3-beta

_Released 2025-07-19_

- Produce all button is available only for premiums ^^^^
- Added a “Unequip all” button on battles.
- Tips now generates a transaction
- Change on Level Ranking => Total Xp Ranking
- Added stats in country, mu & user tooltips
- Members of same family group cannot work or sell items to each other

## v0.16.2-beta

_Released 2025-07-17_

- Vice CP cannot vote laws anymore!
- Added Discord Login (compatible if your current discord account email is the same as warera)
- You can donate to your country
- See tips & likes on articles by clicking on tags
- Added username badges for MoD & MoD
- Fixed MU Chats
- Fixed all pagination
- Fixed the Government nomination bug
- Other fixes and stuff

## v0.16.1-beta

_Released 2025-07-14_

- Change staff badge ⇒ Community badge,
- Max money per 1k dmg for contracts 10 ⇒ 1,
- Oil production cost 10 pp & 10 petroleum ⇒ 1 pp & 1 petroluem,
- As ppl abusing it, new countries cannot attack or get attacked during 7 days,
- Government members cannot get money from their own contracts,
- Canceling open battles of new countries
- Multiplied all ownerd oil in all inventories by x10

## v0.16.0-beta

_Released 2025-07-13_

### Military units (MU)

- Ability to create/join and upgrade a military unit
- MU basically have upgrades giving bonus damages, internal chat and order system

### Battle

- You can earn money on battlefield
- Countries/MU can set multiple orders with different priority levels (high/medium/low)

### Companies

- Added an upgrade for max workers in company
- Destroying a company now will require to downgrade upgrades first
- Company value are now calculated at every upgrade

### Country

- Region upgrades that required money to be maintained now require OIL
- Region upgrades that required money to be constructed now require STEEL
- Added 2 government roles: Min of Economy & Min of Defense
- Cannot declare war to a country < 7 day old

### Rankings

- Premium months ranking
- MU rankings

### Map

- Thanks to the map team, 40+ countries has been added!
- Some far links over old map countries gap gonna be removed in 2 weeks

### Skills

- Removing construction & removing managment skills
- +1 free reset to everyone
- decreasing cost of skill reset 1 money per skill pt ⇒ 0.5 money per skill pt
- Cooldown of resetting skills 14 days ⇒ 7 days

### Inventory

- Countries and MU have now an inventory that can be managed and used on trade market.
- Upgrades of MU & Countries that require daily maintenance will consume OIL in the country or MU inventory
- Account (spending and income details) are now available for MU, Countries, and Premium users.

### Market

- Protection system to not match any order of: family members, MU where you are involved, country where you are at gov or president

### Items

- Added petroleum raw -> oil
- Replaced strategic resource oil -> rareEarths

### Econony balance

- Conquered regions now gets part of the region development incomes depending on the resistance level (30 resistance = 30% of income for initial country)
- Increasing production skill: +2 per level -> +3 per level (30 at max -> 40 at max)
- Bonus per strategic resource, 3+ of same type, from 1% => 0.5%

### Other

- Fix ground ranking from weekly to all time
- Some fixes, quality of life, UI/UX improvments…
- Deleting znarch

## v0.15.15-beta

_Released 2025-06-26_

- daily resistance regen 0 to 2 => 1 to 4 (rounded)
- region max resistance 30 => 40
- max country wage tax 99 => 45
- +15% bonus damage when defending a core region of your country (not including revolts)
- A dev server is available at [dev.warera.io](http://dev.warera.io) _(it's very experimental and may explode at any time)_

## v0.15.14-beta

_Released 2025-06-18_

- Added light ammo (production w/ only 1 lead!!).
- Gave everyone 10 free light ammo
- New accounts starting with 5 light ammo (steaks 5 => 3 steaks, bread 20 => 10)
- Fixed the issue where the last ammo was not counted in the hit.
- Prevent hitting w/ ammo when using a knife or no weapon.
- Prevent hitting without ammo when using guns
- Congress seat calculation: 2 + (countryPop/10) to → 2 + (countryPop/20).

## v0.15-13-beta

_Released 2025-06-15_

- Congress can now vote to impeach an inactive congress member.
- Inactive/banned congress member or gov members are not counted as possible voters for the laws.
- VCP can now vote laws.
- Congress seats from 10 to => 2 + (activePopulation / 10) (Max of 50).
- Congress Election automatically starts on 5th of each month (UTC+2)
- Presidential Election automatically starts on 1st of each month (UTC+2) (was the 4th before).

## v0.15.12-beta

_Released 2025-06-03_

- Nerfed dodge => Dodging now consume ammo & weapon durability but still not consuming equipments
- Fixed a bug where you could hit with 0 bullet
- Rollback of the new article country system => language system
- You can now select all languages in 1 click

## v0.15.11-beta

_Released 2025-06-02_

- 30 New countries:
    
    United Arab Emirates, Angola, Bangladesh, Bhutan, Ethiopia, Georgia, Israel, Iraq, Iceland, Jordan, Cambodia, North Korea, Laos, Lebanon, Sri Lanka, Madagascar, Myanmar, Mongolia, Malaysia, Mozambique, Namibia, Nigeria, Oman, Palestine, Somalia, Syria, Thailand, Vietnam, Yemen, South Africa
    
    (Thanks to the map drawer team, FMSK3E, Yousef & Master Exegamer)
    
- Replaced article language by country.
    
    So filtering article with a country gonna find global + country articles
    

## v0.15.10-beta

_Released 2025-05-30_

- Added a system to report articles/transactions/messages/users to admins.

## v0.15.9-beta

_Released 2025-05-29_

- Fixed hitting with nonexistent equipment or ammo.
- Fix visual bug on damage ranking.
- ~5 money tips => 3 money tips.~ _This change was reverted_
- Publish cost of 3 money (so 1 tip pa.

## v0.15.8-beta

_Released 2025-05-28_

- Voting in elections require lvl >= 5
- Fix unlimited company names.
- Fix unlimited votes in elections.
- Fix rounds history in battle.
- Auto country selection on register based on the IP location.
- You now need to empty prod before changing Company produced item from raw to finished product (abusing raw bonus).

## v0.15.7-beta

_Released 2025-05-25_

- Added a premium plan to support the game.
- Reduced new users money 50 => 5.
- Fixed the law to buy a region: requires also 5 possible voters in the target country.
- Region not linked to capital damage percent penalty: -15% => -25%.

## v0.15.6-beta

_Released 2025-05-16_

- Prevent VPN from accessing the game.
- Resources changes:
    - Created steel & lead.
    - Steel will be used to upgrade the companies.
    - Concrete is still used to create companies.
    - Iron is no longer used to make ammo, but to make steel.
    - Lead replace Iron in the ammo recipe.
    - Renamed resources, Cocain => Pill, Coca => Magical plant.
- Fix display bug in referrals page.

## v0.15.5-beta

_Released 2025-05-16_

- Creating companies now requires Concrete instead of money.
- Increased the daily reward from 5 => 10 money.
    - (Yes you got scammed if you already claimed it today)

## v0.15.4-beta

_Released 2025-05-14_

- Taking control of a country requires lvl 3 min.
- Confirmation modal for setting order.
- Prevent setting a referrer after level 3.
- All admin can now manage shared ip groups from ig panel.
- Display merge items cost in modal.
- Prevent self tipping & liking.
- Adding back company creation value in wealth ranking (wait end of hour for a recalculation).
- Money precision from 2 => 3. (0.11 => 0.111).
- Displaying money won per referral in referrals page.
- Fix pagination & job offer list (missing items)
- Prevent ppl from creating a work offer 2+ times better than the best offer.
- Adding transaction type filter in user transactions page.
- Border radius & fancy sh\*t.
- Admin can now delete articles.

## v0.15.3-beta

_Released 2025-05-11_

- Refactor of the ban system, added ban logs and access to ban actions for IG admins, don't hesitate to report suspicious transactions to us.
- Increased daily reward money from 3 => 5.
- Work application limit: 3 per day => 3 per hour.
- Article categories and languages added.
- Referral changes:
    - In order not to generate too much money at once, I decreased the one-time badge money for referrals: 100 => 20.
    - To compensate, added 10% lifetime money to the referrer for each badge of referrals (after lvl 10).
- Change of company building:
    - 100 money for the 2nd company, then +50 money per company instead of 200 for every companies.
    - The difference in money has been refunded if you have already bought companies.
- Chance to get items in cases:
    - T5: 0.5% => 0.05%
    - T4: 2% => 0.85%
    - T3: 8% => 7.1%
    - T2: 30%
    - T1: 60% => 62%
- Corrections:
    - +Pagination in user rankings.
    - Removed banned users from the rankings.

## v0.15.2-beta

_Released 2025-05-07_

### Multis

- Improved a lot the multi detection. Still working to make it better.
- Verifying your mail is now required at register.
- Banned 100+ accounts.
- If you share an ip with other users, please tell me on discord, so I can flag it and prevent you from getting banned.

### Laws

- Added a law (+event) to liberate a region.
- Displaying costs in law form.
- Reworked enacting cost on Alliance laws => it gonna cost enacting for the country that propose the law even if the other country doesn't accept.
- Added an enacting cost to **elections** laws.

### Other

- Removed the buggy onboarding, gonna rework it later.
- Display hunger in top bar.
- Added an italian region: Romagna & Tuscany.
- Improved europeans borders definition
- Upgraded database & server, some days ago, game should be way faster!

## v0.15.1-beta

_Released 2025-05-04_

- Fix of the battle badge rewards.
- Add article list & transactions list on user page
- Fix borders (ty Genocidio)
- Restore laws: send money & transfer region. Can be proposed only if there is **5+** unique possible voters in both countries.
- Added a public transactions logs page for users.
- Works logged in transactions.
- Prevent user from selling their only company.
- Disable inactive users after 7 => 3 days without a connection.

## v0.15.0-beta

_Released 2025-05-01_

- Removing min/max price from item trading & system offers.
- A lot of countries (ty MasterExegamer & FMSK3E & Yousef) :
- Cocain => Harder to produce, from 100 PP&coca to 200 PP&coca
- Development per country from 13 => 8.
- Take control cooldown per user 3 days => 5 days.
- Rework of the article write module
- New badges:
    - Reset survivor
    - Alpha tester
    - Terrain top 1 in battle
    - Terrain top 1 in round

## v0.10.0-beta

_Released 2025-03-20_

### Items

- Added fish & cooked fish items (better than steak and harder to produce).
- Reworked the prods need of livestock/steak so livestock is harder to produce and 1 cow = 1 steak.
- New Case item replacing looting of weapons/equipments. Just to add case opening with a cool animation.
- Adding biome to regions & to deposits: So coca will only appear in a tropical biome, fish in polar regions.

### Auth/Onboarding

- 1 mail to register/login (with verif code).
- Welcome modal to choose an username & a country.
- New users will no longer be automatically president.
- Basic economic tour => work in self company, produce, find and work in a job...
- Basic military tour => Go to a battle, hit, eat, hit.
- Users starts with 3 welcome cases and 1 company.
- Gave 3 cases to everyone!
- Locked some skills depending on the user level.
- Game welcome message.
- Block market until user has verified his email.

### Fixes

- Fix battle ended notifs.
- Fix double battle loot
- Fix and clean the notifications red dots.
- Fix skills descriptions
- Fix country accounts graph

### Laws

- Increase max active laws porposition per user 1=>2
- Added a law to accept the transfer of a region and added an money amount to the law.

### Other

- Add a border to flags when country is at war with player country, allies etc. (Add in CountryTooltip too)
- When there is no battles. Start an auto resistance battle in a random occupied country (flagged as "auto resistance" in the game & events)
- Add back inventory infos in companies page.
- Increase cost of set orders and more accessible button.
- Added a new skill: Entrepreneurship to self work (consumed instead of energy).
- Add a company at register instead of nothing.
- Contextual borders on map (red means enemy, blue means ally, dark gray means neutral)
- Display battles on map.
- Add a zoom +/- buttons on the map.
- Reversed the attacker/defender sides battles.

### Migrations

- Divided inventory cows by 4 because of the new steak production recipe.
- Replaced all old sand items to limestone.

## v0.8.1-alpha

_Released 2025-01-30_

- New countries (Morocco, Algeria, Tunisia, Libya & Egypt).
- Market UX rework.
- Skills UI improvement.
- Fix unlimited hit bug.
- Save selected ammo.
- Fix some region borders.

## v0.8.0-alpha

_Released 2025-01-27_

- Equipment:
    - Include Chest, Helmet, Boots, Gloves, Pant.
    - Equipment loot happens at the end of the fight (50/50 chance to get weapon or equipment).
    - You can no longer loot money on the battlefield.
- New Skills:
    - Dodge: Chance to dodge incoming damage in combat.
    - Precision: Chance that your damage will hit in battle. (otherwise miss)
    - Loot: Chance of looting an item at the end of a battle.
- Map:
    - New algorithm for placing labels.
    - Replaced city names with regions (some names still need to be changed).
    - Added Cyprus & Corsica
    - Removed regions to balance the size of the regions in the map:
        - 1 Slovenian region
        - 1 Croatian region
        - 1 Bosnian Region
        - 1 Albanian region
        - 1 Montenegro region
        - Border line precision improvements.
- Unlinked region changes:
    - Unlinked region battles malus increased from 10% to 15%.
    - Unlinked regions have -50% development income.
- Inventory:
    - Equip/Unequip/Merge/Sell directly from the inventory page.
- Other changes:
    - Added last seen date on user page.
    - Other UI changes...
    - Global application performance improvements.

## v0.7.2-alpha

_Released 2024-11-22_

- Introducing trading raw/products market.
- Old market is now used only for weapons (and later equipments)
- Notifications small rework
- Reintroducing concrete upgrade cost.
- Updated concrete recipe.
- Some other changes...

## v0.7.1-alpha

_Released 2024-11-11_

(Yes, we skipped many versions & features)

- **Elections** now start automatically when there is 1 active citizen and 1 candidate in the country.
- **Elections** will automatically end when every active citizen has voted.
- **Badges**: Round Top 1, Battle Top 1 & Elected President badge money rewards have been nerfed to prevent a bit of snowballing by older players.
- **Loots**: To reward players for fighting in battles, I added a chance to win money at the end of the battle.
- Deposit resources prod bonus is now live, you have to move your company on a deposit and produce the same item as the deposit

## v0.5.1-alpha

_Released 2024-09-30_

- Resistance => Region not owned by initial owner generates resistance every day. This resistance gives bonus on resistance battles.
- New Law => Law to send money to a country
- Law form => Law types are now divided by categories in the form.
- Fixing country account
- Some fixes & other ui stuff...

## v0.5.0-alpha

_Released 2024-09-25_

- Selecting region on map
- Attack action is now on regions page
- Government actions highlight
- Some ui changes...

## v0.4.3-alpha

_Released 2024-09-16_

- Removing all market offers from "vatoutou"
- Decreasing the cost of company upgrades
- Increasing medal money rewards
- Increasing production skills values
- Putting back logout & user menu
- Fixing issues...
- UI changes...

## v0.4.2-alpha

_Released 2024-09-03_

- Some RNG in actions (fight, construct, work).
- Battles are displayed in the attacked region page.
- User stats ui changes.

## v0.4.1-alpha

_Released 2024-09-02_

- Increasing reset skills cost.
- Displaying next level bonus in skills
- Skill categories are now displayed in the skills page
- Fixing some issues with the new skills system...
- Some ui change on bars

## v0.4.0-alpha

_Released 2024-09-01_

- **Big SKILLS & level system rework**
    - Merging the prod & strenght levels => into an **unique** level.
    - Leveling up will now give you **4 skill points** to spend on your skills.
    - Energy & Health bars => Health is spent on battlefield. Energy is spent on every actions (construction, working, fighting)
    - Your level has been migrated, and you should have corresponding skills points to spend.
    - Reworking weapons, now giving flat bonus to your stats.
    - The system may be unbalanced. I choose to launch it now to correct it faster and get feedback, please report any issues ❤️
    - Some skills are not implemented yet (dodge, blacksmithing..)
- More changes & improvements I already forgot...

## v0.3.1-alpha

_Released 2024-08-16_

- Fix referral form being shown on other users page
- Fix weird select input on modals
- Fix map borders
- Fix new countries election & go

## v0.2.0-alpha

_Released 2024-06-03_

Introducing a new "map centric" way to navigate, inspired by games like civ & eu4.  
A lot of thing changed in the code, their gonna be bugs, don't hesitate to report it ! I'm still working on improvements for this new version

Known issues :

- navigating on the login/register page
- mobile version gonna be reworked a bit
- chat not automatically refreshing
- events still missing
- alliance laws displayed but not working yet

## v0.1.1-alpha

_Released 2024-05-02_

- Region constructions
    - Bunker increases defenders damages if region is attacked
    - Military base increases attackers damages if region attacking from
    - Constructions are launched from laws
    - Citizens can now build constructions with their construction points
- Organize inventory by category
- The score highlighted in battles is the side winning at damages instead of points
- Stats bar displaying "max" when it's full
- Some ui changes...

## v0.1.0-alpha

_Released 2024-04-28_

- New company/prod system
    - A production bar has been added to the company
    - Working fill this bar
    - Owner have to produce by using the company prod bar
    - Company max/regen of prod can be upgraded
- Companies in left menu
- Changing wording for the daily reward
- Fix: You cannot attack an already attacked region
- Fix: Market item selection
- Fix: Hunger regen
- Fix: daily xp reward
- Header background images improvements
- Mobile top bar removed, replaced by a drawer containing same menu as desktop
- Some ui changes...

## v0.0.6-alpha

_Released 2024-04-22_

- Event for peace between countries
- Notification for new country law proposition
- Fix loot
- Badges give money

## 0.0.5-alpha

_Released 2024-05-02_

- Event for region transfer
- Tooltip for changing side button in battle
- round needed to win a battle from 5 => 3
- points needed to win a round from 140 => 300
- companies construction cost is now money
- bugfixes
- UI improvments

## 0.0.4-alpha

_Released 2024-04-21_

- Daily reward for users
- decrease the map size
- regen of energy and hunger are now displayed
- users can join a company one time per day
- fix company page bug (not loading)
- fix map height on mobile bug (home only displaying map)
- UI imporvements...

## 0.0.3-alpha

_Released 2024-04-17_

- Username are gray when user is not active (> 10 days)
- Changing colors for strength and production
- Fixing avatar selector modal
- Fixing bug on daily military xp
- Pimp on badges (gold, silver, bronze)
- Some UI improvements...

## 0.0.2-alpha

_Released 2024-04-16_

- Added workers total wage/prod in companies
- Increase size of the flag in the battle hit card
- Fixing silver ranking color in battles
- Added a tooltip on weapons items for critical chances & damages stats
