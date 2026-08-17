---
okf_version: "0.2"
type: GameTopic
title: "Country"
description: ""
tags: [warera, wiki, game-mechanics]
generated:
  by: process:extract_wiki.mjs
  at: "2026-08-12T14:37:01.274Z"
sources:
  - id: warera-wiki-upstream
    resource: "https://warera.wiki/en/country"
status: stable
stale_after: "2027-01-01"
---

# Country

A country is a group of players of the same in-game nationality which can collectively own [Regions](./region.md). There are currently 180 countries in the game. Countries have their own inventories (accounts), diplomacy, governments and more.

## Regions

Since the world map is split into regions, all countries start out with their “core regions” – these are the regions that are under the respective country's sovereignty in the real world.

Countries can conquer and occupy other countries' region by declaring [War](./war.md), attacking (opening a [Battle](./battle.md)) and winning.

Regions which contain Strategic Resources contribute to a country's [Production Bonus](./company.md#production-bonus-country-deposit).

## Government

Each country has a government, comprised of:

- one president, elected through a presidential [Election](./election.md)
- one vice-president, appointed by the president
- one minister of defense, appointed by the president
- one minister of economy, appointed by the president
- one minister of foreign affairs, appointed by the president
- a chamber of [Congress](./congress.md), elected through a congress [Election](./election.md)

The government of a country can propose and vote on [Laws](./law.md) applicable in that country, like taxes, diplomacy, or can impeach other members of government.

If a country lacks government (i.e. all members of government are inactive or banned), any player can take control of that country and self-declare their presidency (doing so in order to abuse this game mechanic in the advantage of another country will result in a game ban). Players cannot take control of other countries if they are part of a country's government; they must first resign from any official function they have in a state.

## Account

Countries have their own accounts, which means they can own Coins and Items.

A country collects Coins through Tax Laws. They can spend those Coins to enact Laws, maintain Buildings, buy other countries' regions, and more.

## Diplomacy

A country can pass diplomacy laws to declare:

- their allies
- [War](./war.md) to other countries
- their Sworn Enemy

Countries which are allied will receive a +10% damage bonus when fighting for each other. Each alliance costs 1 Coin per day.

Declaring war to another country will allow the two countries to attack each other's regions. Being at war with another country does not have a per-day price.

Countries will get a +10% damage bonus when fighting against their Sworn Enemy. Having a Sworn Enemy costs 3 Coins per day.

## Citizenship

All users will get assigned to a **Random** citizenship when they join the game. They can get another country's citizenship by using the onboarding menu, or by submitting a citizenship application on that country's profile. Citizenship applications can be approved or denied by a country's government

If a citizenship application is approved, the user in question will automatically give up their former citizenship in favour of their newer one.

A player cannot change citizenship if they are part of a country's government; they must first resign from any official title  
 

## Development

Every country starts with an initial amount of Development based on its active population and their average level

The initial development is calculated using the following formula:

```plaintext
initialDevelopment = ((active citizens × average level) / 20)^0.95
```

For example, if **Country X** has **100 active citizens** with an **average level of 25**:

```plaintext
((100 × 25) / 20)^0.95
= (125)^0.95
= 98.3
```

Country X would therefore start with approximately **98.3 Development**

## Paper Costs

Countries use Paper for various country-related actions, including  alliance maintenance, battle orders & defensive pacts

### **Sworn Enemy**

The Paper cost is calculated using the country's **Average Development**:

Paper Cost = floor(Average Development ÷ 10) × 10

For example, with **404.2 Average Development**:

floor(404.2 ÷ 10)  × 10 = **400 Paper**  
  
If you have **Fanatic Pacifist** ethics, you cannot have a Sworn Enemy, so this Paper cost does not apply

### Defensive Pact

The Paper cost is calculated using the country's **Average Development**:

Paper cost per pact = floor(Average Development ÷ 10) × 5 

For example, with **404.2 Average Development**:

floor(404.2 ÷ 10) × 5 = **200 Paper per pact**  
  
**Ethics affecting paper cost**  
If you have **Fanatic Diplomatic** ethics, Defensive Pact maintenance costs **50% less Paper**

If you have **Fanatic Isolationist** ethics, treaty maintenance costs are increased by **50%**

If you have **Unethical** ethics, you cannot have Defensive Pacts

### Alliance Maintenance

Alliance maintenance is calculated daily using the country's **Average Development** and the **average Development of its alliance members**:

floor(100% x Average Development + 50% x Average Member Development) = Daily Maintenance  
  
**Ethics affecting paper cost**  
If you have **Fanatic Isolationist** ethics, alliance maintenance costs are increased by **50%**

If you have **Unethical** ethics, you cannot be in an alliance

### Battle Orders

Battle Order Paper costs are based on the number of **active citizens**:  
 

