# Find a member in range of an enemy

Using the enemies nation link

### `/war counter nation`
Get a list of nations to counter an enemy
Add `-o` to ignore nations with 5 offensive slots
Add `-w` to filter out weak attackers
Add `-a` to only list active nations (past hour)

**Arguments:**

`<target>` - [DBNation](https://t.ly/maKT#dbnation)

> nation id, name or url

`[counterWith]` - [Set<DBNation>](https://t.ly/maKT#setdbnation)

> Nations to counter with
> Default: This guild's alliance nations
> (A comma separated list of nations, alliances and filters)

`[-o allowAttackersWithMaxOffensives]` - [boolean](https://t.ly/maKT#boolean)

> Show counters from nations at max offensive wars
> i.e. They can counter when they finish a war

`[-w filterWeak]` - [boolean](https://t.ly/maKT#boolean)

> Remove countering nations weaker than the enemy

`[-a onlyActive]` - [boolean](https://t.ly/maKT#boolean)

> Remove countering nations that are inactive (2 days)

`[-d requireDiscord]` - [boolean](https://t.ly/maKT#boolean)

> Remove countering nations NOT registered with Locutus

`[-p ping]` - [boolean](https://t.ly/maKT#boolean)

> Include the discord mention of countering nations

`[-s allowSameAlliance]` - [boolean](https://t.ly/maKT#boolean)

> Include counters from the same alliance as the defender



---



Using the war url

### `/war counter url`
Get a list of nations to counter a war
Add `-o` to ignore nations with 5 offensive slots
Add `-w` to filter out weak attackers
Add `-a` to only list active nations (past hour)

**Arguments:**

`<war>` - [DBWar](https://t.ly/maKT#dbwar)

> A war id or url

`[counterWith]` - [Set<DBNation>](https://t.ly/maKT#setdbnation)

> Nations to counter with
> Default: This guild's alliance nations
> (A comma separated list of nations, alliances and filters)

`[-o allowAttackersWithMaxOffensives]` - [boolean](https://t.ly/maKT#boolean)

> Show counters from nations at max offensive wars
> i.e. They can counter when they finish a war

`[-w filterWeak]` - [boolean](https://t.ly/maKT#boolean)

> Remove countering nations weaker than the enemy

`[-a onlyActive]` - [boolean](https://t.ly/maKT#boolean)

> Remove countering nations that are inactive (2 days)

`[-d requireDiscord]` - [boolean](https://t.ly/maKT#boolean)

> Remove countering nations NOT registered with Locutus

`[-p ping]` - [boolean](https://t.ly/maKT#boolean)

> Include the discord mention of countering nations

`[-s allowSameAlliance]` - [boolean](https://t.ly/maKT#boolean)

> Include counters from the same alliance as the defender



---



# Create a sheet of uncountered enemies

### `/war counter sheet`
Generate a sheet with a list of nations attacking `allies`
(Defaults to those attacking allies)
Please still check the war history in case it is not valid to counter (and add a note to the note column indicating such)
Add `-a` to filter out applicants
Add `-i` to filter out inactive members
Add `-e` to include enemies not attacking

**Arguments:**

`[enemyFilter]` - [Set<DBNation>](https://t.ly/maKT#setdbnation)

> Only include these attackers
> (A comma separated list of nations, alliances and filters)

`[allies]` - [Set<DBAlliance>](https://t.ly/maKT#setdballiance)

> Show attackers against these alliances
> (A comma separated list of alliances)

`[-a excludeApplicants]` - [boolean](https://t.ly/maKT#boolean)

> Exclude applicants

`[-i excludeInactives]` - [boolean](https://t.ly/maKT#boolean)

> Exclude inactive nations (3.4 days)

`[-e includeAllEnemies]` - [boolean](https://t.ly/maKT#boolean)

> Include enemies not attacking

`[-s sheetUrl]` - [String](https://t.ly/maKT#string)

> A single line of text



---



# Create a war room

### `/war room create`
Create a war room
Add `-p` to ping users that are added
Add `-a` to skip adding users
Add `-f` to force create channels (if checks fail)
Add `-m` to send standard counter messages

**Arguments:**

`<enemy>` - [DBNation](https://t.ly/maKT#dbnation)

> nation id, name or url

`<attackers>` - [Set<DBNation>](https://t.ly/maKT#setdbnation)

> Nations to counter with
> Default: This guild's alliance nations
> (A comma separated list of nations, alliances and filters)

`[max=3]` - [int](https://t.ly/maKT#int)

> Max number of nations to counter with
> (A whole number)

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

`[-w excludeWeakAttackers]` - [boolean](https://t.ly/maKT#boolean)

> Remove countering nations weaker than the enemy

`[-d requireDiscord]` - [boolean](https://t.ly/maKT#boolean)

> Remove countering nations NOT registered with Locutus

`[-o allowAttackersWithMaxOffensives]` - [boolean](https://t.ly/maKT#boolean)

> Show counters from nations at max offensive wars
> i.e. They can counter when they finish a war

`[-p pingMembers]` - [boolean](https://t.ly/maKT#boolean)

> Ping the countering nations on discord

`[-a skipAddMembers]` - [boolean](https://t.ly/maKT#boolean)

> Do not add countering nations to a war room for the enemy

`[-m sendMail]` - [boolean](https://t.ly/maKT#boolean)

> Send counter message ingame to the nations countering



---



# Auto find counters and create war rooms

### `/war counter auto`
Auto generate counters
Add `-p` to ping users that are added
Add `-a` to skip adding users
Add `-m` to send standard counter messages

**Arguments:**

`<enemy>` - [DBNation](https://t.ly/maKT#dbnation)

> nation id, name or url

`[attackers]` - [Set<DBNation>](https://t.ly/maKT#setdbnation)

> Nations to counter with
> Default: This guild's alliance nations
> (A comma separated list of nations, alliances and filters)

`[max=3]` - [int](https://t.ly/maKT#int)

> Max number of nations to counter with
> (A whole number)

`[-p pingMembers]` - [boolean](https://t.ly/maKT#boolean)

> Ping the countering nations on discord

`[-a skipAddMembers]` - [boolean](https://t.ly/maKT#boolean)

> Do not add countering nations to a war room for the enemy

`[-m sendMail]` - [boolean](https://t.ly/maKT#boolean)

> Send counter message ingame to the nations countering



---



# General player tips for countering:
A counter is when an alliance declares a war on a nation for attacking one of its members/applicants. They are usually authorized counters for unprovoked attacks on members.

Unlike a raid, the goal of a counter isn't to profit, it's to get the enemy's military down to inhibit their ability to raid or damage our members. If you have spare MAP and they have low (or no) units, it is usually better to hold your attacks until they buy more military.

The alliance can cover costs for a counter

1.  Switch your mmr for the counter (e.g. mmr=5051 for a pirate with only soldiers, mmr=5551 for a militarized enemy)

2.  Use e.g. `/nation score nation: @user builtmmr: 5551` to see if you will be in war range if you buy military units now. If you will not be in range, you will want to buy those units AFTER you declare your war.

3.  If you think you might need resources for your counter (e.g. money, munitions, steel, aluminum, gasoline), withdraw your own funds, or ask in #grant-requests (it will be sent as a loan and what you spend will be reimbursed)

4.  Units can be purchased each day. It is therefore preferable to declare (along with the other people countering) just before day change, and buy your units then. Note: You can change your day change: <https://politicsandwar.com/account/>

5.  After declaring, use your war room to communicate with other people countering.

6.  After you finish the counter (win, lose or timeout), request reimbursement in #grant-requests by posting the war link

7.  When the conflict is over, you can sell some of your military and switch back to your peacetime mmr.

Tips:

-   Focus on taking down the units the enemy is strongest in. If the enemy has strong ground or air, take that down first.

-   If the enemy is weak and their military is not currently a threat, get a blockade up and sit on them

-   Don't airstrike infra, cash, waste fortifies, or double blockades, or unnecessarily suicide units