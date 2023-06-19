## Command Syntax

 - `<arg>` - A required parameter

 - `[arg]` - An optional parameter

 - `<arg1|arg2>` - Multiple parameters options

 - `<arg=value>` - Default or suggested value

 - `[-f flag]` - A optional command argument flag


## Example discord usage

For `who <nations> [-l list]`

Slash: `/who nations:Rose list:True`

Message: `$who Rose -l`

---

# Commands

---


## /admin apiUsageStats
`No description provided`

**Arguments:**

`<cached>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin clear_deleted_coalition_entries
Remove deleted alliances or guilds from a coalition
Note: Do not remove deleted offshores or banks if you want to use their previous transactions in deposit calculations

**Arguments:**

`<coalition>` - [Coalition](https://github.com/xdnw/locutus/wiki/Arguments#Coalition)

> One of the default Locutus coalition names

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin displayGuildPerms
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin dm
`No description provided`

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<message>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin importEmoji
Import all emojis from another guild

**Arguments:**

`<guild>` - [Guild](https://github.com/xdnw/locutus/wiki/Arguments#Guild)

> A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin importGuildKeys
Check if current api keys are valid

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin leaveServer
`No description provided`

**Arguments:**

`<guildId>` - [long](https://github.com/xdnw/locutus/wiki/Arguments#long)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin listAuthenticated
List users in the guild that have provided login credentials to locutus

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin listExpiredGuilds
`No description provided`

**Arguments:**

`<checkMessages>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin listExpiredOffshores
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin listGuildOwners
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin listGuildPerms
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin list_login_times
`This command is public`

Generate a sheet of recorded login times for a set of nations within a time range

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url


---

## /admin msgInfo
View a list of reactions on a message sent by or mentioning the bot

**Arguments:**