| Order Priority | Base Paper Cost | Damage Bonus |
| --- | --- | --- |
| Low | 5 | +5% |
| Medium | 10 | +10% |
| High | 20 | +15% |

Paper Cost = Base Cost × max(1, floor(active citizens ÷ 5))

For example, with a **20 Paper** base cost and **15 active citizens**:

20 × max(1, floor(15 ÷ 5)) = **60 Paper**  
  
**Ethics affecting paper cost**  
If you have **Fanatic Diplomatic** ethics, Battle Orders supporting a Defensive Pact partner cost **50% less Paper**

If you have **Fanatic Isolationist** ethics, Battle Orders against your Sworn Enemy cost **50% less Paper**

If you have **Fanatic Pacifist** ethics, Battle Orders defending Core Regions and Revolts cost **0 Paper**

If you have **Unethical** ethics, Battle Orders cost **double Paper**

## List of countries

Currently, these 180 countries are in the game:

- [Afghanistan](./country/Afghanistan.md)
- [Albania](./country/Albania.md)
- [Algeria](./country/Algeria.md)
- [Andorra](./country/andorra.md)
- [Angola](./country/Angola.md)
- [Argentina](./country/Argentina.md)
- [Armenia](./country/Armenia.md)
- [Australia](./country/Australia.md)
- [Austria](./country/Austria.md)
- [Azerbaijan](./country/Azerbaijan.md)
- [Bahrain](./country/bahrain.md)
- [Bahamas](./country/Bahamas.md)
- [Bangladesh](./country/Bangladesh.md)
- [Belarus](./country/Belarus.md)
- [Belgium](./country/Belgium.md)
- [Belize](./country/Belize.md)
- [Benin](./country/Bhutan.md)
- [Bhutan](./country/Bhutan.md)
- [Bolivia](./country/Bhutan.md)
- [Bosnia](./country/Bosnia.md)
- [Botswana](./country/Botswana.md)
- [Brazil](./country/Brazil.md)
- [Brunei](./country/Brunei.md)
- [Bulgaria](./country/Bulgaria.md)
- [Burkina Faso](./country/Burkina-Faso.md)
- [Burundi](./country/Burundi.md)
- [Cambodia](./country/Cambodia.md)
- [Cameroon](./country/Cambodia.md)
- [Canada](./country/Canada.md)
- [Cape Verde](./country/Cape-Verde.md)
- [Central Africa](./country/Central-Africa.md)
- [Chad](./country/Chad.md)
- [Chile](./country/Chile.md)
- [China](./country/China.md)
- [Colombia](./country/Colombia.md)
- [Comoros](./country/comoros.md)
- [Congo](./country/Congo.md)
- [Costa Rica](./country/Costa-Rica.md)
- [Croatia](./country/Croatia.md)
- [Cuba](./country/Cuba.md)
- [Cyprus](./country/Cyprus.md)
- [Czechia](./country/Czechia.md)
- [Denmark](./country/Denmark.md)
- [Djibouti](./country/Djibouti.md)
- [Dominican Republic](./country/Dominican-Republic.md)
- [DR Congo](./country/DRCongo.md)
- [East Timor](./country/East-Timor.md)
- [Ecuador](./country/Ecuador.md)
- [Egypt](./country/Egypt.md)
- [El Salvador](./country/El-Salvador.md)
- [Equatorial Guinea](./country/Equatorial-Guinea.md)
- [Eritrea](./country/Eritrea.md)
- [Estonia](./country/Estonia.md)
- [Eswatini](./country/Eswatini.md)
- [Ethiopia](./country/Ethiopia.md)
- [Fiji](./country/Fiji.md)
- [Finland](./country/Finland.md)
- [France](./country/France.md)
- [Gabon](./country/Gabon.md)
- [Gambia](./country/Gambia.md)
- [Georgia](./country/Georgia.md)
- [Germany](./country/Germany.md)
- [Ghana](./country/Ghana.md)
- [Greece](./country/Greece.md)
- [Greenland](./country/Greenland.md)
- [Guatemala](./country/Guatemala.md)
- [Guinea](./country/Guinea.md)
- [Guinea-Bissau](./country/Guinea-Bissau.md)
- [Guyana](./country/Guyana.md)
- [Haiti](./country/Haiti.md)
- [Honduras](./country/Honduras.md)
- [Hungary](./country/Hungary.md)
- [Iceland](./country/Iceland.md)
- [India](./country/India.md)
- [Indonesia](./country/Indonesia.md)
- [Iran](./country/Iran.md)
- [Iraq](./country/Iraq.md)
- [Ireland](./country/Ireland.md)
- [Israel](./country/Israel.md)
- [Italy](./country/Italy.md)
- [Ivory Coast](./country/Ivory-Coast.md)
- [Jamaica](./country/Jamaica.md)
- [Japan](./country/Japan.md)
- [Jordan](./country/Jordan.md)
- [Kazakhstan](./country/Kazakhstan.md)
- [Kenya](./country/Kenya.md)
- [Kosovo](./country/Kosovo.md)
- [Kuwait](./country/Kuwait.md)
- [Kyrgyzstan](./country/Kyrgyzstan.md)
- [Laos](./country/Laos.md)
- [Latvia](./country/Latvia.md)
- [Lebanon](./country/Lebanon.md)
- [Lesotho](./country/Lesotho.md)
- [Liberia](./country/Liberia.md)
- [Libya](./country/Libya.md)
- [Liechtenstein](./country/liechtenstein.md)
- [Lithuania](./country/Lithuania.md)
- [Luxembourg](./country/Luxembourg.md)
- [Madagascar](./country/Madagascar.md)
- [Malawi](./country/Malawi.md)
- [Malaysia](./country/Malaysia.md)
- [Mali](./country/Mali.md)
- [Malta](./country/Malta.md)
- [Mauritius](./country/mauritius.md)
- [Mauritania](./country/Mauritania.md)
- [Mexico](./country/Mexico.md)
- [Moldova](./country/Moldova.md)
- [Mongolia](./country/Mongolia.md)
- [Montenegro](./country/Montenegro.md)
- [Morocco](./country/Morocco.md)
- [Mozambique](./country/Mozambique.md)
- [Myanmar](./country/Myanmar.md)
- [Namibia](./country/Namibia.md)
- [Nepal](./country/Nepal.md)
- [Netherlands](./country/Netherlands.md)
- [New Zealand](./country/New-Zealand.md)
- [Nicaragua](./country/Nicaragua.md)
- [Niger](./country/Niger.md)
- [Nigeria](./country/Nigeria.md)
- [North Korea / United Korea](./country/North-Korea.md)
- [North Macedonia](./country/North-Macedonia.md)
- [Norway](./country/Norway.md)
- [Oman](./country/Oman.md)
- [Pakistan](./country/Pakistan.md)
- [Palestine](./country/Palestine.md)
- [Panama](./country/Panama.md)
- [Papua New Guinea](./country/Papua-New-Guinea.md)
- [Paraguay](./country/Paraguay.md)
- [Peru](./country/Peru.md)
- [Philippines](./country/Philippines.md)
- [Poland](./country/Poland.md)
- [Portugal](./country/Portugal.md)
- [Puerto Rico](./country/Puerto-Rico.md)
- [Qatar](./country/Qatar.md)
- [Romania](./country/Romania.md)
- [Russia](./country/Russia.md)
- [Rwanda](./country/Rwanda.md)
- [Saudi Arabia](./country/Saudi-Arabia.md)
- [Senegal](./country/Senegal.md)
- [Serbia](./country/Serbia.md)
- [Sierra Leone](./country/Sierra-Leone.md)
- [Singapore](./country/Singapore.md)
- [Slovakia](./country/Slovakia.md)
- [Slovenia](./country/Slovenia.md)
- [Solomon Islands](./country/Solomon-Islands.md)
- [Somalia](./country/Somalia.md)
- [South Africa](./country/South-Africa.md)
- [South Korea](./country/South-Korea.md)
- [South Sudan](./country/South-Sudan.md)
- [Spain](./country/Spain.md)
- [Sri Lanka](./country/Sri-Lanka.md)
- [Sudan](./country/Sudan.md)
- [Suriname](./country/Suriname.md)
- [Sweden](./country/Sweden.md)
- [Switzerland](./country/Switzerland.md)
- [Syria](./country/Syria.md)
- [São Tomé and Príncipe](./country/S%C3%A3o-Tom%C3%A9-and-Pr%C3%ADncipe.md)
- [Taiwan](./country/Taiwan.md)
- [Tajikistan](./country/Tajikistan.md)
- [Tanzania](./country/Tanzania.md)
- [Thailand](./country/Thailand.md)
- [Togo](./country/Togo.md)
- [Trinidad and Tobago](./country/TrinidadAndTobago.md)
- [Tunisia](./country/Tunisia.md)
- [Turkiye](./country/Turkey.md)
- [Turkmenistan](./country/Turkmenistan.md)
- [Uganda](./country/Uganda.md)
- [Ukraine](./country/Ukraine.md)
- [United Arab Emirates](./country/UnitedArabEmirates.md)
- [United Kingdom](./country/UnitedKingdom.md)
- [United States](./country/UnitedStates.md)
- [Uruguay](./country/Uruguay.md)
- [Uzbekistan](./country/Uzbekistan.md)
- [Vanuatu](./country/Vanuatu.md)
- [Vatican](./country/vatican.md)
- [Venezuela](./country/Venezuela.md)
- [Vietnam](./country/Vietnam.md)
- [Yemen](./country/Yemen.md)
- [Zambia](./country/Zambia.md)
- [Zimbabwe](./country/Zimbabwe.md)
