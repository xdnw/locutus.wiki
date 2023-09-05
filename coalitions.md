- In built coalitions have functionality, such as for do not raid, or banking.
- Create custom coalitions for your own use.
- Mention coalitions in commands using `~coalitionName` e.g.

`/who nationoralliances: ~coalitionName,#position>1`

# In built coalitions

- DNR: `Alliances to inclide members and applicants in the Do Not Raid list`
- DNR_MEMBER: `Alliances to include members of in the Do Not Raid list`
- CAN_RAID: `Alliances to not include in the Do Not Raid list`
- FA_FIRST: `Alliances to e.g. request peace before countering`
- CAN_RAID_INACTIVE: `Alliances to not include inactives in the Do Not Raid list`
- COUNTER: `Alliances to always counter`
- IGNORE_FA: `Alliances to not ping fa for`
- ENEMIES: `Enemies`
- ALLIES: `Allies`
- MASKEDALLIANCES: `Additional alliances to mask with `/role autoassign` (if alliance masking is enabled)`
- TRADE: ``
- OFFSHORE: `Alliances that this guild offshores to`
- OFFSHORING: `Alliances that offshore to this alliance's bank`
- TRACK_DEPOSITS: `Alliances to track the deposits of`
- UNTRACKED: `Dont track war alerts from these alliances`
- WHITELISTED: `Is whitelisted to use locutus commands (root admin)`
- WHITELISTED_AUTO: `Auto generated whitelist, any changes will be reverted`
- RAIDPERMS: `Root coalition- for allowing access to raid tools`
- FROZEN_FUNDS: `Funds frozen by game admin or by member ban ingame`
- GROUND_ALERTS: `The coalition to use for alliance ground alerts. See setting: `AA_GROUND_UNIT_ALERTS``

# Adding to in-built coalition

`/coalition add alliances: AA:Rose coalitionname: ALLIES`

# Listing your current coalitions

| :books:  List the bot coalitions |
|-|

<details><summary><bold><kbd>/coalition list</kbd><br></bold></summary>List the bot coalitions

**Arguments:**

`[filter]` - [String](https://t.ly/maKT#string)

> Only list alliances or guilds containing this filter
> (A single line of text)

`[-i listIds]` - [boolean](https://t.ly/maKT#boolean)

> List the alliance and guild ids instead of names

`[-d ignoreDeleted]` - [boolean](https://t.ly/maKT#boolean)

> Ignore deleted alliances

</details>

# Removing a coalition

## Removing a single alliance

`/coalition remove alliances: AA:Rose coalitionname: ALLIES`

## Removing an entire coalition

`/coalition delete coalitionname: ALLIES`

# Creating a custom coaltion

`/coalition create alliances: AA:Camelot,AA:Aurora coalitionname: big_bois`

# Generating a coalition from treaty web

| :books:  Generate a named coalition by the treaty web of an alliance |
|-|

<details><summary><bold><kbd>/coalition generate</kbd><br></bold></summary>Generate a named coalition by the treaty web of an alliance

**Arguments:**

`<coalition>` - [String](https://t.ly/maKT#string)

> A single line of text

`<rootAlliance>` - [DBAlliance](https://t.ly/maKT#dballiance)

> An alliance name id or url

`[topX=80]` - [int](https://t.ly/maKT#int)

> Include only the top alliances
> (A whole number)

</details>

# Using guilds in coalitions

Guilds will resolve to their currently registered alliance when used in nation or alliance commands

e.g. Offshores which frequently change alliance, but may have the same guild

Copy and use the guild id in the coalition commands above: [How To Obtain Guild Id](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)

# See also

- [Locutus/Wiki/do_not_raid](../wiki/do_not_raid)