`<message>` - [Message](https://github.com/xdnw/locutus/wiki/Arguments#Message)

> A discord message url

`[-i useIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List the ids of users who reacted

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin rootApiUsageStats
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin stop
`No description provided`

**Arguments:**

`<save>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync discord
Pull registered nations from locutus
(or a provided url)

**Arguments:**

`[url]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncBanks
`No description provided`

**Arguments:**

`[alliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[timestamp]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncBlockades
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncCities
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncInfraLand
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncLootFromAttacks
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncMetrics
`No description provided`

**Arguments:**

`[topX=80]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncNations
`No description provided`

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncReferrals
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncforum
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncinterviews
Force an update of all interview channels and print the results

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync treasures
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin validateAPIKeys
Check if current api keys are valid

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin wiki save
`No description provided`

**Arguments:**

`[pathRelative]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alerts audit optout
Opt out of audit alerts

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alerts beige beigeAlert
Set a reminder for when a nation leaves beige or VM

**Arguments:**

`<targets>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[requiredLoot]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Require targets to have at least this much loot
> Resources are valued at weekly market average prices
> (A decimal number)

`[-s allowOutOfScore]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Allow targets this much ns below your score range

**Required Permissions:**

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>CoalitionPermission(value: RAIDPERMS)</summary><p>Must be run in a guild added to a coalition by the bot developer</p></details>
<details><summary>RolePermission(value: { BEIGE_ALERT })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alerts beige beigeAlertMode
Set the types of nations to receive automatic beige alerts for

**Arguments:**

`<mode>` - [BeigeAlertMode](https://github.com/xdnw/locutus/wiki/Arguments#BeigeAlertMode)

> A mode for receiving alerts when a nation leaves beige

**Required Permissions:**

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>RolePermission(value: { BEIGE_ALERT,BEIGE_ALERT_OPT_OUT }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>CoalitionPermission(value: RAIDPERMS)</summary><p>Must be run in a guild added to a coalition by the bot developer</p></details>

---

## /alerts beige beigeAlertOptOut
Opt out of beige alerts

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alerts beige beigeAlertRequiredLoot
Set the required amount of loot for automatic beige alerts
Defaults to $15m

**Arguments:**

`<requiredLoot>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> Require the target to have at least this much estimated loot
> Resources are valued at weekly market average prices
> (A decimal number)

**Required Permissions:**

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>CoalitionPermission(value: RAIDPERMS)</summary><p>Must be run in a guild added to a coalition by the bot developer</p></details>

---

## /alerts beige beigeAlertRequiredStatus
Only get the automatic beige alerts if you have the online status on discord
Note: You will still receive alerts for targets you have subscribed to via `$alerts beige beigereminders`

**Arguments:**

`<status>` - [BeigeAlertRequiredStatus](https://github.com/xdnw/locutus/wiki/Arguments#BeigeAlertRequiredStatus)

> A discord status for receiving alerts when a nation leaves beige

**Required Permissions:**

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>CoalitionPermission(value: RAIDPERMS)</summary><p>Must be run in a guild added to a coalition by the bot developer</p></details>

---

## /alerts beige beigeReminders
List your current beige reminders

`This command has no arguments`

**Required Permissions:**

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>CoalitionPermission(value: RAIDPERMS)</summary><p>Must be run in a guild added to a coalition by the bot developer</p></details>

---

## /alerts beige removeBeigeReminder
`This command is public`

Remove your beige reminders

**Arguments:**

`<nationsToRemove>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters


---

## /alerts beige setBeigeAlertScoreLeeway
Allow receiving automatic beige alerts a certain nation score below your current war range

**Arguments:**

`<scoreLeeway>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

**Required Permissions:**

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>CoalitionPermission(value: RAIDPERMS)</summary><p>Must be run in a guild added to a coalition by the bot developer</p></details>

---

## /alerts login
`This command is public`

Get an alert on discord when a target logs in within the next 5 days
Useful if you want to know when they might defeat you in war or perform an attack

**Arguments:**

`<target>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-w doNotRequireWar]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /alerts trade margin
Create an alert for specific differences between buy and sell prices for in-game resource trades

**Arguments:**

`<resources>` - [List&lt;ResourceType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`<aboveOrBelow>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<ppu>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Price per unit
> (A whole number)

`<duration>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> How long to subscribe for
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /alerts trade mistrade
Create an alert when an in-game trade for a resource is past the top price point of the opposite buy or sell offer

**Arguments:**

`<resources>` - [List&lt;ResourceType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`<aboveOrBelow>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<ppu>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Price per unit
> (A whole number)

`<duration>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> How long to subscribe for
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /alerts trade no_offers
Create an alert when there are no standing offers for resources in-game

**Arguments:**

`<resources>` - [List&lt;ResourceType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`<duration>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> How long to subscribe for
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /alerts trade price
Create an alert when an in-game trade for a resource at an absolute price point

**Arguments:**

`<resource>` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`<buyOrSell>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<aboveOrBelow>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<ppu>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Price per unit
> (A whole number)

`<duration>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> How long to subscribe for
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Required Permissions:**

<details><summary>RolePermission(value: { TRADE_ALERT })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /alerts trade undercut
Create an alert when a top offer you have in-game is undercut by another nation

**Arguments:**

`<resources>` - [List&lt;ResourceType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`<buyOrSell>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<duration>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> How long to subscribe for
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /alliance cost
`This command is public`

Get the value of nations including their cities, projects and units

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-u update]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /alliance departures
`This command is public`

List the alliance rank changes of a nation or alliance members

**Arguments:**

`<nationOrAlliance>` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`[time]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[filter]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> Only include these nations
> (A comma separated list of nations, alliances and filters)

`[-a ignoreInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ignore inactive nations (7 days)

`[-v ignoreVM]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ignore nations in vacation mode

`[-m ignoreMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ignore nations currently a member of an alliance

`[-i listIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Attach a list of all nation ids found


---

## /alliance edit
Edit an attribute of your in-game alliance
Attributes match the in-game fields and are case sensitive
Run the command without arguments to get a list of attributes

**Arguments:**

`<alliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[attribute]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[value]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alliance listAllianceMembers
List all in-game alliance members

**Arguments:**

`<page>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /alliance markAsOffshore
`This command is public`

Mark an alliance as the offshore of another

**Arguments:**

`<offshore>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`<parent>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url


---

## /alliance revenue
`This command is public`

Get the revenue of nations or alliances

**Arguments:**

`<nations>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-t includeUntaxable]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include the revenue of nations unable to be taxed

`[-b excludeNationBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Exclude the new nation bonus


---

## /alliance sheets sheet
Create a sheet of alliances with customized columns
See <https://github.com/xdnw/locutus/wiki/Nation-Filters> for a list of placeholders

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The nations to include in each alliance
> (A comma separated list of nations, alliances and filters)

`<columns>` - [List&lt;String&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> The columns to use in the sheet
> (Multiple words or text separated by spaces)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM,INTERNAL_AFFAIRS,ECON,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /alliance sheets stockpileSheet
List all nations in the alliance and their in-game resource stockpile

**Arguments:**

`[nationFilter]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> Only include stockpiles from these nations
> (A comma separated list of nations, alliances and filters)

`[-n normalize]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Divide stockpiles by city count

`[-e onlyShowExcess]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Only show the resources well above warchest and city operation requirements

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON_STAFF,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /alliance sheets warchestSheet
Get a sheet of members and their saved up warchest (can include deposits and potential revenue)

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-c perCityWarchest]` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> The required warchest per city. Else uses the guild default
> (A comma separated list of resources and their amounts)

`[-g includeGrants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Count current grants against warchest totals

`[-n doNotNormalizeDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If negative deposits are NOT normalized (to ignore negatives)

`[-d ignoreDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If deposits are NOT included in warchest totals

`[-e ignoreStockpileInExcess]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not count resources above the required amount toward total warchest value

`[-r includeRevenueDays]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Include days of potential revenue toward warchest resources
> (A whole number)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON_STAFF,ECON,MILCOM,MILCOM_NO_PINGS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /alliance stats allianceMetricsAB
`This command is public`

Graph an alliance metric over time for two coalitions

**Arguments:**

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<coalition1>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<coalition2>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /alliance stats allianceMetricsCompareByTurn
`This command is public`

Graph an alliance metric over time for a coalition

**Arguments:**

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /alliance stats allianceNationsSheet
Create a google sheet of nations, grouped by alliance, with the specified columns
Prefix a column with `avg:` to force an average
Prefix a column with `total:` to force a total

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<columns>` - [List&lt;String&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> The columns to have. See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>
> (Multiple words or text separated by spaces)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-t useTotal]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Use the sum of each nation's attributes instead of the average

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON,MILCOM,FOREIGN_AFFAIRS,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alliance stats counterStats
View the percent times an alliance counters in-game wars

**Arguments:**

`<alliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alliance stats metricsByTurn
`This command is public`

Graph an alliance metric over time for a coalition

**Arguments:**

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<coalition>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /alliance stats ranking
`This command is public`

Rank alliances by a metric

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`[-r reverseOrder]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /alliance stats rankingTime
`This command is public`

Rank alliances by a metric over a specified time period

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<timeStart>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<timeEnd>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-r reverseOrder]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /alliance stockpile
View the resources in a nation or alliance

**Arguments:**

`<nationOrAlliance>` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /alliance treaty approve
Approve a pending treaty from an alliance

**Arguments:**

`<senders>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> Alliance that sent the treaty
> (A comma separated list of alliances)

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { FOREIGN_AFFAIRS }, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alliance treaty cancel
Cancel a treaty in-game

**Arguments:**

`<senders>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> The other alliance the treaty is with
> (A comma separated list of alliances)

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { FOREIGN_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alliance treaty list
`This command is public`

List the treaties of the provided alliances
Note: If you have the FORIEGN_AFFAIRS role you can view the pending treaties of your own alliance from its guild

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances


---

## /alliance treaty send
Send a treaty to an alliance

**Arguments:**

`<receiver>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> Alliance to send treaty to
> (An alliance name id or url)

`<type>` - [TreatyType](https://github.com/xdnw/locutus/wiki/Arguments#TreatyType)

> An in-game treaty type

`<days>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[message]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { FOREIGN_AFFAIRS }, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /announcement archive
Set the archive status of the bot's announcement

**Arguments:**

`<announcementId>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[archive]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,MILCOM,ADMIN,FOREIGN_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /announcement create
Send an announcement to multiple nations, with random variations for each receiver


**Arguments:**

`<sendTo>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`<subject>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> The subject used for sending an in-game mail if a discord direct message fails
> (A single line of text)

`<announcement>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> The message you want to send
> (A single line of text)

`<replacements>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> Lines of replacement words or phrases, separated by `|` for each variation
> Add multiple lines for each replacement you want
> (A single line of text)

`[-v requiredVariation=0]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The required number of differences between each message
> (A whole number)

`[-r requiredDepth=0]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The required depth of changes from the original message
> (A whole number)

`[-s seed]` - [Long](https://github.com/xdnw/locutus/wiki/Arguments#Long)

> Variation seed. The same seed will produce the same variations, otherwise results are random
> (A whole number)

`[-m sendMail]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If messages are sent in-game

`[-d sendDM]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If messages are sent via discord direct message

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>HasApi()</summary><p>Must be used in a guild with a valid API_KEY configured</p></details>

---

## /announcement read
Mark an announcement by the bot as read/unread

**Arguments:**

`<ann_id>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[markRead]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /audit hasNotBoughtSpies
Returns the audit excerpt and lists nations who have not bought spies

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /audit run
Generate an audit report of a list of nations

**Arguments:**

`<nationList>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> Nations to audit
> (A comma separated list of nations, alliances and filters)

`[audits]` - [Set&lt;AuditType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetAuditType)

> Only perform these audits (default: all)
> (A comma separated list of audit types)

`[-u pingUser]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ping the user on discord with their audit

`[-m mailResults]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Mail the audit to each nation in-game

`[-c postInInterviewChannels]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Post the audit in the interview channels (if exists)

`[-s skipUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Skip updating nation info from the game

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /bank deposit
Instruct nations to deposit resources into the alliance bank
If multiple keep modes are set the largest values will be used

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[sheetAmounts]` - [TransferSheet](https://github.com/xdnw/locutus/wiki/Arguments#TransferSheet)

> A spreadsheet of nations and amounts to deposit
> Columns must be named after the resource names
> (A google spreadsheet id or url. Must have a `nation` or `leader` column as well as the names of each resource)

`[amount]` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> Exact amount of resources to deposit (capped at resources on nation). Throws error if any of the other deposit modes are set
> (A comma separated list of resources and their amounts)

`[rawsDays]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Number of days of city raw resource consumption to keep
> Recommended value: 5
> (A decimal number)

`[-d rawsNoDailyCash]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not keep money above the daily login bonus

`[-c rawsNoCash]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not keep any money

`[keepWarchestFactor]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Number of default warchests to keep per city
> Recommended value: 1
> Default warchest is is set via the settings command
> (A decimal number)

`[keepPerCity]` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> Amount of resources to keep per city
> (A comma separated list of resources and their amounts)

`[keepTotal]` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> Amount of resources to keep in total
> (A comma separated list of resources and their amounts)

`[unitResources]` - [Map&lt;MilitaryUnit, Long&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapMilitaryUnit-Long)

> Keep resources for purchasing specific units
> (A comma separated list of units and their amounts)

`[note]` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> Note to add to the deposit
> (A DepositType optionally with a value and a city tag)

`[customMessage]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> The message to append to the mail or dm message
> (A single line of text)

`[-m mailResults]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Send deposit urls to nations via in-game mail

`[-dm dm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Send deposit urls to nations in discord direct messages (dm)

`[-a useApi]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Deposit via the api

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /bank escrow approve
`No description provided`

**Arguments:**

`<receiver>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<deposits>` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`<escrowed>` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

**Required Permissions:**

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>RolePermission(value: { ECON_STAFF,ECON,ECON_GRANT_SELF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /bank escrow create
Queue funds to be sent (with approval) when the receiver's blockade lifts

**Arguments:**

`<receiver>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<resources>` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> Amount to send
> (A comma separated list of resources and their amounts)

`<expireAfter>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> Ignore this request if the blockade is not lifted within the timeframe
> Recommended: 5d
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-t topUp]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Send only the funds the receiver has below the amount

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>HasOffshore(value: {  })</summary><p>Must be used in a Guild with a valid Locutus managed offshore setup</p></details>

---

## /bank escrow disburse
Queue funds to be disbursed when your blockade lifts

**Arguments:**

`<receiver>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<days>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Number of days to disburse for
> (A whole number)

`<expireAfter>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>HasOffshore(value: {  })</summary><p>Must be used in a Guild with a valid Locutus managed offshore setup</p></details>

---

## /bank limits setTransferLimit
Set the withdrawal limit (per interval) of a banker

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<limit>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /bank records
Get a sheet of a nation or alliances transactions (excluding taxes)

**Arguments:**

`<nationOrAllianceOrGuild>` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> A nation or alliance name, url or id, or a guild id

`[timeframe=%epoch%]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[useTaxBase=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[useOffset=true]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-o onlyOffshoreTransfers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /bank stats inflows
`This command is public`

List the public resource imports or exports of a nation or alliance to other nations or alliances over a period of time

**Arguments:**

`<nationOrAlliances>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<cutoffMs>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-i hideInflows]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not show inflows

`[-o hideOutflows]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not show outflows


---

## /bank stats weeklyInterest
`This command is public`

Calculate weekly interest payments for a loan

**Arguments:**

`<amount>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> Principle amount
> (A decimal number)

`<pct>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> Percent weekly interest
> (A decimal number)

`<weeks>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Number of weeks to loan for
> (A whole number)


---

## /bank unlockTransfers
Unlock transfers for an alliance or guild using this guild as an offshore
Accounts are automatically locked if there is an error accessing the api, a game captcha, or if an admin of the account is banned in-game
Only locks from game bans persist across restarts

**Arguments:**

`<alliance>` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> A nation or alliance name, url or id, or a guild id

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /baseball baseBallChallengeInflow
`This command is public`

List the baseball wager inflows for a nation id

**Arguments:**

`<nationId>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[dateSince=timestamp:0]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /baseball baseballChallengeEarningsRanking
`This command is public`

Rank of nations by challenge baseball game earnings

**Arguments:**

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a byAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Group the rankings by alliance instead of nations


---

## /baseball baseballChallengeRanking
`This command is public`

Rank of nations by number of challenge baseball games

**Arguments:**

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a byAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Group the rankings by alliance instead of nations


---

## /baseball baseballEarningsRanking
`This command is public`

Rank of nations by challenge baseball game earnings

**Arguments:**

`<date>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a byAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Group the rankings by alliance instead of nations


---

## /baseball baseballRanking
`This command is public`

Rank of nations by number of challenge baseball games from a specified date

**Arguments:**

`<date>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a byAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /build add
Add a build to a category with the specified city ranges

**Arguments:**

`<category>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<ranges>` - [CityRanges](https://github.com/xdnw/locutus/wiki/Arguments#CityRanges)

> A range of city counts (inclusive)

`<build>` - [CityBuild](https://github.com/xdnw/locutus/wiki/Arguments#CityBuild)

> City build json or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /build assign
Have the bot provide a pre set build based on city count

**Arguments:**

`<category>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[nation=%user%]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[cities]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /build delete
Delete a build registered in a specific category with the provided min-cities

**Arguments:**

`<category>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<minCities>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /build get
Print the current city builds being used by a nation

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /build listall
List the currently set build categories

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /buyInfra
test command, dont use

**Arguments:**

`<upTo>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /buyLand
test command, dont use

**Arguments:**

`<upTo>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel channelMembers
List members who can see a discord channel

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,ADMIN }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel close current
Close a war room, interview or embassy discord channel

**Arguments:**

`[-f forceDelete]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,MILCOM,ECON,ECON_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel close inactive
Close inactive channels in a category

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

`<age>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> Close channels older than age
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF,INTERNAL_AFFAIRS,ECON_STAFF,ECON,MILCOM,MILCOM_NO_PINGS,FOREIGN_AFFAIRS,FOREIGN_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel count
list channels

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel create
`This command is public`

Create a channel with name in a specified category and ping the specified roles upon creation.

**Arguments:**

`<channelName>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

`[copypasta]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-i addInternalAffairsRole]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-m addMilcom]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f addForeignAffairs]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e addEcon]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p pingRoles]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a pingAuthor]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /channel delete current
Delete a discord channel

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel delete inaccessible
`No description provided`

**Arguments:**

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel delete inactive
Purge a category's channels older than the time specified

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel memberChannels
List discord channels a member has access to

**Arguments:**

`<member>` - [Member](https://github.com/xdnw/locutus/wiki/Arguments#Member)

> A discord user mention, or if a nation name, id or url if they are registered

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,ADMIN }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel members
List all guild channels and what members have access to each

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel move Down
Move a discord channel down 1 position

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel move Up
Move a discord channel up 1 position

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel open
Move an interview channel from the `interview-archive` category

**Arguments:**

`[category]` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel permissions
Modify the permissions for a list of nations in a channel.

**Arguments:**

`<channel>` - [TextChannel](https://github.com/xdnw/locutus/wiki/Arguments#TextChannel)

> A discord guild channel name or mention

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<permission>` - [Permission](https://github.com/xdnw/locutus/wiki/Arguments#Permission)

> A discord role permission

`[-n negate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Negate the permission

`[-r removeOthers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Remove the permission from all other users

`[-l listChanges]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Log the changes to user permissions that are made

`[-p pingAddedUsers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel setCategory
Set the category for a discord channel

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /city cost
`This command is public`

Calculate the costs of purchasing cities (from current to max)

**Arguments:**

`<currentCity>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<maxCity>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[manifestDestiny=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[urbanPlanning=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[advancedUrbanPlanning=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[metropolitanPlanning=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[governmentSupportAgency=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /city optimalBuild
`This command is public`

Generate an optimal build json for a city

**Arguments:**

`<build>` - [CityBuild](https://github.com/xdnw/locutus/wiki/Arguments#CityBuild)

> A city url or build json to optimize
> (City build json or url)

`[days]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Set the days the build is expected to last before replacement (or destruction)
> (A whole number)

`[-x buildMMR]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> Set the MMR (military building counts) of the city to optimize
> (A single line of text)

`[-a age]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Set the age of the city to optimize
> (A whole number)

`[-i infra]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Set the infrastructure level of buildings in the city to optimize
> (A whole number)

`[-b baseReducedInfra]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Set the damaged infrastructure level of the city to optimize
> (A whole number)

`[-l land]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Set the land level of the city to optimize
> (A whole number)

`[-d diseaseCap]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Set the maximum disease allowed
> (A decimal number)

`[-c crimeCap]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Set the maximum crime allowed
> (A decimal number)

`[-p minPopulation]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Set the minimum population allowed
> (A decimal number)

`[-r radiation]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Set the radiation level
> (A decimal number)

`[-t taxRate]` - [TaxRate](https://github.com/xdnw/locutus/wiki/Arguments#TaxRate)

> Maximize untaxed revenue for a tax rate
> (A tax rate in the form of `money/rss`)

`[-u useRawsForManu]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Require the city to produce all raw resources it uses for manufacturing

`[-w writePlaintext]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Return a result on discord in plain text

`[-n nationalProjects]` - [Set&lt;Project&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetProject)

> Set the projects a city has access to
> (A comma separated list of alliance projects)

`[-m moneyPositive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Require the city build to be cash positive

`[-g geographicContinent]` - [Continent](https://github.com/xdnw/locutus/wiki/Arguments#Continent)

> Set the continent the city is in
> (Continent name)


---

## /city revenue
`This command is public`

Get the revenue of a city or build json

**Arguments:**

`<city>` - [CityBuild](https://github.com/xdnw/locutus/wiki/Arguments#CityBuild)

> The city url or build json
> (City build json or url)

`[nation=%user%]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation to calculate the revenue for
> i.e. Projects, radiation, continent
> (nation id, name or url)

`[-b excludeNationBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Exclude the new nation bonus


---

## /coalition add
Add alliances to an existing coalition
Note: Use `$coalition create` to use a nonstandard coalition

**Arguments:**

`<alliances>` - [Set&lt;NationOrAllianceOrGuild&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAllianceOrGuild)

> A comma separated list of nations, alliances and guild ids

`<coalitionName>` - [String\[GuildCoalition\]](https://github.com/xdnw/locutus/wiki/Arguments#StringGuildCoalition)

> A name for a default or custom Locutus coalition

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition create
Create a new coalition with the provided alliances

**Arguments:**

`<alliances>` - [Set&lt;NationOrAllianceOrGuild&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAllianceOrGuild)

> A comma separated list of nations, alliances and guild ids

`<coalitionName>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { FOREIGN_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition delete
Delete an entire coalition

**Arguments:**

`<coalitionName>` - [String\[GuildCoalition\]](https://github.com/xdnw/locutus/wiki/Arguments#StringGuildCoalition)

> A name for a default or custom Locutus coalition

**Required Permissions:**

<details><summary>RolePermission(value: { FOREIGN_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition generate
Generate a named coalition by the treaty web of an alliance

**Arguments:**

`<coalition>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<rootAlliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[topX=80]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Include only the top alliances
> (A whole number)

**Required Permissions:**

<details><summary>RolePermission(value: { FOREIGN_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition list
List the bot coalitions

**Arguments:**

`[filter]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> Only list alliances or guilds containing this filter
> (A single line of text)

`[-i listIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List the alliance and guild ids instead of names

`[-d ignoreDeleted]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ignore deleted alliances

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition remove
Remove alliances to a coalition
Note: Use `$coalition delete` to delete an entire coalition

**Arguments:**

`<alliances>` - [Set&lt;NationOrAllianceOrGuild&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAllianceOrGuild)

> A comma separated list of nations, alliances and guild ids

`<coalitionName>` - [String\[GuildCoalition\]](https://github.com/xdnw/locutus/wiki/Arguments#StringGuildCoalition)

> A name for a default or custom Locutus coalition

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /color revenue
`This command is public`

List the color blocs

**Arguments:**

`[forceAqua]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceBlack]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceBlue]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceBrown]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceGreen]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceLime]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceMaroon]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceOlive]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceOrange]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forcePink]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forcePurple]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceRed]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceWhite]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceYellow]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceGrayOrBeige]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters


---

## /continent info
`This command is public`

List resources available and radiation level in each continent

`This command has no arguments`


---

## /continent radiation
`This command is public`

List the radiation in each continent

`This command has no arguments`


---

## /copyPasta
Save or paste a stored message

**Arguments:**

`[key]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> What to name the saved message
> (A single line of text)

`[message]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[requiredRolesAny]` - [Set&lt;Role&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetRole)

> Require roles to paste the message
> (A comma separated list of discord role names or mentions)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /credentials addApiKey
`This command is public`

Set your api and bot key for the bot
Your API key can be found on the account page: <https://politicsandwar.com/account/>
See: <https://forms.gle/KbszjAfPVVz3DX9A7> and DM <@258298021266063360> to get a bot key

**Arguments:**

`<apiKey>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[verifiedBotKey]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text


---

## /credentials login
Login to allow the bot to run scripts through your account
(Avoid using this if possible)

**Arguments:**

`<username>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> Your username (i.e. email) for Politics And War
> (A single line of text)

`<password>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RankPermission(value: OFFICER)</summary><p>Must be registered to a nation with an in-game rank equal to or above the provided rank<br>Default: MEMBER</p></details>

---

## /credentials logout
`This command is public`

Remove your login details from the bot

`This command has no arguments`


---

## /deposits add
Add or subtract from a nation, alliance, guild or tax bracket's account balance
note: Mutated alliance deposits are only valid if your server is a bank/offshore
Use `#expire=30d` to have the amount expire after X days

**Arguments:**

`<accounts>` - [Set&lt;NationOrAllianceOrGuildOrTaxid&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAllianceOrGuildOrTaxid)

> A comma separated list of nations, alliances, guild ids and tax ids or urls

`<amount>` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`<note>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits addSheet
Add account balance using a google sheet of nation's and resource amounts
The google sheet must have a column for nation (name, id or url) and a column named for each in-game resource

**Arguments:**

`<sheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`<note>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> The transaction note to use
> (A single line of text)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n negative]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Subtract the amounts instead of add

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits check
Calculate a nations deposits/loans/taxes

**Arguments:**

`<nationOrAllianceOrGuild>` - [NationOrAllianceOrGuildOrTaxid](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuildOrTaxid)

> Account to check holdings for
> (A nation or alliance name, url or id, or a guild id, or a tax id or url)

`[-o offshores]` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> The alliances to check transfers from
> Otherwise the guild configured ones will be used
> (A comma separated list of alliances)

`[-c timeCutoff]` - [Long](https://github.com/xdnw/locutus/wiki/Arguments#Long)

> Only include transfers after this time
> (A whole number)

`[-b includeBaseTaxes]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include all taxes in account balance

`[-o ignoreInternalOffsets]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do NOT include manual offsets in account balance

`[-t showTaxesSeparately]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

> Show separate sections for taxes and deposits

`[-d replyInDMs]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e includeExpired]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include expired transfers

`[-e includeIgnored]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include transfers marked as ignore

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits convertNegative
Adjust nation's holdings by converting negative resource values of a specific note to a different resource or money

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[negativeResources=manu,raws,food]` - [List&lt;ResourceType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`[convertTo=money]` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[-g includeGrants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t depositType]` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> Convert transfers of this note category
> (A DepositType optionally with a value and a city tag)

`[-f conversionFactor]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> What factor to multiple the converted resources by
> e.g. Use a value below 1.0 to incur a fee
> (A decimal number)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-n note]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> The transfer note to use for the adjustment
> (A single line of text)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits interest
Add or subtract interest to a nation's balance based on their current balance

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<interestPositivePercent>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A percent (out of 100) to apply to POSITIVE resources counts in their account balance
> (A decimal number)

`<interestNegativePercent>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A percent (out of 100) to apply to NEGATIVE resources counts in their account balance
> (A decimal number)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits reset
Resets a nations deposits to net zero (of the specific note categories)

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-g ignoreGrants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do NOT reset grants

`[-l ignoreLoans]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do NOT reset loans

`[-t ignoreTaxes]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do NOT reset taxes

`[-d ignoreBankDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do NOT reset deposits

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits sheet
Get a sheet with member nations and their deposits
Each nation's safekeep should match the total balance given by deposits commandAdd `-b` to 
Add `-o` to not include any manual deposit offsets
Add `-d` to not include deposits
Add `-t` to not include taxes
Add `-l` to not include loans
Add `-g` to not include grants`
Add `-p` to include past depositors
Add `-f` to force an update

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[offshores]` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> The alliances to track transfers from
> (A comma separated list of alliances)

`[-b ignoreTaxBase]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> use 0/0 as the tax base

`[-o ignoreOffsets]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do NOT include any manual deposit offesets

`[-t noTaxes]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do NOT include taxes

`[-l noLoans]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do NOT include loans

`[-g noGrants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do NOT include grants

`[-d noDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do NOT include deposits

`[-p includePastDepositors]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include past depositors

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits shift
Bulk shift resources in a nations holdings to another note category

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<from>` - [DepositType](https://github.com/xdnw/locutus/wiki/Arguments#DepositType)

> The note to change FROM
> (A note to use for a bank transfer)

`<to>` - [DepositType](https://github.com/xdnw/locutus/wiki/Arguments#DepositType)

> The new note to use
> (A note to use for a bank transfer)

`[timediff]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> Only transfers after this timeframe
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embassy
`This command is public`

Create an embassy channel in the embassy category

**Arguments:**

`[nation=%user%]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation to create an embassy for
> (nation id, name or url)


---

## /embed commands
Generate a card which runs a command when users react to it.
Put commands inside "quotes".
Prefix a command with a #channel e.g. `"#channel $embedcommand"` to have the command output go there

Prefix the command with:`~$command` to remove the user's reaction upon use and keep the card
`_$command` to remove ALL reactions upon use and keep the card
`.$command` to keep the card upon use

Example:
`$embed 'Some Title' 'My First Embed' '~$fun say Hello {nation}' '$fun say "Goodbye {nation}"'`

**Arguments:**

`<title>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<body>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<commands>` - [List&lt;String&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> Multiple words or text separated by spaces

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed info
Get info about a bot embed

**Arguments:**

`<message>` - [Message](https://github.com/xdnw/locutus/wiki/Arguments#Message)

> A discord message url

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed template ally_enemy_sheets
Generates sheets for a coalition war:- All enemies
- Priority enemies
- All allies
- Underutilized allies

**Arguments:**

`[outputChannel]` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

`[allEnemiesSheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[priorityEnemiesSheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[allAlliesSheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[underutilizedAlliesSheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed template guerilla
High infra targets where you are losing
To find contestable range, see: strengthTierGraph

**Arguments:**

`[outputChannel]` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed template raid
Raid finder discord embed template

**Arguments:**

`[outputChannel]` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed template spy_enemy
Enemy espionage finder discord embed template

**Arguments:**

`[coalition]` - [String\[GuildCoalition\]](https://github.com/xdnw/locutus/wiki/Arguments#StringGuildCoalition)

> A name for a default or custom Locutus coalition

`[outputChannel]` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed template spy_sheets
`This command is public`

Discord embed for sheet to update ally and enemy spy counts, generate and send spy blitz targets

**Arguments:**

`[allies=spyops]` - [String\[GuildCoalition\]](https://github.com/xdnw/locutus/wiki/Arguments#StringGuildCoalition)

> A name for a default or custom Locutus coalition

`[outputChannel]` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

`[spySheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url


---

## /embed template unblockade_requests
Blockader Target & Requests discord embed template

**Arguments:**

`[outputChannel]` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed template war_contested_range
Enemy war targets where a score range is not contestable
To find contestable range, see: strengthTierGraph

**Arguments:**

`<greaterOrLess>` - [Operation](https://github.com/xdnw/locutus/wiki/Arguments#Operation)

> If the cutoff is greater or less than the score
> (Math comparison operation)

`<score>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> The score at which the conflict is not contestable
> (A decimal number)

`[outputChannel]` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

`[-d resultsInDm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed template war_winning
Enemy war targets when you are winning
Prioritizes down declares
To find contestable range, see: strengthTierGraph

**Arguments:**

`[outputChannel]` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

`[-d resultsInDm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed update
Update a bot embed

**Arguments:**

`[-r requiredRole]` - [Roles](https://github.com/xdnw/locutus/wiki/Arguments#Roles)

> A discord role name, mention or id

`[-c color]` - [Color](https://github.com/xdnw/locutus/wiki/Arguments#Color)

> A color name or hex code

`[-t title]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-d desc]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /fun borg
`This command is public`

We are the borg

**Arguments:**

`[msg]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text


---

## /fun borgmas
`This command is public`

Making a list, checking it twice; Gonna find out whos naughty or nice. St Borgolas is coming to town

`This command has no arguments`


---

## /fun joke
`This command is public`

Get a random joke from the joke file

`This command has no arguments`


---

## /fun say
`This command is public`

Have the bot say the provided message, with placeholders replaced.

**Arguments:**

`<msg>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text


---

## /fun stealborgscity
`This command is public`

Steal one of borgs cities

`This command has no arguments`


---

## /help find_command
`This command is public`

`No description provided`

**Arguments:**

`<query>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[num_results=5]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /help find_setting
`This command is public`

`No description provided`

**Arguments:**

`<query>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[num_results=5]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /infra cost
`This command is public`

Calculate the costs of purchasing infra (from current to max)

**Arguments:**

`<currentInfra>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<maxInfra>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[urbanization=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[center_for_civil_engineering=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[advanced_engineering_corps=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[government_support_agency=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c cities=1]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /interview adRanking
Ranking of nations by how many advertisements they have registered (WIP)

**Arguments:**

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview create
`This command is public`

Create an interview channel

**Arguments:**

`[user=%user%]` - [User](https://github.com/xdnw/locutus/wiki/Arguments#User)

> A discord user mention, or if a nation name, id or url if they are registered


---

## /interview iacat
Set the discord category for an interview channel

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview iachannels
List the interview channels, by category + activity

**Arguments:**

`<filter>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[time=1d]` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> Highlight channels inactive for longer than the time specified
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview incentiveRanking
Ranking of nations by how many incentives they have received
Settings: `REWARD_MENTOR` and `REWARD_REFERRAL`

**Arguments:**

`<timestamp>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview interviewMessage
Send a message to the interview channels of the nations specified

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<message>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-p pingMentee]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview listMentors
List mentors and their respective mentees

**Arguments:**

`[mentors=*]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[mentees=*]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[timediff=2w]` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> Activity requirements for mentors
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-a includeAudit]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include an audit summary with the list

`[-u ignoreUnallocatedMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do NOT list members without a mentor

`[-i listIdleMentors]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List mentors without any active mentees

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview mentee
Assign yourself as someone's mentor

**Arguments:**

`<mentee>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview mentor
Assign a mentor to a mentee

**Arguments:**

`<mentor>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<mentee>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview mymentees
List mentors and their respective mentees

**Arguments:**

`[mentees=*]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[timediff=2w]` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> Activity requirements for mentors
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview recruitmentRankings
`This command is public`

Rank alliances by their new members over a timeframe

**Arguments:**

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[topX=80]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Top X alliances to show in the ranking
> (A whole number)

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /interview setReferrer
Set yourself as the referrer for a user

**Arguments:**

`<user>` - [User](https://github.com/xdnw/locutus/wiki/Arguments#User)

> A discord user mention, or if a nation name, id or url if they are registered

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF,INTERVIEWER,MENTOR,RECRUITER }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview sortInterviews
Sort the interview channels to an audit category
An appropriate discord category must exist in the form: `interview-CATEGORY`
Allowed categories: `INACTIVE,ENTRY,RAIDS,BANK,SPIES,BUILD,COUNTERS,TEST,ARCHIVE`

**Arguments:**

`[sortCategorized=true]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Sort channels already in a category

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview syncInterviews
Force an update of all interview channels and print the results

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview unassignMentee
Unassign a mentee from all mentors

**Arguments:**

`<mentee>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /invite
`This command is public`

Return the discord invite link for the bot

`This command has no arguments`


---

## /land cost
`This command is public`

Calculate the costs of purchasing land (from current to max)

**Arguments:**

`<currentLand>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<maxLand>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[rapidExpansion=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[arable_land_agency=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[advanced_engineering_corps=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[government_support_agency=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c cities=1]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /loadAttacks
`No description provided`

**Arguments:**

`[-n naval]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[nations]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-m allowMunitions]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-g allowGas]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p attackAtPeace]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r rebuy]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /mail command
Bulk send the result of a bot command to a list of nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Nations to mail command results to
> (A comma separated list of nations, alliances and filters)

`<subject>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<command>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> The locutus command to run
> (A single line of text)

`<body>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> Message to send along with the command result
> (A single line of text)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /mail recruit
Test your alliance recruitment message by sending it to the bot creator's nation

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /mail reply
Reply to an in-game mail message

**Arguments:**

`<receiver>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation you are replying to
> (nation id, name or url)

`<url>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> The url of the mail
> (A single line of text)

`<message>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-s sender]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The account to reply with
> Must be the same account that received the mail
> (nation id, name or url)

**Required Permissions:**

<details><summary>RolePermission(value: { MAIL })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /mail send
`This command is public`

Send in-game mail to a list of nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<subject>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<message>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-f confirm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l sendFromGuildAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Send from the api key registered to the guild

`[-a apiKey]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> The api key to use to send the mail
> (A single line of text)


---

## /mail sheet
Bulk send in-game mail from a google sheet
Columns: nation, subject, body

**Arguments:**

`<sheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-f confirm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>HasApi()</summary><p>Must be used in a guild with a valid API_KEY configured</p></details>
<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /mail targets
Send spy or war blitz sheets to individual nations

**Arguments:**

`[blitzSheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> Url of the war blitz sheet to send
> (A google spreadsheet id or url)

`[spySheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> Url of the spy sheet to send
> (A google spreadsheet id or url)

`[allowedNations=*]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> What nations to send to
> (A comma separated list of nations, alliances and filters)

`[header=]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> Text to prepend to the target instructions being sent
> (A single line of text)

`[-l sendFromGuildAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Send from the api key registered to the guild

`[-a apiKey]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> The api key to use to send the mail
> (A single line of text)

`[-b hideDefaultBlurb]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Hide the default blurb from the message

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d dm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Send instructions as direct message on discord

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /me
`This command is public`

Get info about your own nation

`This command has no arguments`


---

## /nation TurnTimer
`This command is public`

Check how many turns are left in the city/project timer

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation beigeTurns
`This command is public`

Return number of turns a nation has left of beige color bloc

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation canIBeige
List your wars you are allowed to beige
As set by this guild's configured beige policy: `ALLOWED_BEIGE_REASONS`

**Arguments:**

`[nation]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation which is beiging
> Defaults to your own nation
> (nation id, name or url)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation departures
`This command is public`

List the alliance rank changes of a nation or alliance members

**Arguments:**

`<nationOrAlliance>` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`[time]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[filter]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> Only include these nations
> (A comma separated list of nations, alliances and filters)

`[-a ignoreInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ignore inactive nations (7 days)

`[-v ignoreVM]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ignore nations in vacation mode

`[-m ignoreMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ignore nations currently a member of an alliance

`[-i listIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Attach a list of all nation ids found


---

## /nation list inactive
`This command is public`

Get the top inactive players

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[days=7]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Required days inactive
> (A whole number)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-v includeVacationMode]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p page]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /nation list multi
`This command is public`

Check if a nation shares networks with others
Notes:
- Sharing networks does not mean they are the same person (mobile networks, schools, public wifi, vpns, dynamic ips
- A network not shared 'concurrently' or within a short timeframe may be a false positive
- Having many networks, but only a few shared may be a sign of a VPN being used (there are legitimate reasons for using a VPN)
- It is against game rules to use evidence to threaten or coerce others
See: https://politicsandwar.com/rules/

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation list rebuy
`This command is public`

Estimate a nation's rebuy time based on unit purchase history

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation loot
Get nation or bank loot history
Shows how much you will receive if you defeat a nation

**Arguments:**

`<nationOrAlliance>` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`[nationScore]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Score of the defeated nation
> i.e. For determining bank loot percent
> (A decimal number)

`[-p pirate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Loot with pirate war policy
> Else: Uses your war policy

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation moneyTrades
`This command is public`

View an accumulation of all the net money trades a nation made, grouped by nation
Money trades are selling resources for close to $0 or buying for very large money amounts

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a addBalance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Return a deposits add command for each grouping


---

## /nation report create
`This command is public`

Report a nation to the bot

**Arguments:**

`<type>` - [ReportType](https://github.com/xdnw/locutus/wiki/Arguments#ReportType)

`<target>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> Nation to report
> (nation id, name or url)

`<message>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> Description of report
> (A single line of text)

`[-i imageEvidenceUrl]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> Image evidence of report
> (A single line of text)

`[-u user]` - [User](https://github.com/xdnw/locutus/wiki/Arguments#User)

> User to report
> (A discord user mention, or if a nation name, id or url if they are registered)

`[-f forumPost]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> Link to relevant forum post
> (A single line of text)

`[-m newsReport]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> Link to relevant news post
> (A single line of text)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url


---

## /nation report list
`This command is public`

List the user reports made to the bot for a nation or user

**Arguments:**

`[-n nation]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-u user]` - [User](https://github.com/xdnw/locutus/wiki/Arguments#User)

> A discord user mention, or if a nation name, id or url if they are registered


---

## /nation reroll
`This command is public`

Check if a nation is a reroll and print their reroll date

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation revenue
`This command is public`

Get the revenue of nations or alliances

**Arguments:**

`<nations>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-t includeUntaxable]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include the revenue of nations unable to be taxed

`[-b excludeNationBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Exclude the new nation bonus


---

## /nation revenueSheet
Get a sheet of members and their revenue (compared to optimal city builds)

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON_STAFF,ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /nation score
`This command is public`

Calculate the score of various things. Each argument is option, and can go in any order

**Arguments:**

`[nation]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-c cities]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-s soldiers]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-t tanks]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-a aircraft]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-b boats]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-m missiles]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-n nukes]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-p projects]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-i avg_infra]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-I infraTotal]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-b builtMMR]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text


---

## /nation set loot
`No description provided`

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<resources>` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[type=ESPIONAGE]` - [NationLootType](https://github.com/xdnw/locutus/wiki/Arguments#NationLootType)

> The reason for a nation's loot being known

`[fraction=1]` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation set rank
Set the in-game position of a player in the alliance.

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<position>` - [DBAlliancePosition](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliancePosition)

> An in-game position

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d doNotUpdateDiscord]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do NOT add/remove the corresponding locutus role

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /nation set taxbracket
List or set your tax bracket.
Notes:
- Internal tax rate affects what portion of taxes are not included in `$deposits check` (typically used when 100/100 taxes)
- Set the alliance internal tax rate with: `$settings key:TAX_BASE` (retroactive)
- This command is not retroactive and overrides the alliance internal taxrate

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[bracket]` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> A tax id or url

`[internalTaxRate]` - [TaxRate](https://github.com/xdnw/locutus/wiki/Arguments#TaxRate)

> A tax rate in the form of `money/rss`

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /nation set taxbracketAuto
Bulk set nation tax brackets as configured in the guild setting: `REQUIRED_TAX_BRACKET`

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The nations to set tax brackets for
> If not specified, all nations in the alliance will be used
> (A comma separated list of nations, alliances and filters)

`[-p ping]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ping users if their brackets are modified

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { ECON_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation set taxinternal
Set nation's internal taxrate
See also: `$nation set taxbracket` and `$settings key:TAX_BASE`

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<taxRate>` - [TaxRate](https://github.com/xdnw/locutus/wiki/Arguments#TaxRate)

> A tax rate in the form of `money/rss`

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation set taxinternalAuto
Bulk set nation internal taxrates as configured in the guild setting: `REQUIRED_INTERNAL_TAXRATE`

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The nations to set internal taxrates for
> If not specified, all nations in the alliance will be used
> (A comma separated list of nations, alliances and filters)

`[-p ping]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ping users if their rates are modified

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { ECON_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation sheet NationSheet
A sheet of nations stats with customizable columns
See <https://github.com/xdnw/locutus/wiki/Nation-Filters> for a list of placeholders

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<columns>` - [List&lt;String&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> A space separated list of columns to use in the sheet
> Can include NationAttribute as placeholders in columns
> All NationAttribute placeholders must be surrounded by {} e.g. {nation}
> (Multiple words or text separated by spaces)

`[-e updateSpies]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM,ECON,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation slots
`This command is public`

Check how many projects slots a nation has

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation spies
Calculate spies for a nation.
Nation argument can be nation name, id, link, or discord tag
If `spies-used` is provided, it will cap the odds at using that number of spies
`safety` defaults to what has the best net. Options: quick, normal, covert

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[spiesUsed=60]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Show odds for this spy count
> (A whole number)

`[requiredSafety]` - [Safety](https://github.com/xdnw/locutus/wiki/Arguments#Safety)

> Show odds for at least this safety level
> (Spy safety level)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation stats inflows
`This command is public`

List the public resource imports or exports of a nation or alliance to other nations or alliances over a period of time

**Arguments:**

`<nationOrAlliances>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<cutoffMs>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-i hideInflows]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not show inflows

`[-o hideOutflows]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not show outflows


---

## /nation stats nationRanking
`This command is public`

Rank nations by an attribute

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<attribute>` - [NationAttributeDouble](https://github.com/xdnw/locutus/wiki/Arguments#NationAttributeDouble)

> A numeric nation attribute. See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>

`[-a groupByAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r reverseOrder]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Total value instead of average per nation


---

## /nation stats warStatusRankingByNation
`This command is public`

Generate ranking of war status by Nation

**Arguments:**

`<attackers>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<defenders>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /nation stockpile
View the resources in a nation or alliance

**Arguments:**

`<nationOrAlliance>` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /nation unitHistory
`This command is public`

Get the military unit count history (dates/times) for a nation

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<unit>` - [MilitaryUnit](https://github.com/xdnw/locutus/wiki/Arguments#MilitaryUnit)

> Military unit name

`[-p page]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number


---

## /nation wars
`This command is public`

Show war info for a nation

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation who
`This command is public`

Get detailed information about a nation
Nation argument can be nation name, id, link, or discord tag
e.g. `$who @borg`

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The nations to get info about
> (A comma separated list of nations, alliances and filters)

`[sortBy]` - [NationPlaceholder](https://github.com/xdnw/locutus/wiki/Arguments#NationPlaceholder)

> Sort any listed nations by this attribute
> (See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>)

`[-l list]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List the nations instead of just providing a summary

`[-a listAlliances]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List the alliances of the provided nation

`[-r listRawUserIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List the discord user ids of each nation

`[-m listMentions]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List the discord user mentions of each nation

`[-i listInfo]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List paginated info of each nation

`[-c listChannels]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List all interview channels of each nation

`[-p page]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number


---

## /offshore add
Set the bot managed offshore for this guild
The alliance must use a guild with locutus settings `ALLIANCE_ID` and `API_KEY` set, and the coalitions `offshore` and `offshoring` set to include the offshore alliance

**Arguments:**

`<offshoreAlliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /offshore compareStockpile
Compare the stockpile in the offshore alliance in-game bank to the total account balances of all offshoring alliances/guilds

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /offshore find
Return potential offshores for a list of enemy alliances
If allies are specified, only offshores that are not allied with any of the allies will be returned

**Arguments:**

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<enemiesList>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`[alliesList]` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

**Required Permissions:**

<details><summary>RolePermission(value: { ECON,MILCOM }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /offshore findForCoalition
Find potential offshores used by an alliance

**Arguments:**

`<alliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[cutoffMs]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /offshore listAllInOrbis
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /offshore markAsOffshore
`This command is public`

Mark an alliance as the offshore of another

**Arguments:**

`<offshore>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`<parent>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url


---

## /offshore send
Send the funds in the alliance bank to an alliance added to the `offshore` coalition in the bot
Optionally specify warchest and offshoring account

**Arguments:**

`[to]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> Offshore alliance to send funds to
> (An alliance name id or url)

`[warchest={}]` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> The amount of resources to keep in the bank
> (A comma separated list of resources and their amounts)

`[account]` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> The account to offshore with (defaults to the sender alliance)
> (A nation or alliance name, url or id, or a guild id)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER,ECON,ECON_STAFF }, any: true, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>HasOffshore(value: {  })</summary><p>Must be used in a Guild with a valid Locutus managed offshore setup</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /offshore unlockTransfers
Unlock transfers for an alliance or guild using this guild as an offshore
Accounts are automatically locked if there is an error accessing the api, a game captcha, or if an admin of the account is banned in-game
Only locks from game bans persist across restarts

**Arguments:**

`<alliance>` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> A nation or alliance name, url or id, or a guild id

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /project cost
`This command is public`

Shows the cost of a project

**Arguments:**

`<projects>` - [Set&lt;Project&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetProject)

> A comma separated list of alliance projects

`[technologicalAdvancement=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[governmentSupportAgency=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /project costsheet
`This command is public`

Generate csv file of project costs

`This command has no arguments`


---

## /project sheet
Sheet of projects each nation has

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /project slots
`This command is public`

Check how many projects slots a nation has

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /register
`This command is public`

Register your discord user with your Politics And War nation.

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /role add
`This command is public`

Add discord role to a user
See: `$self list`

**Arguments:**

`<member>` - [Member](https://github.com/xdnw/locutus/wiki/Arguments#Member)

> A discord user mention, or if a nation name, id or url if they are registered

`<addRole>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention


---

## /role addRoleToAllMembers
Add a discord role to all users in a server

**Arguments:**

`<role>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role autoassign
Auto rank users on discord

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role autorole
`This command is public`

Auto rank users on discord

**Arguments:**

`<member>` - [Member](https://github.com/xdnw/locutus/wiki/Arguments#Member)

> A discord user mention, or if a nation name, id or url if they are registered


---

## /role clearAllianceRoles
Clear the bot managed roles on discord

**Arguments:**

`<type>` - [ClearRolesEnum](https://github.com/xdnw/locutus/wiki/Arguments#ClearRolesEnum)

> What role types do you want to remove
> (Types of users to clear roles of)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role clearNicks
Clear all nicknames on discord

**Arguments:**

`[undo]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Undo the last recent use of this command

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role hasRole
Lists the shared servers where a user has a role.

**Arguments:**

`<user>` - [User](https://github.com/xdnw/locutus/wiki/Arguments#User)

> A discord user mention, or if a nation name, id or url if they are registered

`<role>` - [Roles](https://github.com/xdnw/locutus/wiki/Arguments#Roles)

> A discord role name, mention or id

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role optOut
`This command is public`

Opt out of war room relays and ia channel logging

**Arguments:**

`[optOut=true]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /role remove
Remove a role to a user
See: `$self list`

**Arguments:**

`<member>` - [Member](https://github.com/xdnw/locutus/wiki/Arguments#Member)

> A discord user mention, or if a nation name, id or url if they are registered

`<addRole>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF,INTERNAL_AFFAIRS,ECON_STAFF,ECON,MILCOM,MILCOM_NO_PINGS,FOREIGN_AFFAIRS,FOREIGN_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role removeAssignableRole
Remove a role from adding/removing specified roles
(having manage roles perm on discord overrides this)

**Arguments:**

`<requireRole>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention

`<assignableRoles>` - [Set&lt;Role&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetRole)

> A comma separated list of discord role names or mentions

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role setAlias
Set the discord roles the bot uses for command permissions

**Arguments:**

`[locutusRole]` - [Roles](https://github.com/xdnw/locutus/wiki/Arguments#Roles)

> A discord role name, mention or id

`[discordRole]` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention

`[alliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> If the role mapping is only for a specific alliance (WIP)
> (An alliance name id or url)

`[-r removeRole]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Remove the existing mapping instead of setting it

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role unregister
Remove a discord role the bot uses for command permissions

**Arguments:**

`<locutusRole>` - [Roles](https://github.com/xdnw/locutus/wiki/Arguments#Roles)

> A discord role name, mention or id

`[alliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> Only remove a role mapping for this alliance
> (An alliance name id or url)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /safekeep
`No description provided`

**Arguments:**

`[warchest=]` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /self create
Allow a role to add/remove roles from users

**Arguments:**

`<requireRole>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> Require this role in order to use the specified self roles
> (A discord role name or mention)

`<assignableRoles>` - [Set&lt;Role&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetRole)

> A comma separated list of discord role names or mentions

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /self list
`This command is public`

List the self roles that you can assign yourself via the bot

`This command has no arguments`


---

## /self mask
Add or remove a role from a set of members on discord

**Arguments:**

`<members>` - [Set&lt;Member&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetMember)

> A comma separated list of discord user mentions, or if a nation name, id or url if they are registered

`<role>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention

`<value>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r toggleMaskFromOthers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If the role should be added or removed from all other members
> If `value` is true, the role will be removed, else added

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings delete
Configure alliance or guild settings

**Arguments:**

`[key]` - [GuildSetting](https://github.com/xdnw/locutus/wiki/Arguments#GuildSetting)

> Locutus guild settings

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN,INTERNAL_AFFAIRS,ECON,MILCOM,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings info
Configure any alliance or guild settings

**Arguments:**

`[key]` - [GuildSetting](https://github.com/xdnw/locutus/wiki/Arguments#GuildSetting)

> The setting to change or view
> (Locutus guild settings)

`[value]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> The value to set the setting to
> (A single line of text)

`[-a listAll]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN,INTERNAL_AFFAIRS,ECON,MILCOM,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings sheets
Configure alliance or guild settings

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN,INTERNAL_AFFAIRS,ECON,MILCOM,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_audit DISABLED_MEMBER_AUDITS
A comma separated list of audit types to ignore: { GRAY,HIGH_INFRA,RAIDING_W_TANKS,UNPROFITABLE_FARMS,UNEVEN_INFRA,WIND_POWER,WAR_TYPE_NOT_RAID,WAR_POLICY,INACTIVE }

**Arguments:**

`<audits>` - [Set&lt;AutoAuditType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetAutoAuditType)

> A comma separated list of auto audit types

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_audit MEMBER_AUDIT_ALERTS
The #channel to ping members about audits

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_audit MEMBER_LEAVE_ALERT_CHANNEL
The channel to receive alerts when a member leaves

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_audit MEMBER_REBUY_INFRA_ALERT
The channel to receive alerts when a member buys infra

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_audit REQUIRED_MMR
A list of filters to required MMR.
In the form:
```
#cities<10:505X
#cities>=10:0250
```
All nation filters are supported

**Arguments:**

`<mmrMap>` - [Map&lt;NationFilter, MMRMatcher&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapNationFilter-MMRMatcher)

> A map of nation filters to MMR
> Use X for any military building
> All nation filters are supported (e.g. roles)
> Priority is first to last (so put defaults at the bottom)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_audit WARCHEST_PER_CITY
Amount of warchest to recommend per city in form `{steel=1234,aluminum=5678,gasoline=69,munitions=420}`

**Arguments:**

`<amount>` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_audit addRequiredMMR
A list of filters to required MMR.
In the form:
```
#cities<10:505X
#cities>=10:0250
```
All nation filters are supported

**Arguments:**

`<filter>` - [NationFilter](https://github.com/xdnw/locutus/wiki/Arguments#NationFilter)

> A comma separated list of filters (can include nations and alliances)

`<mmr>` - [MMRMatcher](https://github.com/xdnw/locutus/wiki/Arguments#MMRMatcher)

> An string matching for a nation's military buildings (MMR)
> In the form `505X` where `X` is any military building

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_access BANKER_WITHDRAW_LIMIT
The daily withdraw limit (from the offshore) of non admins

**Arguments:**

`<amount>` - [long](https://github.com/xdnw/locutus/wiki/Arguments#long)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_access BANKER_WITHDRAW_LIMIT_INTERVAL
The time period the withdraw limit applies to (defaults to 1 day)

**Arguments:**

`<timediff>` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_access MEMBER_CAN_OFFSHORE
Whether members can use </offshore send:1015173915330482228> (true/false)

**Arguments:**

`<value>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_access MEMBER_CAN_WITHDRAW
Whether members can use </transfer resources:1015173915091402853> or !grant` to access their own funds (true/false)

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_access MEMBER_CAN_WITHDRAW_WARTIME
Whether members can withdraw during wartime (true/false)

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_access PUBLIC_OFFSHORING
Public offshores allow other alliances to see and register to use this alliance as an offshore without approval

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_access RESOURCE_CONVERSION
If the alliance can convert resources to cash.
This is done virtually in </deposits check:1015173915330482227>Resources are converted using market average
Use `#cash` as the note when depositing or transferring funds

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_access WITHDRAW_IGNORES_GRANTS
Whether members's withdraw limit ignores their grants (true/false)

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_access addResourceChannel
The #channel for users to request resources in.
For multiple alliances, use the form:
```
#defaultChannel
alliance1:#channel
```


**Arguments:**

`[alliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_access removeResourceChannel
The #channel for users to request resources in.
For multiple alliances, use the form:
```
#defaultChannel
alliance1:#channel
```


`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_info ADDBALANCE_ALERT_CHANNEL
The #channel to receive alerts when balance is added

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_info BANK_ALERT_CHANNEL
The #channel to receive alerts e.g. for custom `!BankAlerts`

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_info DEPOSIT_ALERT_CHANNEL
The #channel to receive alerts when a nation makes a deposit (this will no longer reliably alert)

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_info DEPOSIT_INTEREST
If members should expect to receive interest on their deposits
To add interest you must manually run: </deposits interest:1015173915330482227>

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_info DISPLAY_ITEMIZED_DEPOSITS
Whether members's deposits are displayed by default with a breakdown of each category (true/false)

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_info GRANT_REQUEST_CHANNEL
The #channel for users to request grants in

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bank_info WITHDRAW_ALERT_CHANNEL
The #channel to receive alerts when a nation requests a transfer

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_beige_alerts BEIGE_ALERT_CHANNEL
The #channel to receive alerts when a raid target leaves beige.
`/role setalias locutusrole: BEIGE_ALERT` must also be set and have members in range

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_beige_alerts ENEMY_ALERT_CHANNEL
The #channel to receive alerts when an enemy nation leaves beige

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_beige_alerts ENEMY_ALERT_CHANNEL_MODE
The mode for the enemy alert channel to determine what alerts are posted and who is pinged
Options:
- PING_USERS_IN_RANGE
- PING_ROLE_IN_RANGE
- PING_ROLE_ALL

**Arguments:**

`<mode>` - [EnemyAlertChannelMode](https://github.com/xdnw/locutus/wiki/Arguments#EnemyAlertChannelMode)

> An alert mode for the ENEMY_ALERT_CHANNEL when enemies leave beige

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_beige_alerts ENEMY_ALERT_FILTER
A filter for enemies to alert on when they leave beige
Defaults to `#active_m<7200` (active in the past 5 days)

**Arguments:**

`<filter>` - [NationFilter](https://github.com/xdnw/locutus/wiki/Arguments#NationFilter)

> A comma separated list of filters (can include nations and alliances)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_beige_alerts ENEMY_BEIGED_ALERT
The #channel to receive alerts when an enemy gets beiged

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_beige_alerts ENEMY_BEIGED_ALERT_VIOLATIONS
The #channel to receive alerts when an enemy gets beiged (without reason)

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_beige_alerts ENEMY_MMR_CHANGE_ALERTS
The #channel to receive alerts when a member in `enemies` coalitions changes MMR

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_beige_alerts addBeigeReasons
A list of city ranges to beige reasons that are permitted.
In the form:
```
c1-9:*
c10+:INACTIVE,VACATION_MODE,APPLICANT
```
 Options:
- VACATION_MODE: You can beige enemies in Vacation Mode
- NOT_AN_ENEMY: Non enemies are not subject to beige/cycle orders
- INACTIVE: Nations who are inactive (2 days)
- APPLICANT: Applicants aren't subject to beige/cycle orders
- UNDER_C10_SLOG: If the enemy has less than 10 cities
- OFFENSIVE_WAR: War is offensive
- ALREADY_BEIGE_STACKED: Enemies already with enough beige to rebuild (6 days)
- NO_ENEMY_OFFENSIVE_WARS: Enemies not declaring any offensive wars
- MISSILE_TURRET: Enemies with high number of missiles
- NUKE_TURRET: Enemies with high numbers of nukes
- NO_RECENT_WARS: Enemy is has not declared a war in the past 20 days
- NO_RECENT_3_CONSECUTIVE_LOGINS: Enemy has not had 3 consecutive logins in the past 120 days
- NO_RECENT_5_CONSECUTIVE_LOGINS: Enemy has not had 5 consecutive logins in the past 120 days
- INCORRECT_ENEMY_MMR: Enemy does not have 5 barracks/factories
- USELESS: Enemy has no recent wars and no recent consecutive logins OR incorrect MMR
- BEIGE_CYCLE: If the enemy does not have beige, and two other strong nations can sit them whilst beige. DO NOT BEIGE DEFENSIVE WARS
- BEIGE_CYCLE_4D: If the enemy does not have beige, and one other strong nation can sit them whilst beige for 4d. DO NOT BEIGE DEFENSIVE WARS
- BEIGE_CYCLE_1: If the enemy does not have beige, and one other strong nation can sit them whilst beige for 2d. DO NOT BEIGE DEFENSIVE WARS
- BLOCKADED: If you are being sat on/blockaded and need to restock on warchest
- LOW_RESISTANCE: Low resistance, at risk of getting beiged (use your best judgement)
- LOW_RESISTANCE_OFFENSIVE: Low resistance, at risk of getting beiged (use your best judgement)
- DO_NOT_RAID: Try to peace nations that are on the Do Not Raid list
- NO_REASON: 

Also set: </coalition create:1015173915531816975> with ENEMIES: `Enemies`

**Arguments:**

`<range>` - [CityRanges](https://github.com/xdnw/locutus/wiki/Arguments#CityRanges)

> A range of city counts (inclusive)

`<reasons>` - [Set&lt;BeigeReason&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetBeigeReason)

> A comma separated list of beige reasons for defeating an enemy in war

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_beige_alerts removeBeigeReasons
A list of city ranges to beige reasons that are permitted.
In the form:
```
c1-9:*
c10+:INACTIVE,VACATION_MODE,APPLICANT
```
 Options:
- VACATION_MODE: You can beige enemies in Vacation Mode
- NOT_AN_ENEMY: Non enemies are not subject to beige/cycle orders
- INACTIVE: Nations who are inactive (2 days)
- APPLICANT: Applicants aren't subject to beige/cycle orders
- UNDER_C10_SLOG: If the enemy has less than 10 cities
- OFFENSIVE_WAR: War is offensive
- ALREADY_BEIGE_STACKED: Enemies already with enough beige to rebuild (6 days)
- NO_ENEMY_OFFENSIVE_WARS: Enemies not declaring any offensive wars
- MISSILE_TURRET: Enemies with high number of missiles
- NUKE_TURRET: Enemies with high numbers of nukes
- NO_RECENT_WARS: Enemy is has not declared a war in the past 20 days
- NO_RECENT_3_CONSECUTIVE_LOGINS: Enemy has not had 3 consecutive logins in the past 120 days
- NO_RECENT_5_CONSECUTIVE_LOGINS: Enemy has not had 5 consecutive logins in the past 120 days
- INCORRECT_ENEMY_MMR: Enemy does not have 5 barracks/factories
- USELESS: Enemy has no recent wars and no recent consecutive logins OR incorrect MMR
- BEIGE_CYCLE: If the enemy does not have beige, and two other strong nations can sit them whilst beige. DO NOT BEIGE DEFENSIVE WARS
- BEIGE_CYCLE_4D: If the enemy does not have beige, and one other strong nation can sit them whilst beige for 4d. DO NOT BEIGE DEFENSIVE WARS
- BEIGE_CYCLE_1: If the enemy does not have beige, and one other strong nation can sit them whilst beige for 2d. DO NOT BEIGE DEFENSIVE WARS
- BLOCKADED: If you are being sat on/blockaded and need to restock on warchest
- LOW_RESISTANCE: Low resistance, at risk of getting beiged (use your best judgement)
- LOW_RESISTANCE_OFFENSIVE: Low resistance, at risk of getting beiged (use your best judgement)
- DO_NOT_RAID: Try to peace nations that are on the Do Not Raid list
- NO_REASON: 

Also set: </coalition create:1015173915531816975> with ENEMIES: `Enemies`

**Arguments:**

`<range>` - [CityRanges](https://github.com/xdnw/locutus/wiki/Arguments#CityRanges)

> A range of city counts (inclusive)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_beige_alerts setBeigeReasons
A list of city ranges to beige reasons that are permitted.
In the form:
```
c1-9:*
c10+:INACTIVE,VACATION_MODE,APPLICANT
```
 Options:
- VACATION_MODE: You can beige enemies in Vacation Mode
- NOT_AN_ENEMY: Non enemies are not subject to beige/cycle orders
- INACTIVE: Nations who are inactive (2 days)
- APPLICANT: Applicants aren't subject to beige/cycle orders
- UNDER_C10_SLOG: If the enemy has less than 10 cities
- OFFENSIVE_WAR: War is offensive
- ALREADY_BEIGE_STACKED: Enemies already with enough beige to rebuild (6 days)
- NO_ENEMY_OFFENSIVE_WARS: Enemies not declaring any offensive wars
- MISSILE_TURRET: Enemies with high number of missiles
- NUKE_TURRET: Enemies with high numbers of nukes
- NO_RECENT_WARS: Enemy is has not declared a war in the past 20 days
- NO_RECENT_3_CONSECUTIVE_LOGINS: Enemy has not had 3 consecutive logins in the past 120 days
- NO_RECENT_5_CONSECUTIVE_LOGINS: Enemy has not had 5 consecutive logins in the past 120 days
- INCORRECT_ENEMY_MMR: Enemy does not have 5 barracks/factories
- USELESS: Enemy has no recent wars and no recent consecutive logins OR incorrect MMR
- BEIGE_CYCLE: If the enemy does not have beige, and two other strong nations can sit them whilst beige. DO NOT BEIGE DEFENSIVE WARS
- BEIGE_CYCLE_4D: If the enemy does not have beige, and one other strong nation can sit them whilst beige for 4d. DO NOT BEIGE DEFENSIVE WARS
- BEIGE_CYCLE_1: If the enemy does not have beige, and one other strong nation can sit them whilst beige for 2d. DO NOT BEIGE DEFENSIVE WARS
- BLOCKADED: If you are being sat on/blockaded and need to restock on warchest
- LOW_RESISTANCE: Low resistance, at risk of getting beiged (use your best judgement)
- LOW_RESISTANCE_OFFENSIVE: Low resistance, at risk of getting beiged (use your best judgement)
- DO_NOT_RAID: Try to peace nations that are on the Do Not Raid list
- NO_REASON: 

Also set: </coalition create:1015173915531816975> with ENEMIES: `Enemies`

**Arguments:**

`<reasons>` - [Map&lt;CityRanges, Set&lt;BeigeReason&gt;&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapCityRanges-SetBeigeReason)

> A map of city ranges to a list of beige reasons for defeating an enemy in war
> Priority is first to last (so put defaults at the bottom)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bounty BOUNTY_ALERT_CHANNEL
The channel to receive alerts when a bounty is placed

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_bounty TREASURE_ALERT_CHANNEL
The channel to receive alerts when a bounty is placed

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_default DELEGATE_SERVER
The guild to delegate unset settings to

**Arguments:**

`<guild>` - [Guild](https://github.com/xdnw/locutus/wiki/Arguments#Guild)

> A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_default registerAlliance
Your alliance id

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_default registerApiKey
API key found on: <https://politicsandwar.com/account/>
Needed for alliance functions and information

**Arguments:**

`<apiKeys>` - [List&lt;String&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> Multiple words or text separated by spaces

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_default unregisterAlliance
Your alliance id

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_foreign_affairs DO_NOT_RAID_TOP_X
The number of top alliances to include in the Do Not Raid (DNR) list
Members are not permitted to declare on members of these alliances or their direct allies
Results in the DNR will be excluded from commands, and will alert Foreign Affairs if violated
Defaults to `0`

**Arguments:**

`<topAllianceScore>` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_foreign_affairs EMBASSY_CATEGORY
The name or id of the CATEGORY you would like embassy channels created in (for </embassy:1015173914827173946>)

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_foreign_affairs FA_SERVER
The guild to defer coalitions to

**Arguments:**

`<guild>` - [Guild](https://github.com/xdnw/locutus/wiki/Arguments#Guild)

> A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_foreign_affairs TREATY_ALERTS
The #channel to receive alerts for treaty changes

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_interview ARCHIVE_CATEGORY
The name or id of the CATEGORY you would like </channel close current:1015173915330482229> to move channels to

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_interview INTERVIEW_INFO_SPAM
The channel to receive info spam about expired interview channels

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_interview INTERVIEW_PENDING_ALERTS
The channel to receive alerts when a member requests an interview

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_orbis_alerts ACTIVITY_ALERTS
The #channel to receive alerts for activity (e.g. pre blitz)

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_orbis_alerts DELETION_ALERT_CHANNEL
The channel to receive alerts when a nation deletes (in all of orbis)

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_orbis_alerts ESCALATION_ALERTS
The #channel to receive alerts for war escalation alerts in orbis

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_orbis_alerts ORBIS_ALLIANCE_EXODUS_ALERTS
The #channel to receive alerts when multiple 5+ members leave an alliance  (top 80)

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_orbis_alerts ORBIS_LEADER_CHANGE_ALERT
The #channel to receive alerts when a nation is promoted to leader in an alliance (top 80)

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_orbis_alerts ORBIS_OFFICER_LEAVE_ALERTS
The #channel to receive alerts when officers leave an alliance  (top 50)

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_orbis_alerts ORBIS_OFFICER_MMR_CHANGE_ALERTS
The #channel to receive alerts when gov members increase MMR (top 80)

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_orbis_alerts REROLL_ALERT_CHANNEL
The #channel to receive alerts for nation rerolls

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_recruit RECRUIT_MESSAGE_CONTENT
The recruit message body
Must also set </settings_recruit recruit_message_output:1104923323202285628>

**Arguments:**

`<message>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_recruit RECRUIT_MESSAGE_DELAY
The amount of time to delay recruitment messages by

**Arguments:**

`<timediff>` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_recruit RECRUIT_MESSAGE_OUTPUT
The #channel to receive recruitment message output

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_recruit RECRUIT_MESSAGE_SUBJECT
The recruit message subject
Must also set </settings_recruit recruit_message_content:1104923323202285628>

**Arguments:**

`<value>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_reward REWARD_MENTOR
The reward (resources) for mentoring a nation in the form `{food=1,money=3.2}`

**Arguments:**

`<amount>` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_reward REWARD_REFERRAL
The reward (resources) for referring a nation in the form `{food=1,money=3.2}`

**Arguments:**

`<amount>` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role ASSIGNABLE_ROLES
Map roles that can be assigned (or removed). See `</self create:1015173915330482231>` </role removeassignablerole:1015173915330482230> </role add:1015173915330482230> </role remove:1015173915330482230>

**Arguments:**

`<value>` - [Map&lt;Role, Set&lt;Role&gt;&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapRole-SetRole)

> A map of a discord role to a set of roles (comma separated)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role AUTONICK
Options: { FALSE,LEADER,NATION,DISCORD }
See also: </role clearnicks:1015173915330482230>

**Arguments:**

`<mode>` - [AutoNickOption](https://github.com/xdnw/locutus/wiki/Arguments#AutoNickOption)

> Mode for automatically giving discord nicknames

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role AUTOROLE
Options: { FALSE,ALL,ALLIES }
See also:
- `/coalition create coalitionname: MASKEDALLIANCES`
- </role clearallianceroles:1015173915330482230>
- </settings_role autorole_alliance_rank:1104923323202285633>
- </settings_role autorole_top_x:1104923323202285633>

**Arguments:**

`<mode>` - [AutoRoleOption](https://github.com/xdnw/locutus/wiki/Arguments#AutoRoleOption)

> Mode for automatically giving discord roles

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role AUTOROLE_ALLIANCE_RANK
The ingame rank required to get an alliance role. (default: member) Options: { LEADER,HEIR,OFFICER,MEMBER,APPLICANT,REMOVE,BAN,UNBAN,INVITE,UNINVITE }

**Arguments:**

`<allianceRank>` - [Rank](https://github.com/xdnw/locutus/wiki/Arguments#Rank)

> One of the default in-game position levels

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role AUTOROLE_ALLY_GOV
Whether to give gov/member roles to allies (this is intended for coalition servers), `true` or `false`

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role AUTOROLE_ALLY_ROLES
List of roles to autorole from ally servers
(this is intended for coalition servers to give gov roles to allies)

**Arguments:**

`<roles>` - [Set&lt;Roles&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetRoles)

> A comma separated list of bot Roles

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role AUTOROLE_TOP_X
The number of top alliances to provide roles for, defaults to `0`

**Arguments:**

`<topScoreRank>` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_role addAssignableRole
Map roles that can be assigned (or removed). See `</self create:1015173915330482231>` </role removeassignablerole:1015173915330482230> </role add:1015173915330482230> </role remove:1015173915330482230>

**Arguments:**

`<role>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention

`<roles>` - [Set&lt;Role&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetRole)

> A comma separated list of discord role names or mentions

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_tax MEMBER_CAN_SET_BRACKET
Whether members can use </nation set taxbracket:1015173915091402846>

**Arguments:**

`<value>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_tax REQUIRED_INTERNAL_TAXRATE
This setting maps nation filters to internal tax rate for bulk automation.
To list nations current rates: </tax listbracketauto:1015173915762491452>
To bulk move nations: </nation set taxinternalauto:1015173915091402846>
Tax rate is in the form: `money/rss`
In the form: 
```
#cities<10:100/100
#cities>=10:25/25
```
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

**Arguments:**

`<value>` - [Map&lt;NationFilter, TaxRate&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapNationFilter-TaxRate)

> A map of nation filters to tax rates
> All nation filters are supported (e.g. roles)
> Priority is first to last (so put defaults at the bottom)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_tax REQUIRED_TAX_BRACKET
This setting maps nation filters to tax bracket for bulk automation.
To list nations current rates: </tax listbracketauto:1015173915762491452>
To bulk move nations: </nation set taxbracketauto:1015173915091402846>
In the form: 
```
#cities<10:1
#cities>=10:2
```
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

**Arguments:**

`<brackets>` - [Map&lt;NationFilter, Integer&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapNationFilter-Integer)

> A map of nation filters to tax ids
> All nation filters are supported (e.g. roles)
> Priority is first to last (so put defaults at the bottom)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_tax TAX_BASE
The internal tax amount ($/rss) in the format e.g. `25/25` to be excluded in deposits.
Defaults to `100/100` (i.e. no taxes are included in depos).
Setting is retroactive. See also: </nation set taxinternal:1015173915091402846>

**Arguments:**

`<taxRate>` - [TaxRate](https://github.com/xdnw/locutus/wiki/Arguments#TaxRate)

> A tax rate in the form of `money/rss`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_tax addRequiredBracket
This setting maps nation filters to tax bracket for bulk automation.
To list nations current rates: </tax listbracketauto:1015173915762491452>
To bulk move nations: </nation set taxbracketauto:1015173915091402846>
In the form: 
```
#cities<10:1
#cities>=10:2
```
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

**Arguments:**

`<filter>` - [NationFilter](https://github.com/xdnw/locutus/wiki/Arguments#NationFilter)

> A comma separated list of filters (can include nations and alliances)

`<bracket>` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> A tax id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_tax addRequiredInternalTaxrate
This setting maps nation filters to internal tax rate for bulk automation.
To list nations current rates: </tax listbracketauto:1015173915762491452>
To bulk move nations: </nation set taxinternalauto:1015173915091402846>
Tax rate is in the form: `money/rss`
In the form: 
```
#cities<10:100/100
#cities>=10:25/25
```
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

**Arguments:**

`<filter>` - [NationFilter](https://github.com/xdnw/locutus/wiki/Arguments#NationFilter)

> A comma separated list of filters (can include nations and alliances)

`<bracket>` - [TaxRate](https://github.com/xdnw/locutus/wiki/Arguments#TaxRate)

> A tax rate in the form of `money/rss`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_trade TRADE_ALERT_CHANNEL
The #channel to receive alerts for trades

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts BLOCKADED_ALERTS
The #channel to receive alerts for blockades

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts DEFENSE_WAR_CHANNEL
The #channel to receive alerts for defensive wars

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts ESPIONAGE_ALERT_CHANNEL
The channel to get alerts when a member is spied

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts HIDE_APPLICANT_WARS
Whether to hide war alerts for applicants

**Arguments:**

`<value>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts LOST_WAR_CHANNEL
The #channel to post wars when our side loses a war

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts MENTION_MILCOM_FILTER
A nation filter to apply to limit what wars milcom gets pinged for. 

**Arguments:**

`<value>` - [NationFilter](https://github.com/xdnw/locutus/wiki/Arguments#NationFilter)

> A comma separated list of filters (can include nations and alliances)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts OFFENSIVE_WAR_CHANNEL
The #channel to receive alerts for offensive wars

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts SHOW_ALLY_DEFENSIVE_WARS
Whether to show offensive war alerts for allies (true/false)

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts SHOW_ALLY_OFFENSIVE_WARS
Whether to show offensive war alerts for allies (true/false)

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts UNBLOCKADED_ALERTS
The #channel to receive alerts for unblockades

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts UNBLOCKADE_REQUESTS
The #channel to receive alerts for unblockade requests

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts WAR_ALERT_FOR_OFFSHORES
Whether to do war alerts for offshore alliances

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts WAR_PEACE_ALERTS
The #channel to receive alerts for changes to any war peace offers

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_alerts WON_WAR_CHANNEL
The #channel to post wars when our side wins a war (only includes actives)

**Arguments:**

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_room ENABLE_WAR_ROOMS
If war rooms should be enabled (i.e. auto generate a channel for wars against active nations)
Note: Defensive war channels must be enabled to have auto war room creation

**Arguments:**

`<enabled>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings_war_room WAR_SERVER
The guild to defer war rooms to

**Arguments:**

`<guild>` - [Guild](https://github.com/xdnw/locutus/wiki/Arguments#Guild)

> A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ IngameNationTransfersByReceiver
Get a sheet of ingame transfers for nations

**Arguments:**

`<receivers>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`[timeframe=%epoch%]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ IngameNationTransfersBySender
Get a sheet of ingame transfers for nations

**Arguments:**

`<senders>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`[timeframe=%epoch%]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ ProjectSheet
Sheet of projects each nation has

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ getIngameNationTransfers
Get a sheet of in-game transfers for nations

**Arguments:**

`<senders>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<receivers>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`[timeframe=%epoch%]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Only transfers after timeframe
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ getIngameTransactions
Get a sheet of transfers

**Arguments:**

`[sender]` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`[receiver]` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`[banker]` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`[timeframe=%epoch%]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ getNationsInternalTransfers
Get a sheet of internal transfers for nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[timeframe=999d]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ projectCostCsv
`This command is public`

Generate csv file of project costs

`This command has no arguments`


---

## /sheets_econ revenueSheet
Get a sheet of members and their revenue (compared to optimal city builds)

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON_STAFF,ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /sheets_econ stockpileSheet
List all nations in the alliance and their in-game resource stockpile

**Arguments:**

`[nationFilter]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> Only include stockpiles from these nations
> (A comma separated list of nations, alliances and filters)

`[-n normalize]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Divide stockpiles by city count

`[-e onlyShowExcess]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Only show the resources well above warchest and city operation requirements

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON_STAFF,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /sheets_econ taxBracketSheet
Generate a sheet of member tax brackets and internal tax rates
`note: internal tax rate is the TAX_BASE and determines what % of their taxes is excluded from deposits`

**Arguments:**

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON,ECON_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ taxRecords
Get a sheet of a nation tax deposits over a period

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[startDate]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[endDate]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /sheets_econ taxRevenue
Generate a google sheet of tax revenue for a list of nations

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u includeUntaxable]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include the potential revenue of untaxable nations
> Assumes 100/100)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /sheets_econ warReimburseByNationCsv
Generate csv of war cost by nation between alliances (for reimbursement)
Filters out wars where nations did not perform actions

**Arguments:**

`<allies>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> The alliances with nations you want to reimburse
> (A comma separated list of alliances)

`<enemies>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> The enemies during the conflict
> (A comma separated list of alliances)

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Starting time of the conflict
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`<removeWarsWithNoDefenderActions>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If wars with no actions by the defender should NOT be reimbursed

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ warchestSheet
Get a sheet of members and their saved up warchest (can include deposits and potential revenue)

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-c perCityWarchest]` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> The required warchest per city. Else uses the guild default
> (A comma separated list of resources and their amounts)

`[-g includeGrants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Count current grants against warchest totals

`[-n doNotNormalizeDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If negative deposits are NOT normalized (to ignore negatives)

`[-d ignoreDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If deposits are NOT included in warchest totals

`[-e ignoreStockpileInExcess]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not count resources above the required amount toward total warchest value

`[-r includeRevenueDays]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Include days of potential revenue toward warchest resources
> (A whole number)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON_STAFF,ECON,MILCOM,MILCOM_NO_PINGS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /sheets_ia ActivitySheet
Generate a sheet of nation login activity from a nation id over a timeframe
Days represent the % of that day a nation logs in (UTC)
Numbers represent the % of that turn a nation logs in

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[trackTime=2w]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM,INTERNAL_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_ia ActivitySheetFromId
Generate a sheet of nation login activity from a nation id over a timeframe
Note: use the other activity sheet need info of a deleted nation
Days represent the % of that day a nation logs in (UTC)
Numbers represent the % of that turn a nation logs in

**Arguments:**

`<nationId>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[trackTime=2w]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM,INTERNAL_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_ia AllianceSheet
Create a sheet of alliances with customized columns
See <https://github.com/xdnw/locutus/wiki/Nation-Filters> for a list of placeholders

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The nations to include in each alliance
> (A comma separated list of nations, alliances and filters)

`<columns>` - [List&lt;String&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> The columns to use in the sheet
> (Multiple words or text separated by spaces)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM,INTERNAL_AFFAIRS,ECON,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /sheets_ia NationSheet
A sheet of nations stats with customizable columns
See <https://github.com/xdnw/locutus/wiki/Nation-Filters> for a list of placeholders

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<columns>` - [List&lt;String&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> A space separated list of columns to use in the sheet
> Can include NationAttribute as placeholders in columns
> All NationAttribute placeholders must be surrounded by {} e.g. {nation}
> (Multiple words or text separated by spaces)

`[-e updateSpies]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM,ECON,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_ia daychange
Generate a sheet of nations and their day change
Nations not in an alliance registered to this guild can only show the public day change estimate based on unit purchases

**Arguments:**

`<nations>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom DeserterSheet
Generate a sheet of nations who have left the provided alliances over a timeframe

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<cuttOff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[filter=*]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Only check these nations
> (A comma separated list of nations, alliances and filters)

`[-a ignoreInactive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ignore inactive nations

`[-v ignoreVM]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ignore vacation mode nations

`[-n ignoreMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ignore nations that are member in an alliance

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom IntelOpSheet
Generate a list of raidable targets to gather intel on
`<time>`- filters out nations we have loot intel on in that period
`<attackers>`- The nations to assign to do the ops (i.e. your alliance link)
`<ignore-topX>`- filter out top X alliances (e.g. due to DNR), in addition to the set `dnr` coalition

Add `-l` to remove targets with loot history
Add `-d` to list targets currently on the dnr

e.g. `$sheets_milcom intelopsheet time:10d attacker:Rose dnrtopx:25`

**Arguments:**

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<attackers>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[dnrTopX]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Exclude nations in the top X alliances (or direct allies)
> (A whole number)

`[-l ignoreWithLootHistory]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If nations with loot history are ignored

`[-d ignoreDNR]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If the alliance Do Not Raid settings are checked

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom MMRSheet
Generate a sheet of alliance/nation/city military unit and building counts (MMR)

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c showCities]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List the military building count of each city instead of each nation

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM,INTERNAL_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom SpySheet
Generate a spy blitz sheet with the defender on the left and attackers on the right

**Arguments:**

`<attackers>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<defenders>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[allowedTypes=nuke,missile,ships,aircraft,tanks,spies]` - [Set&lt;Operation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetOperation)

> Allowed spy operations
> (A comma separated list of spy operation types)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Force an update of all participant spy count

`[-e checkEspionageSlots]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Check the defensive spy slots

`[-k prioritizeKills]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Prioritize unit kills instead of damage

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-d maxDef=3]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Max Attackers to assign per defender
> (A whole number)

`[-p prioritizeAlliances]` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> Prioritize defenders in these alliances
> (A comma separated list of alliances)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom WarCostByAllianceSheet
War cost (for each alliance) broken down
Damage columns:
- net damage (unit, infrastructure, loot, consumption, total)
- losses (unit, infrastructure, consumption, total)
- damage inflicted (unit, infrastructure, consumption, total)
- net resources (money, gasoline, munitions, aluminum, steel)

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom WarCostByResourceSheet
Transfer sheet of war cost (for each nation) broken down by resource type
Useful to see costs incurred by fighting for each nation, to plan for future wars, or to help with reimbursement

**Arguments:**

`<attackers>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<defenders>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-c excludeConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i excludeInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l excludeLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u excludeUnitCost]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-g includeGray]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include nations on the gray color bloc

`[-d includeDefensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include defensive wars

`[-n normalizePerCity]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Use the average cost per city

`[-w normalizePerWar]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Use the average cost per war

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom WarCostSheet
War cost (for each nation) broken down by war type

**Arguments:**

`<attackers>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<defenders>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-c excludeConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i excludeInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l excludeLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u excludeUnitCost]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n normalizePerCity]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Average the cost by the nation's city count

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom combatantSheet
Generate a sheet of nations and their military units relative to the nations they are fighting

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include inactive nations (2 days)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom convertHidudeSpySheet
Convert hidude's spy sheet format to the bot's format

**Arguments:**

`<input>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If results (left column) are grouped by the attacker instead of the defender

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom convertTKRSpySheet
Convert TKR's spy sheet format to the bot's format

**Arguments:**

`<input>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If results (left column) are grouped by the attacker instead of the defender

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom convertdtcspysheet
Convert dtc's spy sheet format to the bot's format

**Arguments:**

`<input>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If results (left column) are grouped by the attacker instead of the defender

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom listSpyTargets
Generate a subset of a spy sheet for only certain attackers or defenders

**Arguments:**

`<spySheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> The current spy sheet
> (A google spreadsheet id or url)

`<attackers>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Which attackers to include
> (A comma separated list of nations, alliances and filters)

`[defenders=*]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Which defenders to include
> Default: All
> (A comma separated list of nations, alliances and filters)

`[-h headerRow]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The row the header is on
> Default: 1st row
> (A whole number)

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> Sheet to put the subset in
> (A google spreadsheet id or url)

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Group the spy operations (left column) by attacker

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom lootValueSheet
Generate a list of nations and their expected raid loot
e.g. `$sheets_milcom lootvaluesheet #cities<10,#position>1,#active_m<2880,someAlliance`

**Arguments:**

`<attackers>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom validateSpyBlitzSheet
Run checks on a spy blitz sheet.
Checks that all nations are in range of their spy blitz targets and that they have no more than the provided number of offensive operations.
Add `true` for the day-change argument to double the offensive op limit

**Arguments:**

`[sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[dayChange=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If the sheet is for attacks at day change

`[filter=*]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Only allow attacking these nations
> (A comma separated list of nations, alliances and filters)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom warSheet
Generate a sheet of active wars between two coalitions (allies, enemies)
Add `-i` to list concluded wars

**Arguments:**

`<allies>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<enemies>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[cutoff=5d]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Cutoff date for wars (default 5 days ago)
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-i includeConcludedWars]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheetId]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom warchestSheet
Get a sheet of members and their saved up warchest (can include deposits and potential revenue)

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-c perCityWarchest]` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> The required warchest per city. Else uses the guild default
> (A comma separated list of resources and their amounts)

`[-g includeGrants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Count current grants against warchest totals

`[-n doNotNormalizeDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If negative deposits are NOT normalized (to ignore negatives)

`[-d ignoreDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If deposits are NOT included in warchest totals

`[-e ignoreStockpileInExcess]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not count resources above the required amount toward total warchest value

`[-r includeRevenueDays]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Include days of potential revenue toward warchest resources
> (A whole number)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON_STAFF,ECON,MILCOM,MILCOM_NO_PINGS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /simulate air
`This command is public`

Simulate an airstrike with the given attacker and defender aircraft

**Arguments:**

`<attAircraft>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<defAircraft>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /simulate casualties
`This command is public`

Simulate an attack between two nations and return the odds and casualties

**Arguments:**

`<attack>` - [AttackType](https://github.com/xdnw/locutus/wiki/Arguments#AttackType)

> An attack type

`<warType>` - [WarType](https://github.com/xdnw/locutus/wiki/Arguments#WarType)

> A war declaration type

`<enemy>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[me=%user%]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[attackerMilitary]` - [Map&lt;MilitaryUnit, Long&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapMilitaryUnit-Long)

> A comma separated list of units and their amounts

`[defenderMilitary]` - [Map&lt;MilitaryUnit, Long&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapMilitaryUnit-Long)

> A comma separated list of units and their amounts

`[-att_policy attackerPolicy]` - [WarPolicy](https://github.com/xdnw/locutus/wiki/Arguments#WarPolicy)

> A war policy

`[-def_policy defenderPolicy]` - [WarPolicy](https://github.com/xdnw/locutus/wiki/Arguments#WarPolicy)

> A war policy

`[-f defFortified]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-ac attAirControl]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-dac defAirControl]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s selfIsDefender]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-ua unequipAttackerSoldiers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-ud unequipDefenderSoldiers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-ap attackerProjects]` - [Set&lt;Project&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetProject)

> A comma separated list of alliance projects

`[-dp defenderProjects]` - [Set&lt;Project&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetProject)

> A comma separated list of alliance projects


---

## /simulate fastBeige
`This command is public`

Return quickest attacks to beige an enemy at a resistance level

**Arguments:**

`<resistance>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[-g noGround]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Don't allow ground attacks

`[-s noShip]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Don't allow naval attacks

`[-a noAir]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Don't allow aircraft attacks

`[-m noMissile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Don't allow missile attacks

`[-n noNuke]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Don't allow nuclear attacks


---

## /simulate ground
`This command is public`

Simulate a ground attack with the given attacker and defender troops
Halve the tank number if the opponent has air control
Note: Use math via: `50/2`

**Arguments:**

`<attSoldiersUnarmed>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<attSoldiers>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<attTanks>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<defSoldiersUnarmed>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<defSoldiers>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<defTanks>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /simulate naval
`This command is public`

Simulate a naval battle with the given attacker and defender ships

**Arguments:**

`<attShips>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<defShips>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /spy counter
Find nations to do a spy op against the specified enemy
Op types: (INTEL,NUKE,MISSILE,SHIPS,AIRCRAFT,TANKS,SPIES,SOLDIER) or `*` (for all op types)
The alliance argument is optional
Use `success>80` to specify a cutoff for spyop success

**Arguments:**

`<enemy>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The enemy to spy
> (nation id, name or url)

`<operations>` - [Set&lt;Operation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetOperation)

> The allowed spy operations
> (A comma separated list of spy operation types)

`[counterWith]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The nations doing the spy ops on the enemy
> Defaults to nations in the alliance
> (A comma separated list of nations, alliances and filters)

`[-s minSuccess]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Required success rate for the spy op
> (A whole number)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy find fromNotification
See who was online at the time of a spy op (UTC)

**Arguments:**

`<times>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<defenderSpies>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[defender]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /spy find intel
Find nations to gather intel on (sorted by infra * days since last intel)

**Arguments:**

`[dnrTopX]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Exclude nations in the top X alliances (or direct allies)
> (A whole number)

`[-d ignoreDNR]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If the alliance Do Not Raid settings are ignore

`[-n attacker]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation gathering intel
> (nation id, name or url)

`[-s score]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> The score range of the nation gathering intel
> (A decimal number)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy find target
List enemies and spy operation by the highest damage:
Use `*` for the alliance to target enemies with active wars against allies
Use `*` for op type to automatically find the best op type
Use e.g. `80` as the `requiredSuccess` to only list operations above 80% success

e.g. `$spy find target targets:enemies operations:spies`

**Arguments:**

`<targets>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The allowed targets
> (A comma separated list of nations, alliances and filters)

`<operations>` - [Set&lt;Operation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetOperation)

> The allowed operations
> (A comma separated list of spy operation types)

`[requiredSuccess=40]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> The required chance of success for an operation
> (A whole number)

`[-d directMesssage]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Return results as a discord direct message

`[-k prioritizeKills]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Sort by unit kills instead of damage

`[-n attacker]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation doing the spy operation
> Defaults to your nation
> (nation id, name or url)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet convertHidude
Convert hidude's spy sheet format to the bot's format

**Arguments:**

`<input>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If results (left column) are grouped by the attacker instead of the defender

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet convertTKR
Convert TKR's spy sheet format to the bot's format

**Arguments:**

`<input>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If results (left column) are grouped by the attacker instead of the defender

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet convertdtc
Convert dtc's spy sheet format to the bot's format

**Arguments:**

`<input>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If results (left column) are grouped by the attacker instead of the defender

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet copyForAlliance
Generate a subset of a spy sheet for only certain attackers or defenders

**Arguments:**

`<spySheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> The current spy sheet
> (A google spreadsheet id or url)

`<attackers>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Which attackers to include
> (A comma separated list of nations, alliances and filters)

`[defenders=*]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Which defenders to include
> Default: All
> (A comma separated list of nations, alliances and filters)

`[-h headerRow]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The row the header is on
> Default: 1st row
> (A whole number)

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> Sheet to put the subset in
> (A google spreadsheet id or url)

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Group the spy operations (left column) by attacker

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet free_ops
Generate a sheet of guild member nations that have free espionage spy operations
Useful for finding who can participate in a spy blitz

**Arguments:**

`[nations]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> Nations to list in the sheet
> Defaults to the guild alliance
> (A comma separated list of nations, alliances and filters)

`[addColumns]` - [List&lt;String&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> A space separated list of columns to add to the sheet
> Can include NationAttribute as placeholders in columns
> All NationAttribute placeholders must be surrounded by {} e.g. {nation}
> (Multiple words or text separated by spaces)

`[-r requireXFreeOps]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Number of free espionage ops required
> (A whole number)

`[-s requireSpies]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Number of spies required
> (A whole number)

`[-sheet sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>HasApi()</summary><p>Must be used in a guild with a valid API_KEY configured</p></details>

---

## /spy sheet generate
Generate a spy blitz sheet with the defender on the left and attackers on the right

**Arguments:**

`<attackers>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<defenders>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[allowedTypes=nuke,missile,ships,aircraft,tanks,spies]` - [Set&lt;Operation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetOperation)

> Allowed spy operations
> (A comma separated list of spy operation types)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Force an update of all participant spy count

`[-e checkEspionageSlots]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Check the defensive spy slots

`[-k prioritizeKills]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Prioritize unit kills instead of damage

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-d maxDef=3]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Max Attackers to assign per defender
> (A whole number)

`[-p prioritizeAlliances]` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> Prioritize defenders in these alliances
> (A comma separated list of alliances)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet intel
Generate a list of raidable targets to gather intel on
`<time>`- filters out nations we have loot intel on in that period
`<attackers>`- The nations to assign to do the ops (i.e. your alliance link)
`<ignore-topX>`- filter out top X alliances (e.g. due to DNR), in addition to the set `dnr` coalition

Add `-l` to remove targets with loot history
Add `-d` to list targets currently on the dnr

e.g. `$sheets_milcom intelopsheet time:10d attacker:Rose dnrtopx:25`

**Arguments:**

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<attackers>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[dnrTopX]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Exclude nations in the top X alliances (or direct allies)
> (A whole number)

`[-l ignoreWithLootHistory]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If nations with loot history are ignored

`[-d ignoreDNR]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If the alliance Do Not Raid settings are checked

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet validate
Run checks on a spy blitz sheet.
Checks that all nations are in range of their spy blitz targets and that they have no more than the provided number of offensive operations.
Add `true` for the day-change argument to double the offensive op limit

**Arguments:**

`[sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[dayChange=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If the sheet is for attacks at day change

`[filter=*]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Only allow attacking these nations
> (A comma separated list of nations, alliances and filters)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy tierGraph
`This command is public`

Generate a graph of spy counts by city count between two coalitions
Nations which are applicants, in vacation mode or inactive (2 days) are excluded

**Arguments:**

`<coalition1>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Graph the total spies instead of average per nation


---

## /stats_other allianceMetricsAB
`This command is public`

Graph an alliance metric over time for two coalitions

**Arguments:**

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<coalition1>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<coalition2>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /stats_other allianceMetricsCompareByTurn
`This command is public`

Graph an alliance metric over time for a coalition

**Arguments:**

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /stats_other allianceNationsSheet
Create a google sheet of nations, grouped by alliance, with the specified columns
Prefix a column with `avg:` to force an average
Prefix a column with `total:` to force a total

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<columns>` - [List&lt;String&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> The columns to have. See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>
> (Multiple words or text separated by spaces)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-t useTotal]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Use the sum of each nation's attributes instead of the average

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON,MILCOM,FOREIGN_AFFAIRS,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /stats_other findProducer
`This command is public`

Get a ranking of alliances or nations by their resource production

**Arguments:**

`<resources>` - [List&lt;ResourceType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> The resources to rank production of
> (A comma separated list of resource types)

`[nationList]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> Nations to include in the ranking
> (A comma separated list of nations, alliances and filters)

`[-m ignoreMilitaryUpkeep]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t ignoreTradeBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Exclude color trade bloc bonus

`[-b ignoreNationBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Exclude the new nation bonus

`[-n includeNegative]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include negative resource revenue

`[-a listByNation]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Rank by nation instead of alliances

`[-s listAverage]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Rank by average per nation instead of total per alliance

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i includeInactive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include inactive nations (2 days)


---

## /stats_other inflows
`This command is public`

List the public resource imports or exports of a nation or alliance to other nations or alliances over a period of time

**Arguments:**

`<nationOrAlliances>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<cutoffMs>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-i hideInflows]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not show inflows

`[-o hideOutflows]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not show outflows


---

## /stats_other nationRanking
`This command is public`

Rank nations by an attribute

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<attribute>` - [NationAttributeDouble](https://github.com/xdnw/locutus/wiki/Arguments#NationAttributeDouble)

> A numeric nation attribute. See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>

`[-a groupByAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r reverseOrder]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Total value instead of average per nation


---

## /stats_other radiationByTurn
`This command is public`

Create a graph of the radiation by turn

**Arguments:**

`<continents>` - [Set&lt;Continent&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetContinent)

> A comma separated list of continents, or `*`

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /stats_other recruitmentRankings
`This command is public`

Rank alliances by their new members over a timeframe

**Arguments:**

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[topX=80]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Top X alliances to show in the ranking
> (A whole number)

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_other tradepricebyday
Generate a graph of average buy and sell trade price by day

**Arguments:**

`<resources>` - [List&lt;ResourceType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`<numDays>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /stats_tier attributeTierGraph
`This command is public`

Graph the attributes of the nations of two coalitions by city count
e.g. How many nations, soldiers etc. are at each city

**Arguments:**

`<metric>` - [NationAttributeDouble](https://github.com/xdnw/locutus/wiki/Arguments#NationAttributeDouble)

> A numeric nation attribute. See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>

`<coalition1>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Compare the sum of each nation's attribute in the coalition instead of average


---

## /stats_tier cityTierGraph
`This command is public`

Generate a bar char comparing the nation at each city count (tiering) between two coalitions

**Arguments:**

`<coalition1>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_tier mmrTierGraph
`This command is public`

Generate a graph of nation military levels by city count between two coalitions

**Arguments:**

`<coalition1>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-b buildings]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Graph the average military buildings instead of units


---

## /stats_tier scoreTierGraph
`This command is public`

Generate a graph of nation counts by score between two coalitions

**Arguments:**

`<coalition1>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_tier spyTierGraph
`This command is public`

Generate a graph of spy counts by city count between two coalitions
Nations which are applicants, in vacation mode or inactive (2 days) are excluded

**Arguments:**

`<coalition1>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Graph the total spies instead of average per nation


---

## /stats_tier strengthTierGraph
`This command is public`

Generate a graph of nation military strength by score between two coalitions

**Arguments:**

`<coalition1>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a col1MMR]` - [MMRDouble](https://github.com/xdnw/locutus/wiki/Arguments#MMRDouble)

> Use the score/strength of coalition 1 nations at specific military unit levels
> (4 decimal numbers representing barracks, factory, hangar, drydock)

`[-b col2MMR]` - [MMRDouble](https://github.com/xdnw/locutus/wiki/Arguments#MMRDouble)

> Use the score/strength of coalition 2 nations at specific military unit levels
> (4 decimal numbers representing barracks, factory, hangar, drydock)

`[-c col1Infra]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Use the score of coalition 1 nations at specific average infrastructure levels
> (A decimal number)

`[-d col2Infra]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Use the score of coalition 2 nations at specific average infrastructure levels
> (A decimal number)


---

## /stats_war counterStats
View the percent times an alliance counters in-game wars

**Arguments:**

`<alliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /stats_war myloot
`This command is public`

War costs stats between two coalitions

**Arguments:**

`<coalition2>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<timeStart>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[timeEnd]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-u ignoreUnits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i ignoreInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c ignoreConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l ignoreLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l listWarIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Return a list of war ids

`[-t showWarTypes]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Return a tally of war types

`[-w allowedWarTypes]` - [Set&lt;WarType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarType)

> A comma separated list of war declaration types

`[-s allowedWarStatus]` - [Set&lt;WarStatus&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarStatus)

> A comma separated list of war statuses

`[-a allowedAttackTypes]` - [Set&lt;AttackType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetAttackType)

> A comma separated list of attack types


---

## /stats_war warCost
`This command is public`

War costs of a single war
(use warsCost for multiple wars)

**Arguments:**

`<war>` - [DBWar](https://github.com/xdnw/locutus/wiki/Arguments#DBWar)

> A war id or url

`[-u ignoreUnits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i ignoreInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c ignoreConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l ignoreLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_war warCostRanking
`This command is public`

Rank war costs between two parties

**Arguments:**

`<timeStart>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[timeEnd]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[coalition1=*]` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`[coalition2]` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`[-i excludeInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c excludeConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l excludeLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u excludeUnits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Return total war costs instead of average per war

`[-p netProfit]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Rank by net profit

`[-d damage]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Rank by damage

`[-n netTotal]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Rank by net

`[-g groupByAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Rank alliances

`[-s scalePerCity]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Scale rankings by city count

`[-kills unitKill]` - [MilitaryUnit](https://github.com/xdnw/locutus/wiki/Arguments#MilitaryUnit)

> Military unit name

`[-deaths unitLoss]` - [MilitaryUnit](https://github.com/xdnw/locutus/wiki/Arguments#MilitaryUnit)

> Military unit name

`[-attack attackType]` - [AttackType](https://github.com/xdnw/locutus/wiki/Arguments#AttackType)

> An attack type

`[-wartype allowedWarTypes]` - [Set&lt;WarType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarType)

> A comma separated list of war declaration types

`[-status allowedWarStatuses]` - [Set&lt;WarStatus&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarStatus)

> A comma separated list of war statuses

`[-attacks allowedAttacks]` - [Set&lt;AttackType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetAttackType)

> A comma separated list of attack types

`[-a onlyRankCoalition1]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r resource]` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> Rank the specific resource costs
> (The name of a resource)

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_war warRanking
`This command is public`

Rank the number of wars between two coalitions by nation or alliance
Defaults to alliance ranking

**Arguments:**

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<attackers>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<defenders>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`[-o onlyOffensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Only include offensive wars in the ranking

`[-d onlyDefensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Only include defensive wars in the ranking

`[-n normalizePerMember]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Rank the average wars per alliance member

`[-i ignore2dInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ignore inactive nations when determining alliance member counts

`[-a rankByNation]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Rank by nation instead of alliance

`[-t warType]` - [WarType](https://github.com/xdnw/locutus/wiki/Arguments#WarType)

> Only rank these war types
> (A war declaration type)

`[-s statuses]` - [Set&lt;WarStatus&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarStatus)

> Only rank wars with these statuses
> (A comma separated list of war statuses)


---

## /stats_war warStatusRankingByAA
`This command is public`

Generate ranking of war status by Alliance

**Arguments:**

`<attackers>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<defenders>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /stats_war warStatusRankingByNation
`This command is public`

Generate ranking of war status by Nation

**Arguments:**

`<attackers>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<defenders>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /stats_war warattacksbyday
`This command is public`

Display a graph of the number of attacks by the specified nations per day over a time period

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[cutoff]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> Period of time to graph
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[allowedTypes]` - [Set&lt;AttackType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetAttackType)

> Restrict to a list of attack types
> (A comma separated list of attack types)


---

## /stats_war warsCost
`This command is public`

War costs between two coalitions over a time period

**Arguments:**

`<coalition1>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<coalition2>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<timeStart>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[timeEnd]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-u ignoreUnits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i ignoreInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c ignoreConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l ignoreLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l listWarIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t showWarTypes]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-w allowedWarTypes]` - [Set&lt;WarType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarType)

> A comma separated list of war declaration types

`[-s allowedWarStatus]` - [Set&lt;WarStatus&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarStatus)

> A comma separated list of war statuses

`[-a allowedAttackTypes]` - [Set&lt;AttackType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetAttackType)

> A comma separated list of attack types


---

## /tax bracketsheet
Generate a sheet of member tax brackets and internal tax rates
`note: internal tax rate is the TAX_BASE and determines what % of their taxes is excluded from deposits`

**Arguments:**

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON,ECON_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /tax deposits
Get a sheet of a nation tax deposits over a period
If a tax base is set for the nation or alliance then only the portion within member holdings are included by default

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[baseTaxRate]` - [TaxRate](https://github.com/xdnw/locutus/wiki/Arguments#TaxRate)

> Set to 0/0 to include all taxes
> (A tax rate in the form of `money/rss`)

`[startDate]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[endDate]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /tax info
View a nation's taxability, in-game tax rate, and internal tax-rate

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /tax listBracketAuto
List the assigned taxrate if REQUIRED_TAX_BRACKET or REQUIRED_INTERNAL_TAXRATE are set
Note: this command does set nations brackets. See: `$tax setNationBracketAuto` and `$nation set taxinternalAuto` 

**Arguments:**

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { ECON_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /tax records
Get a sheet of a nation tax deposits over a period

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[startDate]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[endDate]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /tax setNationBracketAuto
Bulk set nation tax brackets as configured in the guild setting: `REQUIRED_TAX_BRACKET`

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The nations to set tax brackets for
> If not specified, all nations in the alliance will be used
> (A comma separated list of nations, alliances and filters)

`[-p ping]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ping users if their brackets are modified

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { ECON_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /test dummy
`This command is public`

Dummy command. No output

`This command has no arguments`


---

## /test embed
`This command is public`

`No description provided`

**Arguments:**

`<myInput>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /trade accept
Deposit your pending trades into your nation's holdings for this guild
The receiver must be authenticated with the bot and have bank access in an alliance
Only resources sold for $0 or food bought for cash are accepted

**Arguments:**

`<receiver>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade average
`This command is public`

Get the average trade price of resources over a period of time

**Arguments:**

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Time to average over (from today)
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /trade compareStockpileValueByDay
Generate a graph comparing market values of two resource amounts by day

**Arguments:**

`<stockpile1>` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`<stockpile2>` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`<numDays>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade findProducer
`This command is public`

Get a ranking of alliances or nations by their resource production

**Arguments:**

`<resources>` - [List&lt;ResourceType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> The resources to rank production of
> (A comma separated list of resource types)

`[nationList]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> Nations to include in the ranking
> (A comma separated list of nations, alliances and filters)

`[-m ignoreMilitaryUpkeep]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t ignoreTradeBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Exclude color trade bloc bonus

`[-b ignoreNationBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Exclude the new nation bonus

`[-n includeNegative]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include negative resource revenue

`[-a listByNation]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Rank by nation instead of alliances

`[-s listAverage]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Rank by average per nation instead of total per alliance

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i includeInactive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include inactive nations (2 days)


---

## /trade findTrader
List nations who have bought and sold the most of a resource over a period

**Arguments:**

`<type>` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[buyOrSell]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-a groupByAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Group rankings by each nation's current alliance

`[-p includeMoneyTrades]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include trades done outside of standard market prices

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade margin
`This command is public`

Get the margin between buy and sell for each resource

**Arguments:**

`[-p usePercent]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Display the margin percent instead of absolute difference


---

## /trade marginByDay
Generate a graph of average trade buy and sell margin by day

**Arguments:**

`<numDays>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[percent=true]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Use the margin percent instead of absolute difference

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade moneyTrades
`This command is public`

View an accumulation of all the net money trades a nation made, grouped by nation
Money trades are selling resources for close to $0 or buying for very large money amounts

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a addBalance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Return a deposits add command for each grouping


---

## /trade offer buy
Create a bot trade offer on discord for buying a resource

**Arguments:**

`<resource>` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`<quantity>` - [Long](https://github.com/xdnw/locutus/wiki/Arguments#Long)

> The quantity of the resource you are receiving
> (A whole number)

`[-minPPU minPPU]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The minimum price per unit you are exchanging for
> (A whole number)

`[-maxPPU maxPPU]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The maximum price per unit you are exchanging for
> (A whole number)

`[-n negotiable]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

> If prices are negotiable

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> When the offer is no longer available
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-x exchangeFor]` - [List&lt;ResourceType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> The resources you will exchange for
> (A comma separated list of resource types)

`[-p exchangePPU]` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> The equivalent price per unit you will accept for each resource
> (A comma separated list of resources and their amounts)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer buy_list
List the bot offers nations have on discord for you buying a given resource

**Arguments:**

`<youBuy>` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[youProvide=MONEY]` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[allowedTraders]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-l sortByLowestMinPrice]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Sort the offers by the lowest minimum offer price
> Comparison prices for resources are converted to weekly average cash equivalent

`[-h sortByLowestMaxPrice]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Sort the offers by the lowest maximum offer price
> Comparison prices for resources are converted to weekly average cash equivalent

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer delete
Delete one of your bot trade offers on discord

**Arguments:**

`[deleteResource]` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The resource you want to remove all your offers of
> (The name of a resource)

`[buyOrSell]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> Remove BUYING or SELLING of that resource
> (A single line of text)

`[-i deleteId]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The offer id you want to delete
> (A whole number)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer info
View the details of a bot trade offer on discord

**Arguments:**

`<offerId>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> The id of a trade offer
> (A whole number)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer my_offers
List the bot trade offers you have on discord

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer sell
Create a bot trade offer on discord for selling a resource

**Arguments:**

`<resource>` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`<quantity>` - [Long](https://github.com/xdnw/locutus/wiki/Arguments#Long)

> The quantity of the resource you are sending
> (A whole number)

`[-minPPU minPPU]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The minimum price per unit you are exchanging for
> (A whole number)

`[-maxPPU maxPPU]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The maximum price per unit you are exchanging for
> (A whole number)

`[-n negotiable]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

> If prices are negotiable

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> When the offer is no longer available
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-x exchangeFor]` - [List&lt;ResourceType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> The resources you will exchange for
> (A comma separated list of resource types)

`[-p exchangePPU]` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> The equivalent price per unit you will accept for each resource
> (A comma separated list of resources and their amounts)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer sell_list
List the bot offers nations have on discord for you selling a given resource

**Arguments:**

`<youSell>` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[youReceive=MONEY]` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[allowedTraders]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-l sortByLowestMinPrice]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Sort the offers by the lowest minimum offer price
> Comparison prices for resources are converted to weekly average cash equivalent

`[-h sortByLowestMaxPrice]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Sort the offers by the lowest maximum offer price
> Comparison prices for resources are converted to weekly average cash equivalent

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer update
Update one of your bot trade offers on discord

**Arguments:**

`<offerId>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> The id of your trade offer
> (A whole number)

`<quantity>` - [Long](https://github.com/xdnw/locutus/wiki/Arguments#Long)

> The quantity of the resource you are exchanging
> (A whole number)

`[-minPPU minPPU]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The minimum price per unit you are exchanging for
> (A whole number)

`[-maxPPU maxPPU]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The maximum price per unit you are exchanging for
> (A whole number)

`[-n negotiable]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

> If prices are negotiable

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> When the offer is no longer available
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-x exchangeFor]` - [List&lt;ResourceType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> The resources you will accept in return
> (A comma separated list of resource types)

`[-p exchangePPU]` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> The equivalent price per unit you will accept for each resource
> (A comma separated list of resources and their amounts)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade price
`This command is public`

Get the current top buy and sell price of each resource

`This command has no arguments`


---

## /trade priceByDay
Generate a graph of average buy and sell trade price by day

**Arguments:**

`<resources>` - [List&lt;ResourceType&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`<numDays>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade profit
`This command is public`

View an accumulation of all the net trades nations have made over a time period

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)


---

## /trade ranking
`This command is public`

View an accumulation of all the net trades a nation made, grouped by nation.

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-a groupByAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Group by alliance instead of nation

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /trade totalByDay
Generate a graph of average trade buy and sell total by day

**Arguments:**

`<numDays>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade trending
Generate a google sheet of the amount traded of each resource at each price point over a period of time
Credits are grouped by 10,000, food by 10, everything else is actual price

**Arguments:**

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Date to start from
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade value
`This command is public`

Show the total market value of resource amounts

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[-n normalize]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Remove negative amounts and return the scaled resource amounts of equivalent value

`[-b useBuyPrice]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Use the average buying price

`[-s useSellPrice]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Use the average selling price

`[-t convertType]` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> Show total value in a resource instead of money
> (The name of a resource)


---

## /trade volume
`This command is public`

Get the change in trade volume of each resource over a period of time

`This command has no arguments`


---

## /trade volumebyday
Generate a graph of average trade buy and sell volume by day

**Arguments:**

`<numDays>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /tradeAverageCodes
`No description provided`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /transfer bulk
Send multiple transfers to nations/alliances according to a sheet
The transfer sheet columns must be `nations` (which has the nations or alliance name/id/url), and then there must be a column named for each resource type you wish to transfer

**Arguments:**

`<sheet>` - [TransferSheet](https://github.com/xdnw/locutus/wiki/Arguments#TransferSheet)

> A google spreadsheet id or url. Must have a `nation` or `leader` column as well as the names of each resource

`<depositType>` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> A DepositType optionally with a value and a city tag

`[-n depositsAccount]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation account to deduct from
> (nation id, name or url)

`[-a useAllianceBank]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)

`[-o useOffshoreAccount]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)

`[-t taxAccount]` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> The tax account to deduct from
> (A tax id or url)

`[-ta existingTaxAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Deduct from the receiver's tax bracket account

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-m convertToMoney]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b bypassChecks]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-k key]` - [UUID](https://github.com/xdnw/locutus/wiki/Arguments#UUID)

> Universally Unique IDentifier

**Required Permissions:**

<details><summary>RolePermission(value: { ECON_WITHDRAW_SELF,ECON }, any: true, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /transfer internal alliance
Send from your alliance offshore account to another account (internal transfer)

**Arguments:**

`<amount>` - [Map&lt;ResourceType, Double&gt;\[AllianceDepositLimit\]](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-DoubleAllianceDepositLimit)

> A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance

`<receiver>` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> A nation or alliance name, url or id, or a guild id

`[receiverGuild]` - [Guild](https://github.com/xdnw/locutus/wiki/Arguments#Guild)

> The guild to send to
> Else it will use the guild of the receiver
> (A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>)

`[receiverAlliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance to send to
> Else it will use the alliance of the receiver
> (An alliance name id or url)

`[senderAlliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance to send from
> Else it will use the alliance of the sender
> (An alliance name id or url)

`[senderNation]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation to send from
> Else it will use the nation of the sender
> (nation id, name or url)

`[-f confirm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /transfer internal nation
Send from your nation's deposits) to another account (internal transfer

**Arguments:**

`<amount>` - [Map&lt;ResourceType, Double&gt;\[AllianceDepositLimit\]](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-DoubleAllianceDepositLimit)

> A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance

`<receiver>` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> A nation or alliance name, url or id, or a guild id

`[receiverGuild]` - [Guild](https://github.com/xdnw/locutus/wiki/Arguments#Guild)

> The guild to send to
> Else it will use the guild of the receiver
> (A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>)

`[receiverAlliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance to send to
> Else it will use the alliance of the receiver
> (An alliance name id or url)

`[senderAlliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance to send from
> Else it will use the alliance of the sender
> (An alliance name id or url)

`[-f confirm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /transfer offshore
Send the funds in the alliance bank to an alliance added to the `offshore` coalition in the bot
Optionally specify warchest and offshoring account

**Arguments:**

`[to]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> Offshore alliance to send funds to
> (An alliance name id or url)

`[warchest={}]` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> The amount of resources to keep in the bank
> (A comma separated list of resources and their amounts)

`[account]` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> The account to offshore with (defaults to the sender alliance)
> (A nation or alliance name, url or id, or a guild id)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER,ECON,ECON_STAFF }, any: true, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>HasOffshore(value: {  })</summary><p>Must be used in a Guild with a valid Locutus managed offshore setup</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /transfer raws
Disburse raw resources needed to operate cities

**Arguments:**

`<nationList>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`<daysDefault>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> Days of operation to send
> (A decimal number)

`[depositType=#tax]` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> The transfer note
> Use `#IGNORE` to not deduct from deposits
> (A DepositType optionally with a value and a city tag)

`[-d noDailyCash]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not send money below the daily login bonus

`[-c noCash]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not send ANY money

`[-n depositsAccount]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation account to deduct from
> (nation id, name or url)

`[-a useAllianceBank]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)

`[-o useOffshoreAccount]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)

`[-t taxAccount]` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> The tax account to deduct from
> (A tax id or url)

`[-ta existingTaxAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Deduct from the receiver's tax bracket account

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-m convertToMoney]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Have the transfer valued as cash in nation holdings

`[-b bypassChecks]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON_WITHDRAW_SELF,ECON }, any: true, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /transfer resources
Transfer from the alliance bank (alliance deposits)

**Arguments:**

`<receiver>` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`<transfer>` - [Map&lt;ResourceType, Double&gt;\[AllianceDepositLimit\]](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-DoubleAllianceDepositLimit)

> A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance

`<depositType>` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> A DepositType optionally with a value and a city tag

`[-n nationAccount]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation account to deduct from
> (nation id, name or url)

`[-a senderAlliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)

`[-o allianceAccount]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)

`[-t taxAccount]` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> The tax account to deduct from
> (A tax id or url)

`[-ta existingTaxAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Deduct from the receiver's tax bracket account

`[-m onlyMissingFunds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Only send funds the receiver is lacking from the amount

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-g token]` - [UUID](https://github.com/xdnw/locutus/wiki/Arguments#UUID)

> Universally Unique IDentifier

`[-c convertCash]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Transfer valued at cash equivalent in nation holdings

`[-b bypassChecks]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON,ECON_WITHDRAW_SELF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /transfer self
Withdraw from the alliance bank (your deposits)

**Arguments:**

`<transfer>` - [Map&lt;ResourceType, Double&gt;\[NationDepositLimit\]](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-DoubleNationDepositLimit)

> A comma separated list of resources and their amounts, which will be restricted by an nations's account balance

`[depositType=#deposit]` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> A DepositType optionally with a value and a city tag

`[-n depositsAccount]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation account to deduct from
> (nation id, name or url)

`[-a useAllianceBank]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)

`[-o useOffshoreAccount]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)

`[-t taxAccount]` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> The tax account to deduct from
> (A tax id or url)

`[-ta existingTaxAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Deduct from the receiver's tax bracket account

`[-m onlyMissingFunds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Only send funds the receiver is lacking from the amount

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-g token]` - [UUID](https://github.com/xdnw/locutus/wiki/Arguments#UUID)

> Universally Unique IDentifier

`[-c convertCash]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Transfer valued at cash equivalent in nation holdings

`[-b bypassChecks]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON_WITHDRAW_SELF,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /transfer warchest
Transfer the missing resource amounts per city to a list of nations

**Arguments:**

`<nations>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`<resourcesPerCity>` - [Map&lt;ResourceType, Double&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> The resources each nation needs for each city
> Only resources they are missing is sent
> (A comma separated list of resources and their amounts)

`[note]` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> The transfer note to use
> Defaults to `#WARCHEST`
> (A DepositType optionally with a value and a city tag)

`[-s skipStockpile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not check nation stockpile
> Sends the full amount of resources to each nation

`[-n depositsAccount]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation account to deduct from
> (nation id, name or url)

`[-a useAllianceBank]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)

`[-o useOffshoreAccount]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)

`[-t taxAccount]` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> The tax account to deduct from
> (A tax id or url)

`[-ta existingTaxAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Deduct from the receiver's tax bracket account

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-m convertToMoney]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Have the transfer valued as cash in nation holdings

`[-b bypassChecks]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { ECON,ECON_WITHDRAW_SELF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>HasOffshore(value: {  })</summary><p>Must be used in a Guild with a valid Locutus managed offshore setup</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /treaty approve
Approve a pending treaty from an alliance

**Arguments:**

`<senders>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> Alliance that sent the treaty
> (A comma separated list of alliances)

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { FOREIGN_AFFAIRS }, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /treaty cancel
Cancel a treaty in-game

**Arguments:**

`<senders>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> The other alliance the treaty is with
> (A comma separated list of alliances)

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { FOREIGN_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /treaty list
`This command is public`

List the treaties of the provided alliances
Note: If you have the FORIEGN_AFFAIRS role you can view the pending treaties of your own alliance from its guild

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances


---

## /treaty send
Send a treaty to an alliance

**Arguments:**

`<receiver>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> Alliance to send treaty to
> (An alliance name id or url)

`<type>` - [TreatyType](https://github.com/xdnw/locutus/wiki/Arguments#TreatyType)

> An in-game treaty type

`<days>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[message]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { FOREIGN_AFFAIRS }, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /unit cost
`This command is public`

Get the cost of military units and their upkeep

**Arguments:**

`<units>` - [Map&lt;MilitaryUnit, Long&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapMilitaryUnit-Long)

> A comma separated list of units and their amounts

`[wartime]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

> Show the upkeep during war time


---

## /unit history
`This command is public`

Get the military unit count history (dates/times) for a nation

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<unit>` - [MilitaryUnit](https://github.com/xdnw/locutus/wiki/Arguments#MilitaryUnit)

> Military unit name

`[-p page]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number


---

## /unregister
`This command is public`

Unregister a nation to a discord user

**Arguments:**

`[nation=%user%]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /war blockade cancelRequest
Cancel your requests to have your blockades broken

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war blockade find
Find nations blockading your allies
Allies with requests to have their blockade lifted are prioritized

**Arguments:**

`[allies]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The nations to check for blockades
> (A comma separated list of nations, alliances and filters)

`[targets=*]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The list of enemies to check blockading
> Defaults to all nations
> (A comma separated list of nations, alliances and filters)

`[-s myShips]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The number of ships used to break the blockade
> Defaults to your current number of ships
> (A whole number)

`[-r numResults=5]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war blockade request
Request your blockade be broken within a specific timeframe
e.g. `$war blockade request diff:4day note:i am low on warchest`

**Arguments:**

`<diff>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`<note>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war canIBeige
List your wars you are allowed to beige
As set by this guild's configured beige policy: `ALLOWED_BEIGE_REASONS`

**Arguments:**

`[nation]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> The nation which is beiging
> Defaults to your own nation
> (nation id, name or url)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war card
`This command is public`

Show a war card embed on discord for a war by id

**Arguments:**

`<warId>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /war counter auto
Auto generate counters
Add `-p` to ping users that are added
Add `-a` to skip adding users
Add `-m` to send standard counter messages

**Arguments:**

`<enemy>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[attackers]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Nations to counter with
> Default: This guild's alliance nations
> (A comma separated list of nations, alliances and filters)

`[max=3]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Max number of nations to counter with
> (A whole number)

`[-p pingMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ping the countering nations on discord

`[-a skipAddMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not add countering nations to a war room for the enemy

`[-m sendMail]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Send counter message ingame to the nations countering

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war counter nation
Get a list of nations to counter an enemy
Add `-o` to ignore nations with 5 offensive slots
Add `-w` to filter out weak attackers
Add `-a` to only list active nations (past hour)

**Arguments:**

`<target>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[counterWith]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Nations to counter with
> Default: This guild's alliance nations
> (A comma separated list of nations, alliances and filters)

`[-o allowAttackersWithMaxOffensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Show counters from nations at max offensive wars
> i.e. They can counter when they finish a war

`[-w filterWeak]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Remove countering nations weaker than the enemy

`[-a onlyActive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Remove countering nations that are inactive (2 days)

`[-d requireDiscord]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Remove countering nations NOT registered with Locutus

`[-p ping]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include the discord mention of countering nations

`[-s allowSameAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include counters from the same alliance as the defender

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war counter sheet
Generate a sheet with a list of nations attacking `allies`
(Defaults to those attacking allies)
Please still check the war history in case it is not valid to counter (and add a note to the note column indicating such)
Add `-a` to filter out applicants
Add `-i` to filter out inactive members
Add `-e` to include enemies not attacking

**Arguments:**

`[enemyFilter]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Only include these attackers
> (A comma separated list of nations, alliances and filters)

`[allies]` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> Show attackers against these alliances
> (A comma separated list of alliances)

`[-a excludeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Exclude applicants

`[-i excludeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Exclude inactive nations (3.4 days)

`[-e includeAllEnemies]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include enemies not attacking

`[-s sheetUrl]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war counter stats
View the percent times an alliance counters in-game wars

**Arguments:**

`<alliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war counter url
Get a list of nations to counter a war
Add `-o` to ignore nations with 5 offensive slots
Add `-w` to filter out weak attackers
Add `-a` to only list active nations (past hour)

**Arguments:**

`<war>` - [DBWar](https://github.com/xdnw/locutus/wiki/Arguments#DBWar)

> A war id or url

`[counterWith]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Nations to counter with
> Default: This guild's alliance nations
> (A comma separated list of nations, alliances and filters)

`[-o allowAttackersWithMaxOffensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Show counters from nations at max offensive wars
> i.e. They can counter when they finish a war

`[-w filterWeak]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Remove countering nations weaker than the enemy

`[-a onlyActive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Remove countering nations that are inactive (2 days)

`[-d requireDiscord]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Remove countering nations NOT registered with Locutus

`[-p ping]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include the discord mention of countering nations

`[-s allowSameAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include counters from the same alliance as the defender

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war dnr
`This command is public`

Check if declaring war on a nation is allowed by the guild's Do Not Raid (DNR) settings

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /war find blitztargets
Generate a list of possible alliance blitz targets (for practice)
Target alliances are sorted by free war slots

**Arguments:**

`<topX>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Exclude the top X alliances (by active nation score)
> (A whole number)

`[-p page]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war find damage
Find a high infrastructure target
optional alliance and sorting (default: active nations, sorted by damage stimate).
	To see a list of coalitions, use `$coalition list`.
	Damage estimate is based on attacks you can perform (i.e. if you are stronger or have the project for missiles/nukes), and chance of success

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-a includeApps]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include targets which are applicants

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include targets which are inactive

`[-w filterWeak]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Remove nations with stronger ground than you

`[-n noNavy]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Only include enemies with no navy

`[-m targetMeanInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Sort results by average infrastructure instead of damage estimate

`[-c targetCityMax]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Sort results by top city infrastructure instead of damage estimate

`[-b includeBeige]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include targets currently on beige

`[-d resultsInDm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s warRange]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Score to search for targets within war range of
> Defaults to your score
> (A decimal number)

`[-n relativeNavalStrength]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Exclude targets with ships equal to this multiple relative to yours
> i.e. `1.0` would be nations with ships equal or less than yours
> (A decimal number)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war find enemy
Find a war target that you can hit
Defaults to `enemies` coalition

**Arguments:**

`[targets=~enemies]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[numResults=8]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[-r attackerScore]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Score to search for targets within war range of
> Defaults to your score
> (A decimal number)

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include inactive nations in the search
> Defaults to false

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include applicants in the search
> Defaults to false

`[-p onlyPriority]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Only list targets with offensive wars they are winning

`[-w onlyWeak]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Only list targets weaker than you

`[-e onlyEasy]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Sort by easiest targets

`[-c onlyLessCities]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Only list targets with less cities than you

`[-d resultsInDm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Return results in direct message

`[-s includeStrong]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include nations much stronger than you in the search
> Defaults to false

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war find raid
Find raid targets

**Arguments:**

`[targets=*,#position<=1]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-r numResults=5]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-a activeTimeCutoff]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-w weakground]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b beigeTurns]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-v vmTurns]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-n nationScore]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-s defensiveSlots]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-d ignoreDNR]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l ignoreBankLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c ignoreCityRevenue]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war find unblockade
Find nations blockading your allies
Allies with requests to have their blockade lifted are prioritized

**Arguments:**

`[allies]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The nations to check for blockades
> (A comma separated list of nations, alliances and filters)

`[targets=*]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The list of enemies to check blockading
> Defaults to all nations
> (A comma separated list of nations, alliances and filters)

`[-s myShips]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The number of ships used to break the blockade
> Defaults to your current number of ships
> (A whole number)

`[-r numResults=5]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war find unprotected
Find nations who aren't protected, or are in an alliance unable to provide suitable counters
Not suitable if you have no military

**Arguments:**

`<targets>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-r numResults=10]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-d ignoreDNR]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ignore the configured Do Not Raid list

`[-a includeAllies]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include allies for finding suitable counters

`[-n nationsToBlitzWith]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The nations attacking
> Defaults to your nation
> (A comma separated list of nations, alliances and filters)

`[-s maxRelativeTargetStrength=1.2]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> The maximum allowed military strength of the target nation relative to you
> (A decimal number)

`[-c maxRelativeCounterStrength=1.2]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> The maximum allowed military strength of counters relative to you
> (A decimal number)

`[-w withinAllAttackersRange]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Only list targets within range of ALL attackers

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war info
`This command is public`

Show war info for a nation

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /war room create
Create a war room
Add `-p` to ping users that are added
Add `-a` to skip adding users
Add `-f` to force create channels (if checks fail)
Add `-m` to send standard counter messages

**Arguments:**

`<enemy>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<attackers>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Nations to counter with
> Default: This guild's alliance nations
> (A comma separated list of nations, alliances and filters)

`[max=3]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Max number of nations to counter with
> (A whole number)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-w excludeWeakAttackers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Remove countering nations weaker than the enemy

`[-d requireDiscord]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Remove countering nations NOT registered with Locutus

`[-o allowAttackersWithMaxOffensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Show counters from nations at max offensive wars
> i.e. They can counter when they finish a war

`[-p pingMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Ping the countering nations on discord

`[-a skipAddMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Do not add countering nations to a war room for the enemy

`[-m sendMail]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Send counter message ingame to the nations countering

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war room from_sheet
Create war rooms from a blitz sheet

**Arguments:**

`<blitzSheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[customMessage]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> Custom message to send in each created war room
> (A single line of text)

`[-c addCounterMessage]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If the default counter message should be sent

`[-p ping]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If the added member should be pinged in the channel

`[-m addMember]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If the member should be added to the war room

`[-a allowedNations]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The nations from the blitz sheet to create war rooms for
> Defaults to everyone
> (A comma separated list of nations, alliances and filters)

`[-h headerRow]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> The row the blitz sheet header is one
> Defaults to first row
> (A whole number)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war room pin
Update the pin in the current war room channel

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war room setCategory
Run this command in a war room to assign it to a category
`$war room setcategory category:raid`

**Arguments:**

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> The category to move this channel to
> (A discord category name or mention)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war room sort
Sorts the war rooms into the correct discord category
e.g. `warcat-c1-10`

`This command has no arguments`

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war sheet ReimburseByNation
Generate csv of war cost by nation between alliances (for reimbursement)
Filters out wars where nations did not perform actions

**Arguments:**

`<allies>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> The alliances with nations you want to reimburse
> (A comma separated list of alliances)

`<enemies>` - [Set&lt;DBAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> The enemies during the conflict
> (A comma separated list of alliances)

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Starting time of the conflict
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`<removeWarsWithNoDefenderActions>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> If wars with no actions by the defender should NOT be reimbursed

**Required Permissions:**

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war sheet blitzSheet
Generates a a blitz sheet
A blitz sheet contains a list of defenders (left column) and auto assigns attackers (right columns)
Note: If the blitz sheet generated has a lot of city updeclares or unslotted enemies it is recommended to go through and remove low priority defenders
- Low priority could be enemies without a recent offensive war, inactive, low military, or poor activity
- Example defNations: `~enemies,#position>1,#active_m<4880,#dayssincelastoffensive>200,#dayssince3consecutivelogins>120,#aircraftpct<0.8,#tankpct<=0.6`Note: To avoid updeclares enable `onlyEasyTargets`

**Arguments:**

`<attNations>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> Nations that should be used for the attackers
> It is recommended to use a google sheet of the attackers available
> (A comma separated list of nations, alliances and filters)

`<defNations>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> Nations that should be used for the defenders
> It is recommended to use a google sheet of the priority defenders (unless you are sure you can hit every nation)
> (A comma separated list of nations, alliances and filters)

`[maxOff=3]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> How many offensive slots a nation can have (defaults to 3)
> (A whole number)

`[sameAAPriority=0]` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> Value between 0 and 1 to prioritize assigning a target to nations in the same alliance
> Default: 0
> (A decimal number)

`[sameActivityPriority=0]` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> Value between 0 and 1 to prioritize assigning targets to nations with similar activity patterns
> Recommended not to use if you know who is attacking
> (A decimal number)

`[turn=-1]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> The turn in the day (between 0 and 11) when you expect the blitz to happen
> (A whole number)

`[attActivity=0]` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A value between 0 and 1 to filter out attackers below this level of daily activity (default: 0, which is 0%)
> Recommend using if you did not provide a sheet of attackers
> (A decimal number)

`[defActivity=0]` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A value between 0 and 1 to filter out defenders below this level of activity (default: 0)
> Recommend using if you did not provide a sheet of defenders
> (A decimal number)

`[-w processActiveWars=true]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Factor in existing wars of attackers and defenders
> i.e. To determine slots available and nation strength

`[-e onlyEasyTargets]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Only assign down declares

`[-c maxCityRatio]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Maximum ratio of defender cities to attacker
> e.g. A value of 1.5 means defenders can have 1.5x more cities than the attacker
> (A decimal number)

`[-g maxGroundRatio]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Maximum ratio of defender ground strength to attacker
> e.g. A value of 1.5 means defenders can have 1.5x more ground strength than the attacker
> (A decimal number)

`[-a maxAirRatio]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> Maximum ratio of defender aircraft to attacker
> e.g. A value of 1.5 means defenders can have 1.5x more aircraft than the attacker
> (A decimal number)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war sheet costByResource
Transfer sheet of war cost (for each nation) broken down by resource type
Useful to see costs incurred by fighting for each nation, to plan for future wars, or to help with reimbursement

**Arguments:**

`<attackers>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<defenders>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-c excludeConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i excludeInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l excludeLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u excludeUnitCost]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-g includeGray]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include nations on the gray color bloc

`[-d includeDefensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Include defensive wars

`[-n normalizePerCity]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Use the average cost per city

`[-w normalizePerWar]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Use the average cost per war

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war sheet costSheet
War cost (for each nation) broken down by war type

**Arguments:**

`<attackers>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<defenders>` - [Set&lt;NationOrAlliance&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-c excludeConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i excludeInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l excludeLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u excludeUnitCost]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n normalizePerCity]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> Average the cost by the nation's city count

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war sheet validate
Run checks on a blitz sheet
Check that all nations are in range of their blitz targets, are still in the alliance and have no more than the provided number of offensive wars

**Arguments:**

`<sheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[maxWars=3]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> Max wars per attacker
> (A whole number)

`[nationsFilter=*]` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> Only allow attacking these nations
> (A comma separated list of nations, alliances and filters)

`[-h headerRow]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> Which row of the sheet has the header
> Default: 1st row
> (A whole number)

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war sheet warSheet
Generate a sheet of active wars between two coalitions (allies, enemies)
Add `-i` to list concluded wars

**Arguments:**

`<allies>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<enemies>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[cutoff=5d]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> Cutoff date for wars (default 5 days ago)
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-i includeConcludedWars]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheetId]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

**Required Permissions:**

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /web grants
`No description provided`

**Arguments:**

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

**Required Permissions:**

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /who
`This command is public`

Get detailed information about a nation
Nation argument can be nation name, id, link, or discord tag
e.g. `$who @borg`

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> The nations to get info about
> (A comma separated list of nations, alliances and filters)

`[sortBy]` - [NationPlaceholder](https://github.com/xdnw/locutus/wiki/Arguments#NationPlaceholder)

> Sort any listed nations by this attribute
> (See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>)

`[-l list]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List the nations instead of just providing a summary

`[-a listAlliances]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List the alliances of the provided nation

`[-r listRawUserIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List the discord user ids of each nation

`[-m listMentions]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List the discord user mentions of each nation

`[-i listInfo]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List paginated info of each nation

`[-c listChannels]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

> List all interview channels of each nation

`[-p page]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number


---

