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

<details><summary><bold><kbd>/coalition list</kbd><br></bold></summary><p>List the bot coalitions</p><p><strong>Arguments:</strong></p><p><code>[filter]</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>Only list alliances or guilds containing this filter<br>(A single line of text)<br></blockquote><p><code>[-i listIds]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>List the alliance and guild ids instead of names<br></blockquote><p><code>[-d ignoreDeleted]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Ignore deleted alliances<br></blockquote>

---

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

<details><summary><bold><kbd>/coalition generate</kbd><br></bold></summary><p>Generate a named coalition by the treaty web of an alliance</p><p><strong>Arguments:</strong></p><p><code>&lt;coalition&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;rootAlliance&gt;</code> - <a href="https://t.ly/maKT#dballiance">DBAlliance</a></p><blockquote>An alliance name id or url<br></blockquote><p><code>[topX=80]</code> - <a href="https://t.ly/maKT#int">int</a></p><blockquote>Include only the top alliances<br>(A whole number)<br></blockquote>

---

</details>

# Using guilds in coalitions

Guilds will resolve to their currently registered alliance when used in nation or alliance commands

e.g. Offshores which frequently change alliance, but may have the same guild

Copy and use the guild id in the coalition commands above: [How To Obtain Guild Id](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)

# See also

- [Locutus/Wiki/do_not_raid](../wiki/do_not_raid)