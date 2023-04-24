## /admin apiUsageStats
`No description provided`

### Arguments:

`<cached>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin clear_deleted_coalition_entries
Remove deleted alliances or guilds from a coalition
Note: Do not remove deleted offshores or banks if you want to use their previous transactions in deposit calculations

### Arguments:

`<coalition>` - [Coalition](https://github.com/xdnw/locutus/wiki/Arguments#Coalition)

> One of the default Locutus coalition names

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin displayGuildPerms
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin dm
`No description provided`

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<message>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin importEmoji
Import all emojis from another guild

### Arguments:

`<guild>` - [Guild](https://github.com/xdnw/locutus/wiki/Arguments#Guild)

> A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin importGuildKeys
Check if current api keys are valid

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin leaveServer
`No description provided`

### Arguments:

`<guildId>` - [long](https://github.com/xdnw/locutus/wiki/Arguments#long)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin listAuthenticated
List users in the guild that have provided login credentials to locutus

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin listExpiredGuilds
`No description provided`

### Arguments:

`<checkMessages>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin listExpiredOffshores
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin listGuildOwners
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin listGuildPerms
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin list_login_times
`This command is public`

Generate a sheet of recorded login times for a set of nations within a time range

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url


---

## /admin msgInfo
View a list of reactions on a message sent by or mentioning Locutus

### Arguments:

`<message>` - [Message](https://github.com/xdnw/locutus/wiki/Arguments#Message)

> A discord message url

`[-i useIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin rootApiUsageStats
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin stop
`No description provided`

### Arguments:

`<save>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync discord
Pull registered nations from locutus
(or a provided url)

### Arguments:

`[url]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncBanks
`No description provided`

### Arguments:

`[alliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[timestamp]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncBlockades
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncCities
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncInfraLand
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncLootFromAttacks
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncMetrics
`No description provided`

### Arguments:

`[topX=80]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncNations
`No description provided`

### Arguments:

`[nations]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncReferrals
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncforum
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync syncinterviews
Force an update of all interview channels and print the results

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin sync treasures
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin testAlert
`No description provided`

### Arguments:

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /admin validateAPIKeys
Check if current api keys are valid

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alerts beige beigeAlert
Set a reminder for when a nation leaves beige or VM

### Arguments:

`<targets>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[requiredLoot]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-s allowOutOfScore]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>CoalitionPermission(value: RAIDPERMS)</summary><p>Must be run in a guild added to a coalition by the bot developer</p></details>
<details><summary>RolePermission(value: { BEIGE_ALERT })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alerts beige beigeAlertMode
Set the types of nations to receive automatic beige alerts for

### Arguments:

`<mode>` - [BeigeAlertMode](https://github.com/xdnw/locutus/wiki/Arguments#BeigeAlertMode)

> A mode for receiving alerts when a nation leaves beige

#### Required Permissions: 

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>CoalitionPermission(value: RAIDPERMS)</summary><p>Must be run in a guild added to a coalition by the bot developer</p></details>

---

## /alerts beige beigeAlertOptOut
Opt out of beige alerts

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alerts beige beigeAlertRequiredLoot
Set the required amount of loot for automatic beige alerts
Defaults to $15m

### Arguments:

`<requiredLoot>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

#### Required Permissions: 

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>CoalitionPermission(value: RAIDPERMS)</summary><p>Must be run in a guild added to a coalition by the bot developer</p></details>

---

## /alerts beige beigeAlertRequiredStatus
Only get the automatic beige alerts if you have the online status on discord
Note: You will still receive alerts for targets you have subscribed to via `$alerts beige beigereminders`

### Arguments:

`<status>` - [BeigeAlertRequiredStatus](https://github.com/xdnw/locutus/wiki/Arguments#BeigeAlertRequiredStatus)

> A discord status for receiving alerts when a nation leaves beige

#### Required Permissions: 

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>CoalitionPermission(value: RAIDPERMS)</summary><p>Must be run in a guild added to a coalition by the bot developer</p></details>

---

## /alerts beige beigeReminders
List your current beige reminders

`This command has no arguments`

#### Required Permissions: 

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>CoalitionPermission(value: RAIDPERMS)</summary><p>Must be run in a guild added to a coalition by the bot developer</p></details>

---

## /alerts beige removeBeigeReminder
`This command is public`

Remove your beige reminders

### Arguments:

`<nationsToRemove>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters


---

## /alerts beige setBeigeAlertScoreLeeway
Allow receiving automatic beige alerts a certain nation score below your current war range

### Arguments:

`<scoreLeeway>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

#### Required Permissions: 

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>CoalitionPermission(value: RAIDPERMS)</summary><p>Must be run in a guild added to a coalition by the bot developer</p></details>

---

## /alerts login
`This command is public`

Get an alert on discord when a target logs in within the next 5 days
Useful if you want to know when they might defeat you in war or perform an attack

### Arguments:

`<target>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-w doNotRequireWar]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /alerts trade margin
Create an alert for specific differences between buy and sell prices for in-game resource trades

### Arguments:

`<resources>` - [List&lt;[ResourceType](#ResourceType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`<aboveOrBelow>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<ppu>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<duration>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /alerts trade mistrade
Create an alert when an in-game trade for a resource is past the top price point of the opposite buy or sell offer

### Arguments:

`<resources>` - [List&lt;[ResourceType](#ResourceType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`<aboveOrBelow>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<ppu>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<duration>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /alerts trade no_offers
Create an alert when there are no standing offers for resources in-game

### Arguments:

`<resources>` - [List&lt;[ResourceType](#ResourceType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`<duration>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /alerts trade price
Create an alert when an in-game trade for a resource at an absolute price point

### Arguments:

`<resource>` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`<buyOrSell>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<aboveOrBelow>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<ppu>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<duration>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { TRADE_ALERT })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /alerts trade undercut
Create an alert when a top offer you have in-game is undercut by another nation

### Arguments:

`<resources>` - [List&lt;[ResourceType](#ResourceType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`<buyOrSell>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<duration>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /alliance cost
`This command is public`

Get the value of nations including their cities, projects and units

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-u update]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /alliance departures
`This command is public`

List the alliance rank changes of a nation or alliance members

### Arguments:

`<nationOrAlliance>` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`[time]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[filter]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-a ignoreInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-v ignoreVM]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-m ignoreMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i listIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /alliance edit
Edit an attribute of your in-game alliance
Attributes match the in-game fields and are case sensitive
Run the command without arguments to get a list of attributes

### Arguments:

`<alliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[attribute]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[value]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alliance listAllianceMembers
List all in-game alliance members

### Arguments:

`<page>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

#### Required Permissions: 

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /alliance markAsOffshore
`This command is public`

Mark an alliance as the offshore of another

### Arguments:

`<offshore>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`<parent>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url


---

## /alliance revenue
`This command is public`

Get the revenue of nations or alliances

### Arguments:

`<nations>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-t includeUntaxable]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b excludeNationBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /alliance sheets sheet
Create a sheet of alliances with customized columns
See <https://github.com/xdnw/locutus/wiki/Nation-Filters> for a list of placeholders

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<columns>` - [List&lt;[String](#String)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> Multiple words or text separated by spaces

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM,INTERNAL_AFFAIRS,ECON,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /alliance sheets stockpileSheet
List all nations in the alliance and their in-game resource stockpile

### Arguments:

`[nationFilter]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-n normalize]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e onlyShowExcess]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON_STAFF,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /alliance sheets warchestSheet
Get a sheet of members and their saved up warchest (can include deposits and potential revenue)

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-c perCityWarchest]` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[-g includeGrants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n doNotNormalizeDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d ignoreDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e ignoreStockpileInExcess]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r includeRevenueDays]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON_STAFF,ECON,MILCOM,MILCOM_NO_PINGS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /alliance stats allianceMetricsAB
`This command is public`

Graph an alliance metric over time for two coalitions

### Arguments:

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<coalition1>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<coalition2>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## /alliance stats allianceMetricsCompareByTurn
`This command is public`

Graph an alliance metric over time for a coalition

### Arguments:

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<alliances>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## /alliance stats allianceNationsSheet
Create a google sheet of nations, grouped by alliance, with the specified columns
Prefix a column with `avg:` to force an average
Prefix a column with `total:` to force a total

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<columns>` - [List&lt;[String](#String)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> Multiple words or text separated by spaces

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-t useTotal]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON,MILCOM,FOREIGN_AFFAIRS,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alliance stats counterStats
View the percent times an alliance counters in-game wars

### Arguments:

`<alliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alliance stats metricsByTurn
`This command is public`

Graph an alliance metric over time for a coalition

### Arguments:

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<coalition>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## /alliance stats ranking
`This command is public`

Rank alliances by a metric

### Arguments:

`<alliances>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`[-r reverseOrder]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /alliance stats rankingTime
`This command is public`

Rank alliances by a metric over a specified time period

### Arguments:

`<alliances>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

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

### Arguments:

`<nationOrAlliance>` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /alliance treaty approve
Approve a pending treaty from an alliance

### Arguments:

`<senders>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

#### Required Permissions: 

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { FOREIGN_AFFAIRS }, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alliance treaty cancel
`No description provided`

### Arguments:

`<senders>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

#### Required Permissions: 

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { FOREIGN_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /alliance treaty list
`This command is public`

List the treaties of the provided alliances
Note: If you have the FORIEGN_AFFAIRS role you can view the pending treaties of your own alliance from its guild

### Arguments:

`<alliances>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances


---

## /alliance treaty send
Send a treaty to an alliance

### Arguments:

`<receiver>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`<type>` - [TreatyType](https://github.com/xdnw/locutus/wiki/Arguments#TreatyType)

> An in-game treaty type

`<days>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[message]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

#### Required Permissions: 

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { FOREIGN_AFFAIRS }, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /announcement archive
Set the archive status of a Locutus announcement

### Arguments:

`<announcementId>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[archive]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,MILCOM,ADMIN,FOREIGN_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /announcement create
Send an announcement to multiple nations, with random variations for each receiver


### Arguments:

`<sendTo>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`<subject>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<announcement>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<replacements>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-v requiredVariation=0]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-r requiredDepth=0]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-s seed]` - [Long](https://github.com/xdnw/locutus/wiki/Arguments#Long)

> A whole number

`[-m sendMail]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d sendDM]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>HasApi()</summary><p>Must be used in a guild with a valid API_KEY configured</p></details>

---

## /announcement read
Mark an announcement by Locutus as read/unread

### Arguments:

`<ann_id>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[markRead]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /audit hasNotBoughtSpies
Returns the audit excerpt and lists nations who have not bought spies

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /audit run
Generate an audit report of a list of nations

### Arguments:

`<nationList>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[audits]` - [Set&lt;[AuditType](#AuditType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetAuditType)

> A comma separated list of audit types

`[-u pingUser]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-m mailResults]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c postInInterviewChannels]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s skipUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /bank escrow approve
`No description provided`

### Arguments:

`<receiver>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<deposits>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`<escrowed>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

#### Required Permissions: 

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>RolePermission(value: { ECON_STAFF,ECON,ECON_GRANT_SELF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /bank escrow create
Queue funds to be sent (with approval) when the receiver's blockade lifts

### Arguments:

`<receiver>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<resources>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`<expireAfter>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-t topUp]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>HasOffshore(value: {  })</summary><p>Must be used in a Guild with a valid Locutus managed offshore setup</p></details>

---

## /bank escrow disburse
Queue funds to be disbursed when your blockade lifts

### Arguments:

`<receiver>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<days>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<expireAfter>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>HasOffshore(value: {  })</summary><p>Must be used in a Guild with a valid Locutus managed offshore setup</p></details>

---

## /bank limits setTransferLimit
Set the withdrawal limit (per interval) of a banker

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<limit>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /bank records
Get a sheet of a nation or alliances transactions (excluding taxes)

### Arguments:

`<nationOrAllianceOrGuild>` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> A nation or alliance name, url or id, or a guild id

`[timeframe=%epoch%]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[useTaxBase=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[useOffset=true]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-o onlyOffshoreTransfers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /bank stats inflows
`This command is public`

List the public resource imports or exports of a nation or alliance to other nations or alliances over a period of time

### Arguments:

`<nationOrAlliances>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<cutoffMs>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-i hideInflows]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-o hideOutflows]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /bank stats weeklyInterest
`This command is public`

Calculate weekly interest payments for a loan

### Arguments:

`<amount>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

`<pct>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

`<weeks>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /bank unlockTransfers
Unlock transfers for an alliance or guild using this guild as an offshore
Accounts are automatically locked if there is an error accessing the api, a game captcha, or if an admin of the account is banned in-game
Only locks from game bans persist across restarts

### Arguments:

`<alliance>` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> A nation or alliance name, url or id, or a guild id

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /baseball baseBallChallengeInflow
`This command is public`

List the baseball wager inflows for a nation id

### Arguments:

`<nationId>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[dateSince=timestamp:0]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /baseball baseballChallengeEarningsRanking
`This command is public`

Rank of nations by challenge baseball game earnings

### Arguments:

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a byAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /baseball baseballChallengeRanking
`This command is public`

Rank of nations by number of challenge baseball games

### Arguments:

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a byAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /baseball baseballEarningsRanking
`This command is public`

Rank of nations by challenge baseball game earnings

### Arguments:

`<date>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a byAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /baseball baseballRanking
`This command is public`

Rank of nations by number of challenge baseball games from a specified date

### Arguments:

`<date>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a byAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /build add
Add a build to a category with the specified city ranges

### Arguments:

`<category>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<ranges>` - [CityRanges](https://github.com/xdnw/locutus/wiki/Arguments#CityRanges)

> A range of city counts (inclusive)

`<build>` - [CityBuild](https://github.com/xdnw/locutus/wiki/Arguments#CityBuild)

> City build json or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /build assign
Have the bot provide a pre set build based on city count

### Arguments:

`<category>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[nation=%user%]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[cities]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /build delete
Delete a build registered in a specific category with the provided min-cities

### Arguments:

`<category>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<minCities>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /build get
Print the current city builds being used by a nation

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /build listall
List the currently set build categories

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel channelMembers
List members who can see a discord channel

### Arguments:

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,ADMIN }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel close current
Close a war room, interview or embassy discord channel

### Arguments:

`[-f forceDelete]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,MILCOM,ECON,ECON_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel close inactive
Close inactive channels in a category

### Arguments:

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

`<age>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF,INTERNAL_AFFAIRS,ECON_STAFF,ECON,MILCOM,MILCOM_NO_PINGS,FOREIGN_AFFAIRS,FOREIGN_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel count
list channels

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel create
`This command is public`

Create a channel with name in a specified category and ping the specified roles upon creation.

### Arguments:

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

### Arguments:

`<channel>` - [MessageChannel](https://github.com/xdnw/locutus/wiki/Arguments#MessageChannel)

> A discord channel name or mention

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel delete inaccessible
`No description provided`

### Arguments:

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel delete inactive
Purge a category's channels older than the time specified

### Arguments:

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel memberChannels
List discord channels a member has access to

### Arguments:

`<member>` - [Member](https://github.com/xdnw/locutus/wiki/Arguments#Member)

> A discord user mention, or if a nation name, id or url if they are registered

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,ADMIN }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel members
List all guild channels and what members have access to each

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel move Down
Move a discord channel down 1 position

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel move Up
Move a discord channel up 1 position

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel open
Move an interview channel from the `interview-archive` category

### Arguments:

`[category]` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel permissions
Modify the permissions for a list of nations in a channel.

### Arguments:

`<channel>` - [TextChannel](https://github.com/xdnw/locutus/wiki/Arguments#TextChannel)

> A discord guild channel name or mention

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<permission>` - [Permission](https://github.com/xdnw/locutus/wiki/Arguments#Permission)

> A discord role permission

`[-n negate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r removeOthers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l listChanges]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p pingAddedUsers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /channel setCategory
Set the category for a discord channel

### Arguments:

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /city cost
`This command is public`

Calculate the costs of purchasing cities (from current to max)

### Arguments:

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
Generate an optimal build json for a city

### Arguments:

`<build>` - [CityBuild](https://github.com/xdnw/locutus/wiki/Arguments#CityBuild)

> City build json or url

`[days]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-x buildMMR]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-a age]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-i infra]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-b baseReducedInfra]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-l land]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-d diseaseCap]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-c crimeCap]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-p minPopulation]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-r radiation]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-t taxRate]` - [TaxRate](https://github.com/xdnw/locutus/wiki/Arguments#TaxRate)

> A tax rate in the form of `money/rss`

`[-u useRawsForManu]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-w writePlaintext]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n nationalProjects]` - [Set&lt;[Project](#Project)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetProject)

> A comma separated list of alliance projects

`[-m moneyPositive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-g geographicContinent]` - [Continent](https://github.com/xdnw/locutus/wiki/Arguments#Continent)

> Continent name

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /city revenue
`This command is public`

Get the revenue of a city or build json

### Arguments:

`<city>` - [CityBuild](https://github.com/xdnw/locutus/wiki/Arguments#CityBuild)

> City build json or url

`[nation=%user%]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-b excludeNationBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /coalition add
Add alliances to an existing coalition
Note: Use `$coalition create` to use a nonstandard coalition

### Arguments:

`<alliances>` - [Set&lt;[NationOrAllianceOrGuild](#NationOrAllianceOrGuild)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAllianceOrGuild)

> A comma separated list of nations, alliances and guild ids

`<coalitionName>` - [String\[GuildCoalition\]](https://github.com/xdnw/locutus/wiki/Arguments#StringGuildCoalition)

> A name for a default or custom Locutus coalition

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition create
Create a new coalition with the provided alliances

### Arguments:

`<alliances>` - [Set&lt;[NationOrAllianceOrGuild](#NationOrAllianceOrGuild)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAllianceOrGuild)

> A comma separated list of nations, alliances and guild ids

`<coalitionName>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

#### Required Permissions: 

<details><summary>RolePermission(value: { FOREIGN_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition delete
Delete an entire coalition

### Arguments:

`<coalitionName>` - [String\[GuildCoalition\]](https://github.com/xdnw/locutus/wiki/Arguments#StringGuildCoalition)

> A name for a default or custom Locutus coalition

#### Required Permissions: 

<details><summary>RolePermission(value: { FOREIGN_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition generate
Generate a named coalition by the treaty web of an alliance

### Arguments:

`<coalition>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<rootAlliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[topX=80]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { FOREIGN_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition list
List the locutus coalitions

### Arguments:

`[filter]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-i listIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d ignoreDeleted]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /coalition remove
Remove alliances to a coalition
Note: Use `$coalition delete` to delete an entire coalition

### Arguments:

`<alliances>` - [Set&lt;[NationOrAllianceOrGuild](#NationOrAllianceOrGuild)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAllianceOrGuild)

> A comma separated list of nations, alliances and guild ids

`<coalitionName>` - [String\[GuildCoalition\]](https://github.com/xdnw/locutus/wiki/Arguments#StringGuildCoalition)

> A name for a default or custom Locutus coalition

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /color revenue
`This command is public`

List the color blocs

### Arguments:

`[forceAqua]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceBlack]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceBlue]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceBrown]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceGreen]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceLime]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceMaroon]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceOlive]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceOrange]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forcePink]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forcePurple]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceRed]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceWhite]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceYellow]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[forceGrayOrBeige]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters


---

## /continent info
`This command is public`

List resources available and radiation level in each continent

`This command has no arguments`


---

## /continent nap
`This command is public`

`No description provided`

`This command has no arguments`


---

## /continent radiation
`This command is public`

List the radiation in each continent

`This command has no arguments`


---

## /copyPasta
Save or paste a stored message

### Arguments:

`[key]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[message]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[requiredRolesAny]` - [Set&lt;[Role](#Role)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetRole)

> A comma separated list of discord role names or mentions

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /credentials addApiKey
`This command is public`

Set your api and bot key for Locutus
Your API key can be found on the account page: <https://politicsandwar.com/account/>
See: <https://forms.gle/KbszjAfPVVz3DX9A7> and DM <@258298021266063360> to get a bot key

### Arguments:

`<apiKey>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[verifiedBotKey]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text


---

## /credentials login
Login to allow locutus to run scripts through your account
(Avoid using this if possible)

### Arguments:

`<username>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<password>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

#### Required Permissions: 

<details><summary>RankPermission(value: OFFICER)</summary><p>Must be registered to a nation with an in-game rank equal to or above the provided rank<br>Default: MEMBER</p></details>

---

## /credentials logout
`This command is public`

Remove your login details from locutus

`This command has no arguments`


---

## /deposits add
Add or subtract from a nation, alliance, guild or tax bracket's account balance
note: Mutated alliance deposits are only valid if your server is a bank/offshore
Use `#expire=30d` to have the amount expire after X days

### Arguments:

`<accounts>` - [Set&lt;[NationOrAllianceOrGuildOrTaxid](#NationOrAllianceOrGuildOrTaxid)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAllianceOrGuildOrTaxid)

> A comma separated list of nations, alliances, guild ids and tax ids or urls

`<amount>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`<note>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits addSheet
Add account balance using a google sheet of nation's and resource amounts
The google sheet must have a column for nation (name, id or url) and a column named for each in-game resource

### Arguments:

`<sheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`<note>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n negative]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits check
Calculate a nations deposits/loans/taxes

### Arguments:

`<nationOrAllianceOrGuild>` - [NationOrAllianceOrGuildOrTaxid](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuildOrTaxid)

> A nation or alliance name, url or id, or a guild id, or a tax id or url

`[-o offshores]` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`[-c timeCutoff]` - [Long](https://github.com/xdnw/locutus/wiki/Arguments#Long)

> A whole number

`[-b includeBaseTaxes]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-o ignoreInternalOffsets]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t showTaxesSeparately]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

`[-d replyInDMs]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e includeExpired]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e includeIgnored]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits convertNegative
Adjust nation's holdings by converting negative resource values of a specific note to a different resource or money

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[negativeResources=manu,raws,food]` - [List&lt;[ResourceType](#ResourceType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`[convertTo=money]` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[-g includeGrants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t depositType]` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> A DepositType optionally with a value and a city tag

`[-f conversionFactor]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-n note]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits interest
Add or subtract interest to a nation's balance based on their current balance

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<interestPositivePercent>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

`<interestNegativePercent>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits reset
Resets a nations deposits to net zero (of the specific note categories)

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-g ignoreGrants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l ignoreLoans]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t ignoreTaxes]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d ignoreBankDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits sheet
Get a list of nations and their deposits.
Add `-b` to 
Add `-o` to not include any manual deposit offsets
Add `-d` to not include deposits
Add `-t` to not include taxes
Add `-l` to not include loans
Add `-g` to not include grants`
Add `-p` to include past depositors
Add `-f` to force an update

### Arguments:

`[nations]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[offshores]` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`[-b ignoreTaxBase]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-o ignoreOffsets]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t noTaxes]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l noLoans]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-g noGrants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d noDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p includePastDepositors]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /deposits shift
Bulk shift resources in a nations holdings to another note category

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<from>` - [DepositType](https://github.com/xdnw/locutus/wiki/Arguments#DepositType)

> A note to use for a bank transfer

`<to>` - [DepositType](https://github.com/xdnw/locutus/wiki/Arguments#DepositType)

> A note to use for a bank transfer

`[timediff]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embassy
Create an embassy channel in the embassy category

### Arguments:

`[nation=%user%]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

#### Required Permissions: 

<details><summary>RolePermission(value: { REGISTERED })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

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

### Arguments:

`<title>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<body>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<commands>` - [List&lt;[String](#String)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> Multiple words or text separated by spaces

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed info
Get info about a locutus embed

### Arguments:

`<message>` - [Message](https://github.com/xdnw/locutus/wiki/Arguments#Message)

> A discord message url

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /embed update
Update a locutus embed

### Arguments:

`[-r requiredRole]` - [Roles](https://github.com/xdnw/locutus/wiki/Arguments#Roles)

> A discord role name, mention or id

`[-c color]` - [Color](https://github.com/xdnw/locutus/wiki/Arguments#Color)

> A color name or hex code

`[-t title]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-d desc]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /fun borg
`This command is public`

We are the borg

### Arguments:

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

Have locutus say the provided message, with placeholders replaced.

### Arguments:

`<msg>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text


---

## /fun stealborgscity
`This command is public`

Steal one of borgs cities

`This command has no arguments`


---

## /infra cost
`This command is public`

Calculate the costs of purchasing infra (from current to max)

### Arguments:

`<currentInfra>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<maxInfra>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[urbanization=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[cce=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[aec=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[gsa=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c cities=1]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /interview adRanking
Ranking of nations by how many advertisements they have registered (WIP)

### Arguments:

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview create
`This command is public`

Create an interview channel

### Arguments:

`[user=%user%]` - [User](https://github.com/xdnw/locutus/wiki/Arguments#User)

> A discord user mention, or if a nation name, id or url if they are registered


---

## /interview iacat
Set the discord category for an interview channel

### Arguments:

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview iachannels
List the interview channels, by category + activity

### Arguments:

`<filter>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[time=1d]` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview incentiveRanking
Ranking of nations by how many incentives they have received
Settings: `REWARD_MENTOR` and `REWARD_REFERRAL`

### Arguments:

`<timestamp>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview interviewMessage
Send a message to the interview channels of the nations specified

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<message>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-p pingMentee]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview listMentors
List mentors and their respective mentees

### Arguments:

`[mentors=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[mentees=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[timediff=2w]` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-a includeAudit]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u ignoreUnallocatedMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i listIdleMentors]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview mentee
Assign yourself as someone's mentor

### Arguments:

`<mentee>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview mentor
Assign a mentor to a mentee

### Arguments:

`<mentor>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<mentee>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview mymentees
List mentors and their respective mentees

### Arguments:

`[mentees=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[timediff=2w]` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview recruitmentRankings
`This command is public`

Rank alliances by their new members over a timeframe

### Arguments:

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[topX=80]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /interview setReferrer
Set yourself as the referrer for a user

### Arguments:

`<user>` - [User](https://github.com/xdnw/locutus/wiki/Arguments#User)

> A discord user mention, or if a nation name, id or url if they are registered

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF,INTERVIEWER,MENTOR,RECRUITER }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview sortInterviews
Sort the interview channels to an audit category
An appropriate discord category must exist in the form: `interview-CATEGORY`
Allowed categories: `INACTIVE,ENTRY,RAIDS,BANK,SPIES,BUILD,COUNTERS,TEST,ARCHIVE`

### Arguments:

`[sortCategorized=true]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview syncInterviews
Force an update of all interview channels and print the results

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /interview unassignMentee
Unassign a mentee from all mentors

### Arguments:

`<mentee>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /invite
`This command is public`

`No description provided`

`This command has no arguments`


---

## /land cost
`This command is public`

Calculate the costs of purchasing land (from current to max)

### Arguments:

`<currentLand>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<maxLand>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[rapidExpansion=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[ala=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[aec=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[gsa=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c cities=1]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /mail command
Bulk send the result of a Locutus command to a list of nations

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<subject>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<command>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<body>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /mail recruit
Test your alliance recruitment message by sending it to the bot creator's nation

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /mail reply
Reply to an in-game mail message

### Arguments:

`<receiver>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<url>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<message>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-s sender]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MAIL })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /mail send
`This command is public`

Send in-game mail to a list of nations

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<subject>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<message>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-f confirm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l sendFromGuildAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a apiKey]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text


---

## /mail sheet
Bulk send in-game mail from a google sheet
Columns: nation, subject, body

### Arguments:

`<sheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-f confirm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>HasApi()</summary><p>Must be used in a guild with a valid API_KEY configured</p></details>
<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /mail targets
Send spy or war blitz sheets to individual nations

### Arguments:

`[blitzSheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[spySheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[allowedNations=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[header=]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-l sendFromGuildAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a apiKey]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d dm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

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

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation beigeTurns
`This command is public`

Return number of turns a nation has left of beige color bloc

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation canIBeige
List your wars you are allowed to beige
As set by this guild's configured beige policy: `ALLOWED_BEIGE_REASONS`

### Arguments:

`[nation]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation departures
`This command is public`

List the alliance rank changes of a nation or alliance members

### Arguments:

`<nationOrAlliance>` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`[time]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[filter]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-a ignoreInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-v ignoreVM]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-m ignoreMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i listIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /nation list inactive
`This command is public`

Get the top inactive players

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[days=7]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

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

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation list rebuy
`This command is public`

Estimate a nation's rebuy time based on unit purchase history

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation loot
`No description provided`

### Arguments:

`<nationOrAlliance>` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`[nationScore]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-p pirate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation moneyTrades
`This command is public`

View an accumulation of all the net money trades a nation made, grouped by nation
Money trades are selling resources for close to $0 or buying for very large money amounts

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a addBalance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /nation report create
`This command is public`

Report a nation to Locutus

### Arguments:

`<type>` - [ReportType](https://github.com/xdnw/locutus/wiki/Arguments#ReportType)

`<target>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<message>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-i imageEvidenceUrl]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-u user]` - [User](https://github.com/xdnw/locutus/wiki/Arguments#User)

> A discord user mention, or if a nation name, id or url if they are registered

`[-f forumPost]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-m newsReport]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url


---

## /nation report list
`This command is public`

List the user reports made to Locutus for a nation or user

### Arguments:

`[-n nation]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-u user]` - [User](https://github.com/xdnw/locutus/wiki/Arguments#User)

> A discord user mention, or if a nation name, id or url if they are registered


---

## /nation reroll
`This command is public`

Check if a nation is a reroll and print their reroll date

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation revenue
`This command is public`

Get the revenue of nations or alliances

### Arguments:

`<nations>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-t includeUntaxable]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b excludeNationBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /nation revenueSheet
Get a sheet of members and their revenue (compared to optimal city builds)

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON_STAFF,ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /nation score
`This command is public`

Calculate the score of various things. Each argument is option, and can go in any order

### Arguments:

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

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<resources>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[type=ESPIONAGE]` - [NationLootType](https://github.com/xdnw/locutus/wiki/Arguments#NationLootType)

> The reason for a nation's loot being known

`[fraction=1]` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation set rank
Set the in-game position of a player in the alliance.

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<position>` - [DBAlliancePosition](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliancePosition)

> An in-game position

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d doNotUpdateDiscord]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS,INTERNAL_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /nation set taxbracket
List or set your tax bracket.
Notes:
 - Internal tax rate affects what portion of taxes are not included in `$deposits check` (typically used when 100/100 taxes)
 - Set the alliance internal tax rate with: `$settings key:TAX_BASE` (retroactive)
 - This command is not retroactive and overrides the alliance internal taxrate

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[bracket]` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> A tax id or url

`[internalTaxRate]` - [TaxRate](https://github.com/xdnw/locutus/wiki/Arguments#TaxRate)

> A tax rate in the form of `money/rss`

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /nation set taxbracketAuto
Bulk set nation tax brackets as configured in the guild setting: `REQUIRED_TAX_BRACKET`

### Arguments:

`[nations]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-p ping]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { ECON_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation set taxinternal
Set nation's internal taxrate
See also: `$nation set taxbracket` and `$settings key:TAX_BASE`

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<taxRate>` - [TaxRate](https://github.com/xdnw/locutus/wiki/Arguments#TaxRate)

> A tax rate in the form of `money/rss`

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation set taxinternalAuto
Bulk set nation internal taxrates as configured in the guild setting: `REQUIRED_INTERNAL_TAXRATE`

### Arguments:

`[nations]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-p ping]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { ECON_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation sheet NationSheet
A sheet of nations with customizable columns
See <https://github.com/xdnw/locutus/wiki/Nation-Filters> for a list of placeholders

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<columns>` - [List&lt;[String](#String)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> Multiple words or text separated by spaces

`[-e updateSpies]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-t updateTimer]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM,ECON,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation slots
`This command is public`

Check how many projects slots a nation has

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation spies
Calculate spies for a nation.
Nation argument can be nation name, id, link, or discord tag
If `spies-used` is provided, it will cap the odds at using that number of spies
`safety` defaults to what has the best net. Options: quick, normal, covert

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[spiesUsed=60]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[requiredSafety]` - [Safety](https://github.com/xdnw/locutus/wiki/Arguments#Safety)

> Spy safety level

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /nation stats inflows
`This command is public`

List the public resource imports or exports of a nation or alliance to other nations or alliances over a period of time

### Arguments:

`<nationOrAlliances>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<cutoffMs>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-i hideInflows]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-o hideOutflows]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /nation stats nationRanking
`This command is public`

Rank nations by an attribute

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<attribute>` - [NationAttributeDouble](https://github.com/xdnw/locutus/wiki/Arguments#NationAttributeDouble)

> A numeric nation attribute. See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>

`[-a groupByAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r reverseOrder]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /nation stats warStatusRankingByNation
`This command is public`

Generate ranking of war status by Nation

### Arguments:

`<attackers>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<defenders>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## /nation stockpile
View the resources in a nation or alliance

### Arguments:

`<nationOrAlliance>` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /nation unitHistory
`This command is public`

Get the military unit count history (dates/times) for a nation

### Arguments:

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

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /nation who
`This command is public`

Get detailed information about a nation
Nation argument can be nation name, id, link, or discord tag
e.g. `$who @borg`

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[sortBy]` - [NationPlaceholder](https://github.com/xdnw/locutus/wiki/Arguments#NationPlaceholder)

> See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>

`[-l list]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a listAlliances]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r listRawUserIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-m listMentions]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i listInfo]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c listChannels]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p page]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number


---

## /offshore add
Set the Locutus managed offshore for this guild
The alliance must use a guild with locutus settings `ALLIANCE_ID` and `API_KEY` set, and the coalitions `offshore` and `offshoring` set to include the offshore alliance

### Arguments:

`<offshoreAlliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /offshore compareStockpile
Compare the stockpile in the offshore alliance in-game bank to the total account balances of all offshoring alliances/guilds

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /offshore find
`No description provided`

### Arguments:

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<enemiesList>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`[alliesList]` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON,MILCOM }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /offshore findForCoalition
Find potential offshores used by an alliance

### Arguments:

`<alliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[cutoffMs]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /offshore listAllInOrbis
`No description provided`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /offshore markAsOffshore
`This command is public`

Mark an alliance as the offshore of another

### Arguments:

`<offshore>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`<parent>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url


---

## /offshore send
Send the funds in the alliance bank to an alliance added to the `offshore` coalition in Locutus
Optionally specify warchest and offshoring account

### Arguments:

`[to]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[warchest={}]` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[account]` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> A nation or alliance name, url or id, or a guild id

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER,ECON,ECON_STAFF }, any: true, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>HasOffshore(value: {  })</summary><p>Must be used in a Guild with a valid Locutus managed offshore setup</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /offshore unlockTransfers
Unlock transfers for an alliance or guild using this guild as an offshore
Accounts are automatically locked if there is an error accessing the api, a game captcha, or if an admin of the account is banned in-game
Only locks from game bans persist across restarts

### Arguments:

`<alliance>` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> A nation or alliance name, url or id, or a guild id

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /project cost
`This command is public`

Shows the cost of a project

### Arguments:

`<project>` - [Project](https://github.com/xdnw/locutus/wiki/Arguments#Project)

> A project name. Replace spaces with `_`. See: <https://politicsandwar.com/nation/projects/>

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

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /project slots
`This command is public`

Check how many projects slots a nation has

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /register
`This command is public`

Register your discord user with your Politics And War nation.

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /role add
`This command is public`

Add discord role to a user
See: `$self list`

### Arguments:

`<member>` - [Member](https://github.com/xdnw/locutus/wiki/Arguments#Member)

> A discord user mention, or if a nation name, id or url if they are registered

`<addRole>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention


---

## /role addRoleToAllMembers
Add a discord role to all users in a server

### Arguments:

`<role>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role autoassign
Auto rank users on discord

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role autorole
`This command is public`

Auto rank users on discord

### Arguments:

`<member>` - [Member](https://github.com/xdnw/locutus/wiki/Arguments#Member)

> A discord user mention, or if a nation name, id or url if they are registered


---

## /role clearAllianceRoles
Clear Locutus managed roles on discord

### Arguments:

`<type>` - [ClearRolesEnum](https://github.com/xdnw/locutus/wiki/Arguments#ClearRolesEnum)

> Types of users to clear roles of

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role clearNicks
Clear all nicknames on discord

### Arguments:

`[undo]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role hasRole
Lists the shared servers where a user has a role.

### Arguments:

`<user>` - [User](https://github.com/xdnw/locutus/wiki/Arguments#User)

> A discord user mention, or if a nation name, id or url if they are registered

`<role>` - [Roles](https://github.com/xdnw/locutus/wiki/Arguments#Roles)

> A discord role name, mention or id

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role optOut
`This command is public`

Opt out of war room relays and ia channel logging

### Arguments:

`[optOut=true]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /role remove
Remove a role to a user
See: `$self list`

### Arguments:

`<member>` - [Member](https://github.com/xdnw/locutus/wiki/Arguments#Member)

> A discord user mention, or if a nation name, id or url if they are registered

`<addRole>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF,INTERNAL_AFFAIRS,ECON_STAFF,ECON,MILCOM,MILCOM_NO_PINGS,FOREIGN_AFFAIRS,FOREIGN_AFFAIRS_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role removeAssignableRole
Remove a role from adding/removing specified roles
(having manage roles perm on discord overrides this)

### Arguments:

`<requireRole>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention

`<assignableRoles>` - [Set&lt;[Role](#Role)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetRole)

> A comma separated list of discord role names or mentions

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role setAlias
Set the discord roles Locutus uses for command permissions

### Arguments:

`[locutusRole]` - [Roles](https://github.com/xdnw/locutus/wiki/Arguments#Roles)

> A discord role name, mention or id

`[discordRole]` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention

`[alliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-r removeRole]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /role unregister
Remove a discord role Locutus uses for command permissions

### Arguments:

`<locutusRole>` - [Roles](https://github.com/xdnw/locutus/wiki/Arguments#Roles)

> A discord role name, mention or id

`[alliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /self create
Allow a role to add/remove roles from users

### Arguments:

`<requireRole>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention

`<assignableRoles>` - [Set&lt;[Role](#Role)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetRole)

> A comma separated list of discord role names or mentions

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /self list
`This command is public`

List the self roles that you can assign yourself via Locutus

`This command has no arguments`


---

## /self mask
Add or remove a role from a set of members on discord

### Arguments:

`<members>` - [Set&lt;[Member](#Member)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetMember)

> A comma separated list of discord user mentions, or if a nation name, id or url if they are registered

`<role>` - [Role](https://github.com/xdnw/locutus/wiki/Arguments#Role)

> A discord role name or mention

`<value>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /settings
Configure alliance or guild settings

### Arguments:

`[key]` - [Key](https://github.com/xdnw/locutus/wiki/Arguments#Key)

> Locutus guild settings

`[value]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-s hideSheetList]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a showAll]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN,INTERNAL_AFFAIRS,ECON,MILCOM,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ IngameNationTransfersByReceiver
Get a sheet of ingame transfers for nations

### Arguments:

`<receivers>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`[timeframe=%epoch%]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ IngameNationTransfersBySender
Get a sheet of ingame transfers for nations

### Arguments:

`<senders>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`[timeframe=%epoch%]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ ProjectSheet
Sheet of projects each nation has

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ getIngameNationTransfers
Get a sheet of in-game transfers for nations

### Arguments:

`<senders>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<receivers>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`[timeframe=%epoch%]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ getIngameTransactions
Get a sheet of transfers

### Arguments:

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

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON }, root: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ getNationsInternalTransfers
Get a sheet of internal transfers for nations

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[timeframe=999d]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ projectCostCsv
`This command is public`

Generate csv file of project costs

`This command has no arguments`


---

## /sheets_econ revenueSheet
Get a sheet of members and their revenue (compared to optimal city builds)

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON_STAFF,ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /sheets_econ stockpileSheet
List all nations in the alliance and their in-game resource stockpile

### Arguments:

`[nationFilter]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-n normalize]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e onlyShowExcess]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON_STAFF,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /sheets_econ taxBracketSheet
Generate a sheet of member tax brackets and internal tax rates
`note: internal tax rate is the TAX_BASE and determines what % of their taxes is excluded from deposits`

### Arguments:

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON,ECON_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ taxRecords
Get a sheet of a nation tax deposits over a period

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[startDate]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[endDate]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /sheets_econ taxRevenue
Generate a google sheet of tax revenue for a list of nations

### Arguments:

`[nations]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u includeUntaxable]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /sheets_econ warReimburseByNationCsv
Generate csv of war cost by nation between alliances (for reimbursement)
Filters out wars where nations did not perform actions

### Arguments:

`<allies>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<enemies>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<removeWarsWithNoDefenderActions>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_econ warchestSheet
Get a sheet of members and their saved up warchest (can include deposits and potential revenue)

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-c perCityWarchest]` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[-g includeGrants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n doNotNormalizeDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d ignoreDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e ignoreStockpileInExcess]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r includeRevenueDays]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON_STAFF,ECON,MILCOM,MILCOM_NO_PINGS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /sheets_ia ActivitySheet
Generate a sheet of nation login activity from a nation id over a timeframe
Days represent the % of that day a nation logs in (UTC)
Numbers represent the % of that turn a nation logs in

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[trackTime=2w]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM,INTERNAL_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_ia ActivitySheetFromId
Generate a sheet of nation login activity from a nation id over a timeframe
Note: use the other activity sheet need info of a deleted nation
Days represent the % of that day a nation logs in (UTC)
Numbers represent the % of that turn a nation logs in

### Arguments:

`<nationId>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[trackTime=2w]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM,INTERNAL_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_ia AllianceSheet
Create a sheet of alliances with customized columns
See <https://github.com/xdnw/locutus/wiki/Nation-Filters> for a list of placeholders

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<columns>` - [List&lt;[String](#String)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> Multiple words or text separated by spaces

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM,INTERNAL_AFFAIRS,ECON,FOREIGN_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /sheets_ia NationSheet
A sheet of nations with customizable columns
See <https://github.com/xdnw/locutus/wiki/Nation-Filters> for a list of placeholders

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<columns>` - [List&lt;[String](#String)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> Multiple words or text separated by spaces

`[-e updateSpies]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-t updateTimer]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM,ECON,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_ia daychange
Generate a sheet of nations and their day change
Nations not in an alliance registered to this guild can only show the public day change estimate based on unit purchases

### Arguments:

`<nations>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { INTERNAL_AFFAIRS_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom DeserterSheet
Generate a sheet of nations who have left the provided alliances over a timeframe

### Arguments:

`<alliances>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<cuttOff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[filter=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-a ignoreInactive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-v ignoreVM]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n ignoreMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom IntelOpSheet
Generate a list of raidable targets to gather intel on
`<time>` - filters out nations we have loot intel on in that period
`<attackers>` - The nations to assign to do the ops (i.e. your alliance link)
`<ignore-topX>` - filter out top X alliances (e.g. due to DNR), in addition to the set `dnr` coalition

Add `-l` to remove targets with loot history
Add `-d` to list targets currently on the dnr

e.g. `$sheets_milcom intelopsheet time:10d attacker:Rose dnrtopx:25`

### Arguments:

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<attackers>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[dnrTopX]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-l ignoreWithLootHistory]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d ignoreDNR]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom MMRSheet
Generate a sheet of alliance/nation/city military unit and building counts (MMR)

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c showCities]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM,INTERNAL_AFFAIRS,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom SpySheet
Generate a spy blitz sheet with the defender on the left and attackers on the right

### Arguments:

`<attackers>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<defenders>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[allowedTypes=nuke,missile,ships,aircraft,tanks,spies]` - [Set&lt;[Operation](#Operation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetOperation)

> A comma separated list of spy operation types

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e checkEspionageSlots]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-k prioritizeKills]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-d maxDef=3]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-p prioritizeAlliances]` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom WarCostByAllianceSheet
War cost (for each alliance) broken down
Damage columns:
 - net damage (unit, infrastructure, loot, consumption, total)
 - losses (unit, infrastructure, consumption, total)
 - damage inflicted (unit, infrastructure, consumption, total)
 - net resources (money, gasoline, munitions, aluminum, steel)

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom WarCostByResourceSheet
Transfer sheet of war cost (for each nation) broken down by resource type
Useful to see costs incurred by fighting for each nation, to plan for future wars, or to help with reimbursement

### Arguments:

`<attackers>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<defenders>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-c excludeConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i excludeInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l excludeLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u excludeUnitCost]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-g includeGray]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d includeDefensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n normalizePerCity]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-w normalizePerWar]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom WarCostSheet
War cost (for each nation) broken down by war type

### Arguments:

`<attackers>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<defenders>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-c excludeConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i excludeInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l excludeLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u excludeUnitCost]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n normalizePerCity]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom combatantSheet
Generate a sheet of nations and their military units relative to the nations they are fighting

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom convertHidudeSpySheet
Convert hidude's sheet format to Locutus

### Arguments:

`<input>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom convertTKRSpySheet
Convert TKR's sheet format to locutus

### Arguments:

`<input>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom listSpyTargets
Generate a subset of a spy sheet for only certain attackers or defenders

### Arguments:

`<spySheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`<attackers>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[defenders=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-h headerRow]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom lootValueSheet
Generate a list of nations and their expected raid loot
e.g. `$sheets_milcom lootvaluesheet #cities<10,#position>1,#active_m<2880,someAlliance`

### Arguments:

`<attackers>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom validateSpyBlitzSheet
Run checks on a spy blitz sheet.
Checks that all nations are in range of their spy blitz targets and that they have no more than the provided number of offensive operations.
Add `true` for the day-change argument to double the offensive op limit

### Arguments:

`<sheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[dayChange=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[filter=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom warSheet
Generate a sheet of active wars between two coalitions (allies, enemies)
Add `-i` to list concluded wars

### Arguments:

`<allies>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<enemies>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[cutoff=5d]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-i includeConcludedWars]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheetId]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /sheets_milcom warchestSheet
Get a sheet of members and their saved up warchest (can include deposits and potential revenue)

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-c perCityWarchest]` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[-g includeGrants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n doNotNormalizeDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d ignoreDeposits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e ignoreStockpileInExcess]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r includeRevenueDays]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON_STAFF,ECON,MILCOM,MILCOM_NO_PINGS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /simulate air
`This command is public`

Simulate an airstrike with the given attacker and defender aircraft

### Arguments:

`<attAircraft>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<defAircraft>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /simulate fastBeige
`This command is public`

Return quickest attacks to beige an enemy at a resistance level

### Arguments:

`<resistance>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[-g noGround]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s noShip]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a noAir]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-m noMissile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n noNuke]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /simulate ground
`This command is public`

Simulate a ground attack with the given attacker and defender troops
Halve the tank number if the opponent has air control
Note: Use math via: `50/2`

### Arguments:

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

### Arguments:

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

### Arguments:

`<enemy>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<operations>` - [Set&lt;[Operation](#Operation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetOperation)

> A comma separated list of spy operation types

`[counterWith]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s minSuccess]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy find fromNotification
See who was online at the time of a spy op (UTC)

### Arguments:

`<times>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<defenderSpies>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[defender]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>

---

## /spy find intel
Find nations to gather intel on (sorted by infra * days since last intel)

### Arguments:

`[dnrTopX]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-d ignoreDNR]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n attacker]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-s score]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy find target
List enemies and spy operation by the highest damage:
Use `*` for the alliance to target enemies with active wars against allies
Use `*` for op type to automatically find the best op type
Use e.g. `80` as the `requiredSuccess` to only list operations above 80% success

e.g. `$spy find target targets:enemies operations:spies`

### Arguments:

`<targets>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<operations>` - [Set&lt;[Operation](#Operation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetOperation)

> A comma separated list of spy operation types

`[requiredSuccess=40]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[-d directMesssage]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-k prioritizeKills]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n attacker]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet convertHidude
Convert hidude's sheet format to Locutus

### Arguments:

`<input>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet convertTKR
Convert TKR's sheet format to locutus

### Arguments:

`<input>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet copyForAlliance
Generate a subset of a spy sheet for only certain attackers or defenders

### Arguments:

`<spySheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`<attackers>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[defenders=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-h headerRow]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-s output]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-a groupByAttacker]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet generate
Generate a spy blitz sheet with the defender on the left and attackers on the right

### Arguments:

`<attackers>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<defenders>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[allowedTypes=nuke,missile,ships,aircraft,tanks,spies]` - [Set&lt;[Operation](#Operation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetOperation)

> A comma separated list of spy operation types

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e checkEspionageSlots]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-k prioritizeKills]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-d maxDef=3]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-p prioritizeAlliances]` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet intel
Generate a list of raidable targets to gather intel on
`<time>` - filters out nations we have loot intel on in that period
`<attackers>` - The nations to assign to do the ops (i.e. your alliance link)
`<ignore-topX>` - filter out top X alliances (e.g. due to DNR), in addition to the set `dnr` coalition

Add `-l` to remove targets with loot history
Add `-d` to list targets currently on the dnr

e.g. `$sheets_milcom intelopsheet time:10d attacker:Rose dnrtopx:25`

### Arguments:

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<attackers>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[dnrTopX]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-l ignoreWithLootHistory]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d ignoreDNR]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy sheet validate
Run checks on a spy blitz sheet.
Checks that all nations are in range of their spy blitz targets and that they have no more than the provided number of offensive operations.
Add `true` for the day-change argument to double the offensive op limit

### Arguments:

`<sheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[dayChange=false]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[filter=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /spy tierGraph
`This command is public`

Generate a graph of spy counts by city count between two coalitions
Nations which are applicants, in vacation mode or inactive (2 days) are excluded

### Arguments:

`<coalition1>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_other allianceMetricsAB
`This command is public`

Graph an alliance metric over time for two coalitions

### Arguments:

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<coalition1>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<coalition2>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## /stats_other allianceMetricsCompareByTurn
`This command is public`

Graph an alliance metric over time for a coalition

### Arguments:

`<metric>` - [AllianceMetric](https://github.com/xdnw/locutus/wiki/Arguments#AllianceMetric)

> A locutus metric for alliances

`<alliances>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## /stats_other allianceNationsSheet
Create a google sheet of nations, grouped by alliance, with the specified columns
Prefix a column with `avg:` to force an average
Prefix a column with `total:` to force a total

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<columns>` - [List&lt;[String](#String)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListString)

> Multiple words or text separated by spaces

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-t useTotal]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON,MILCOM,FOREIGN_AFFAIRS,INTERNAL_AFFAIRS }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /stats_other findProducer
`This command is public`

Get a ranking of alliances or nations by their resource production

### Arguments:

`<resources>` - [List&lt;[ResourceType](#ResourceType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`[nationList]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-m ignoreMilitaryUpkeep]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t ignoreTradeBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b ignoreNationBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n includeNegative]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a listByNation]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s listAverage]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i includeInactive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_other inflows
`This command is public`

List the public resource imports or exports of a nation or alliance to other nations or alliances over a period of time

### Arguments:

`<nationOrAlliances>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<cutoffMs>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-i hideInflows]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-o hideOutflows]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_other nationRanking
`This command is public`

Rank nations by an attribute

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<attribute>` - [NationAttributeDouble](https://github.com/xdnw/locutus/wiki/Arguments#NationAttributeDouble)

> A numeric nation attribute. See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>

`[-a groupByAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r reverseOrder]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_other radiationByTurn
`This command is public`

Create a graph of the radiation by turn

### Arguments:

`<continents>` - [Set&lt;[Continent](#Continent)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetContinent)

> A comma separated list of continents, or `*`

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## /stats_other recruitmentRankings
`This command is public`

Rank alliances by their new members over a timeframe

### Arguments:

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[topX=80]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_other tradepricebyday
Generate a graph of average buy and sell trade price by day

### Arguments:

`<resources>` - [List&lt;[ResourceType](#ResourceType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`<numDays>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /stats_tier attributeTierGraph
`This command is public`

Graph the attributes of the nations of two coalitions by city count
e.g. How many nations, soldiers etc. are at each city

### Arguments:

`<metric>` - [NationAttributeDouble](https://github.com/xdnw/locutus/wiki/Arguments#NationAttributeDouble)

> A numeric nation attribute. See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>

`<coalition1>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_tier cityTierGraph
`This command is public`

Generate a graph of num nation by city count

### Arguments:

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

### Arguments:

`<coalition1>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[-b buildings]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_tier scoreTierGraph
`This command is public`

Generate a graph of nation counts by score between two coalitions

### Arguments:

`<coalition1>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_tier spyTierGraph
`This command is public`

Generate a graph of spy counts by city count between two coalitions
Nations which are applicants, in vacation mode or inactive (2 days) are excluded

### Arguments:

`<coalition1>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_tier strengthTierGraph
`This command is public`

Generate a graph of nation military strength by score between two coalitions

### Arguments:

`<coalition1>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<coalition2>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a col1MMR]` - [MMRDouble](https://github.com/xdnw/locutus/wiki/Arguments#MMRDouble)

> 4 decimal numbers representing barracks, factory, hangar, drydock

`[-b col2MMR]` - [MMRDouble](https://github.com/xdnw/locutus/wiki/Arguments#MMRDouble)

> 4 decimal numbers representing barracks, factory, hangar, drydock

`[-c col1Infra]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-d col2Infra]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number


---

## /stats_war counterStats
View the percent times an alliance counters in-game wars

### Arguments:

`<alliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /stats_war myloot
`This command is public`

War costs stats between two coalitions

### Arguments:

`<coalition2>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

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

`[-w allowedWarTypes]` - [Set&lt;[WarType](#WarType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarType)

> A comma separated list of war declaration types

`[-s allowedWarStatus]` - [Set&lt;[WarStatus](#WarStatus)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarStatus)

> A comma separated list of war statuses

`[-a allowedAttackTypes]` - [Set&lt;[AttackType](#AttackType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetAttackType)

> A comma separated list of attack types


---

## /stats_war warCost
`This command is public`

War costs of a single war
(use warsCost for multiple wars)

### Arguments:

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

### Arguments:

`<timeStart>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[timeEnd]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[coalition1=*]` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`[coalition2=*]` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`[-i excludeInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c excludeConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l excludeLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u excludeUnits]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t total]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p netProfit]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d damage]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n netTotal]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-g groupByAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s scalePerCity]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-kills unitKill]` - [MilitaryUnit](https://github.com/xdnw/locutus/wiki/Arguments#MilitaryUnit)

> Military unit name

`[-deaths unitLoss]` - [MilitaryUnit](https://github.com/xdnw/locutus/wiki/Arguments#MilitaryUnit)

> Military unit name

`[-attack attackType]` - [AttackType](https://github.com/xdnw/locutus/wiki/Arguments#AttackType)

> An attack type

`[-wartype allowedWarTypes]` - [Set&lt;[WarType](#WarType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarType)

> A comma separated list of war declaration types

`[-status allowedWarStatuses]` - [Set&lt;[WarStatus](#WarStatus)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarStatus)

> A comma separated list of war statuses

`[-attacks allowedAttacks]` - [Set&lt;[AttackType](#AttackType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetAttackType)

> A comma separated list of attack types

`[-r resource]` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[-f uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /stats_war warRanking
`This command is public`

`No description provided`

### Arguments:

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<attackers>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<defenders>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`[-o onlyOffensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d onlyDefensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n normalizePerMember]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i ignore2dInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a rankByNation]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t warType]` - [WarType](https://github.com/xdnw/locutus/wiki/Arguments#WarType)

> A war declaration type

`[-s statuses]` - [Set&lt;[WarStatus](#WarStatus)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarStatus)

> A comma separated list of war statuses


---

## /stats_war warStatusRankingByAA
`This command is public`

Generate ranking of war status by Alliance

### Arguments:

`<attackers>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<defenders>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## /stats_war warStatusRankingByNation
`This command is public`

Generate ranking of war status by Nation

### Arguments:

`<attackers>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<defenders>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## /stats_war warattacksbyday
`This command is public`

Display a graph of the number of attacks by the specified nations per day over a time period

### Arguments:

`[nations]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[cutoff]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[allowedTypes]` - [Set&lt;[AttackType](#AttackType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetAttackType)

> A comma separated list of attack types


---

## /stats_war warsCost
`This command is public`

War costs between two coalitions over a time period

### Arguments:

`<coalition1>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<coalition2>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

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

`[-w allowedWarTypes]` - [Set&lt;[WarType](#WarType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarType)

> A comma separated list of war declaration types

`[-s allowedWarStatus]` - [Set&lt;[WarStatus](#WarStatus)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetWarStatus)

> A comma separated list of war statuses

`[-a allowedAttackTypes]` - [Set&lt;[AttackType](#AttackType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetAttackType)

> A comma separated list of attack types


---

## /tax bracketsheet
Generate a sheet of member tax brackets and internal tax rates
`note: internal tax rate is the TAX_BASE and determines what % of their taxes is excluded from deposits`

### Arguments:

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON,ECON_STAFF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /tax deposits
Get a sheet of a nation tax deposits over a period
If a tax base is set for the nation or alliance then only the portion within member holdings are included by default

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[baseTaxRate]` - [TaxRate](https://github.com/xdnw/locutus/wiki/Arguments#TaxRate)

> A tax rate in the form of `money/rss`

`[startDate]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[endDate]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /tax info
View a nation's taxability, in-game tax rate, and internal tax-rate

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

#### Required Permissions: 

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /tax listBracketAuto
List the assigned taxrate if REQUIRED_TAX_BRACKET or REQUIRED_INTERNAL_TAXRATE are set
Note: this command does set nations brackets. See: `$tax setNationBracketAuto` and `$nation set taxinternalAuto` 

### Arguments:

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { ECON_STAFF })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /tax records
Get a sheet of a nation tax deposits over a period

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[startDate]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[endDate]` - [Long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /tax setNationBracketAuto
Bulk set nation tax brackets as configured in the guild setting: `REQUIRED_TAX_BRACKET`

### Arguments:

`[nations]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-p ping]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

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

### Arguments:

`<myInput>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /trade accept
Deposit your pending trades into your nation's holdings for this guild
The receiver must be authenticated with locutus and have bank access in an alliance
Only resources sold for $0 or food bought for cash are accepted

### Arguments:

`<receiver>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade average
`This command is public`

Get the average trade price of resources over a period of time

### Arguments:

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## /trade compareStockpileValueByDay
Generate a graph comparing market values of two resource amounts by day

### Arguments:

`<stockpile1>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`<stockpile2>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`<numDays>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade findProducer
`This command is public`

Get a ranking of alliances or nations by their resource production

### Arguments:

`<resources>` - [List&lt;[ResourceType](#ResourceType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`[nationList]` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[-m ignoreMilitaryUpkeep]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t ignoreTradeBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b ignoreNationBonus]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n includeNegative]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a listByNation]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s listAverage]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i includeInactive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /trade findTrader
List nations who have bought and sold the most of a resource over a period

### Arguments:

`<type>` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[buyOrSell]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-a groupByAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p includeMoneyTrades]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade margin
`This command is public`

Get the margin between buy and sell for each resource

### Arguments:

`[-p usePercent]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /trade marginByDay
Generate a graph of average trade buy and sell margin by day

### Arguments:

`<numDays>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[percent=true]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade moneyTrades
`This command is public`

View an accumulation of all the net money trades a nation made, grouped by nation
Money trades are selling resources for close to $0 or buying for very large money amounts

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-f forceUpdate]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a addBalance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /trade offer buy
Create a Locutus trade offer on discord for buying a resource

### Arguments:

`<resource>` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`<quantity>` - [Long](https://github.com/xdnw/locutus/wiki/Arguments#Long)

> A whole number

`[-minPPU minPPU]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-maxPPU maxPPU]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-n negotiable]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-x exchangeFor]` - [List&lt;[ResourceType](#ResourceType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`[-p exchangePPU]` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer buy_list
List the Locutus offers nations have on discord for you buying a given resource

### Arguments:

`<youBuy>` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[youProvide=MONEY]` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[allowedTraders]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-l sortByLowestMinPrice]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-h sortByLowestMaxPrice]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer delete
Delete one of your Locutus trade offers on discord

### Arguments:

`[deleteResource]` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[buyOrSell]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-i deleteId]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer info
View the details of a Locutus trade offer on discord

### Arguments:

`<offerId>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer my_offers
List the Locutus trade offers you have on discord

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer sell
Create a Locutus trade offer on discord for selling a resource

### Arguments:

`<resource>` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`<quantity>` - [Long](https://github.com/xdnw/locutus/wiki/Arguments#Long)

> A whole number

`[-minPPU minPPU]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-maxPPU maxPPU]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-n negotiable]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-x exchangeFor]` - [List&lt;[ResourceType](#ResourceType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`[-p exchangePPU]` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer sell_list
List the Locutus offers nations have on discord for you selling a given resource

### Arguments:

`<youSell>` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[youReceive=MONEY]` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource

`[allowedTraders]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-l sortByLowestMinPrice]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-h sortByLowestMaxPrice]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade offer update
Update one of your Locutus trade offers on discord

### Arguments:

`<offerId>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`<quantity>` - [Long](https://github.com/xdnw/locutus/wiki/Arguments#Long)

> A whole number

`[-minPPU minPPU]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-maxPPU maxPPU]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-n negotiable]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-x exchangeFor]` - [List&lt;[ResourceType](#ResourceType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`[-p exchangePPU]` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER }, guild: 672217848311054346)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade price
`This command is public`

Get the current top buy and sell price of each resource

`This command has no arguments`


---

## /trade priceByDay
Generate a graph of average buy and sell trade price by day

### Arguments:

`<resources>` - [List&lt;[ResourceType](#ResourceType)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#ListResourceType)

> A comma separated list of resource types

`<numDays>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade profit
`This command is public`

View an accumulation of all the net trades nations have made over a time period

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## /trade ranking
`This command is public`

View an accumulation of all the net trades a nation made, grouped by nation.

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-a groupByAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u uploadFile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /trade totalByDay
Generate a graph of average trade buy and sell total by day

### Arguments:

`<numDays>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade trending
Generate a google sheet of the amount traded of each resource at each price point over a period of time
Credits are grouped by 10,000, food by 10, everything else is actual price

### Arguments:

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /trade value
`This command is public`

Show the total market value of resource amounts

### Arguments:

`<resources>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[-n normalize]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b useBuyPrice]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s useSellPrice]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-t convertType]` - [ResourceType](https://github.com/xdnw/locutus/wiki/Arguments#ResourceType)

> The name of a resource


---

## /trade volume
`This command is public`

Get the change in trade volume of each resource over a period of time

`This command has no arguments`


---

## /trade volumebyday
Generate a graph of average trade buy and sell volume by day

### Arguments:

`<numDays>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /transfer bulk
Send multiple transfers to nations/alliances according to a sheet
The transfer sheet columns must be `nations` (which has the nations or alliance name/id/url), and then there must be a column named for each resource type you wish to transfer

### Arguments:

`<sheet>` - [TransferSheet](https://github.com/xdnw/locutus/wiki/Arguments#TransferSheet)

> A google spreadsheet id or url. Must have a `nation` or `leader` column as well as the names of each resource

`<depositType>` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> A DepositType optionally with a value and a city tag

`[-n depositsAccount]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-a useAllianceBank]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-o useOffshoreAccount]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-t taxAccount]` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> A tax id or url

`[-ta existingTaxAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-m convertToMoney]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b bypassChecks]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-k key]` - [UUID](https://github.com/xdnw/locutus/wiki/Arguments#UUID)

> Universally Unique IDentifier

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON_WITHDRAW_SELF,ECON }, any: true, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /transfer internal alliance
Send from your alliance offshore account to another account (internal transfer)

### Arguments:

`<amount>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;\[AllianceDepositLimit\]](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-DoubleAllianceDepositLimit)

> A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance

`<receiver>` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> A nation or alliance name, url or id, or a guild id

`[receiverGuild]` - [Guild](https://github.com/xdnw/locutus/wiki/Arguments#Guild)

> A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

`[receiverAlliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[senderAlliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[senderNation]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-f confirm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /transfer internal nation
Send from your nation's deposits) to another account (internal transfer

### Arguments:

`<amount>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;\[AllianceDepositLimit\]](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-DoubleAllianceDepositLimit)

> A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance

`<receiver>` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> A nation or alliance name, url or id, or a guild id

`[receiverGuild]` - [Guild](https://github.com/xdnw/locutus/wiki/Arguments#Guild)

> A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

`[receiverAlliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[senderAlliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-f confirm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /transfer offshore
Send the funds in the alliance bank to an alliance added to the `offshore` coalition in Locutus
Optionally specify warchest and offshoring account

### Arguments:

`[to]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[warchest={}]` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[account]` - [NationOrAllianceOrGuild](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAllianceOrGuild)

> A nation or alliance name, url or id, or a guild id

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER,ECON,ECON_STAFF }, any: true, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>HasOffshore(value: {  })</summary><p>Must be used in a Guild with a valid Locutus managed offshore setup</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /transfer raws
Disburse raw resources needed to operate cities

### Arguments:

`<nationList>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`<daysDefault>` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

`[depositType=#tax]` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> A DepositType optionally with a value and a city tag

`[-d noDailyCash]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c noCash]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n depositsAccount]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-a useAllianceBank]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-o useOffshoreAccount]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-t taxAccount]` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> A tax id or url

`[-ta existingTaxAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-m convertToMoney]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b bypassChecks]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON_WITHDRAW_SELF,ECON }, any: true, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /transfer resources
Transfer from the alliance bank (alliance deposits)

### Arguments:

`<receiver>` - [NationOrAlliance](https://github.com/xdnw/locutus/wiki/Arguments#NationOrAlliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`<transfer>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;\[AllianceDepositLimit\]](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-DoubleAllianceDepositLimit)

> A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance

`<depositType>` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> A DepositType optionally with a value and a city tag

`[-n nationAccount]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-a senderAlliance]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-o allianceAccount]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-t taxAccount]` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> A tax id or url

`[-ta existingTaxAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-m onlyMissingFunds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-g token]` - [UUID](https://github.com/xdnw/locutus/wiki/Arguments#UUID)

> Universally Unique IDentifier

`[-c convertCash]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b bypassChecks]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON,ECON_WITHDRAW_SELF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /transfer self
Withdraw from the alliance bank (your deposits)

### Arguments:

`<transfer>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;\[NationDepositLimit\]](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-DoubleNationDepositLimit)

> A comma separated list of resources and their amounts, which will be restricted by an nations's account balance

`[depositType=#deposit]` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> A DepositType optionally with a value and a city tag

`[-n depositsAccount]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-a useAllianceBank]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-o useOffshoreAccount]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-t taxAccount]` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> A tax id or url

`[-ta existingTaxAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-m onlyMissingFunds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-g token]` - [UUID](https://github.com/xdnw/locutus/wiki/Arguments#UUID)

> Universally Unique IDentifier

`[-c convertCash]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b bypassChecks]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON_WITHDRAW_SELF,ECON }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /transfer warchest
Transfer the missing resource amounts per city to a list of nations

### Arguments:

`<nations>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`<resourcesPerCity>` - [Map&lt;[ResourceType](#ResourceType), [Double](#Double)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapResourceType-Double)

> A comma separated list of resources and their amounts

`[note]` - [DepositTypeInfo](https://github.com/xdnw/locutus/wiki/Arguments#DepositTypeInfo)

> A DepositType optionally with a value and a city tag

`[-s skipStockpile]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n depositsAccount]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-a useAllianceBank]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-o useOffshoreAccount]` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`[-t taxAccount]` - [TaxBracket](https://github.com/xdnw/locutus/wiki/Arguments#TaxBracket)

> A tax id or url

`[-ta existingTaxAccount]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e expire]` - [Long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#LongTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-m convertToMoney]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b bypassChecks]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ECON,ECON_WITHDRAW_SELF }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>
<details><summary>HasOffshore(value: {  })</summary><p>Must be used in a Guild with a valid Locutus managed offshore setup</p></details>
<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>

---

## /treaty approve
Approve a pending treaty from an alliance

### Arguments:

`<senders>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

#### Required Permissions: 

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { FOREIGN_AFFAIRS }, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /treaty cancel
`No description provided`

### Arguments:

`<senders>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

#### Required Permissions: 

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { FOREIGN_AFFAIRS })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /treaty list
`This command is public`

List the treaties of the provided alliances
Note: If you have the FORIEGN_AFFAIRS role you can view the pending treaties of your own alliance from its guild

### Arguments:

`<alliances>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances


---

## /treaty send
Send a treaty to an alliance

### Arguments:

`<receiver>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

`<type>` - [TreatyType](https://github.com/xdnw/locutus/wiki/Arguments#TreatyType)

> An in-game treaty type

`<days>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[message]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

#### Required Permissions: 

<details><summary>IsAlliance()</summary><p>Must be used in a guild registered to a valid in-game alliance</p></details>
<details><summary>RolePermission(value: { FOREIGN_AFFAIRS }, alliance: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /unit cost
`This command is public`

Get the cost of military units and their upkeep

### Arguments:

`<units>` - [Map&lt;[MilitaryUnit](#MilitaryUnit), [Long](#Long)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#MapMilitaryUnit-Long)

> A comma separated list of units and their amounts

`[wartime]` - [Boolean](https://github.com/xdnw/locutus/wiki/Arguments#Boolean)


---

## /unit history
`This command is public`

Get the military unit count history (dates/times) for a nation

### Arguments:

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

### Arguments:

`[nation=%user%]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)


---

## /war blockade cancelRequest
Cancel your requests to have your blockades broken

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war blockade find
Find nations blockading your allies
Allies with requests to have their blockade lifted are prioritized

### Arguments:

`[allies]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[targets=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s myShips]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-r numResults=5]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war blockade request
Request your blockade be broken within a specific timeframe
e.g. `$war blockade request diff:4day note:i am low on warchest`

### Arguments:

`<diff>` - [long\[Timediff\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`<note>` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war canIBeige
List your wars you are allowed to beige
As set by this guild's configured beige policy: `ALLOWED_BEIGE_REASONS`

### Arguments:

`[nation]` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war card
`This command is public`

Show a war card embed on discord for a war by id

### Arguments:

`<warId>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number


---

## /war counter auto
Auto generate counters
Add `-p` to ping users that are added
Add `-a` to skip adding users
Add `-m` to send standard counter messages

### Arguments:

`<enemy>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[attackers]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[max=3]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[-p pingMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a skipAddMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-m sendMail]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war counter nation
Get a list of nations to counter an enemy
Add `-o` to ignore nations with 5 offensive slots
Add `-w` to filter out weak attackers
Add `-a` to only list active nations (past hour)

### Arguments:

`<target>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`[counterWith]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-o allowAttackersWithMaxOffensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-w filterWeak]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a onlyActive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d requireDiscord]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p ping]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s allowSameAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war counter sheet
Generate a sheet with a list of nations attacking `allies`
(Defaults to those attacking allies)
Please still check the war history in case it is not valid to counter (and add a note to the note column indicating such)
Add `-a` to filter out applicants
Add `-i` to filter out inactive members
Add `-e` to include enemies not attacking

### Arguments:

`[enemyFilter]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[allies]` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`[-a excludeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i excludeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e includeAllEnemies]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheetUrl]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war counter stats
View the percent times an alliance counters in-game wars

### Arguments:

`<alliance>` - [DBAlliance](https://github.com/xdnw/locutus/wiki/Arguments#DBAlliance)

> An alliance name id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war counter url
Get a list of nations to counter a war
Add `-o` to ignore nations with 5 offensive slots
Add `-w` to filter out weak attackers
Add `-a` to only list active nations (past hour)

### Arguments:

`<war>` - [DBWar](https://github.com/xdnw/locutus/wiki/Arguments#DBWar)

> A war id or url

`[counterWith]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-o allowAttackersWithMaxOffensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-w filterWeak]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a onlyActive]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d requireDiscord]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p ping]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s allowSameAlliance]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war dnr
`This command is public`

Check if declaring war on a nation is allowed by the guild's Do Not Raid (DNR) settings

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /war find blitztargets
Generate a list of possible alliance blitz targets (for practice)
Target alliances are sorted by free war slots

### Arguments:

`<topX>` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[-p page]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war find damage
Find a high infrastructure target
optional alliance and sorting (default: active nations, sorted by damage stimate).
	To see a list of coalitions, use `$coalition list`.
	Damage estimate is based on attacks you can perform (i.e. if you are stronger or have the project for missiles/nukes), and chance of success

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-a includeApps]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-w filterWeak]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n noNavy]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-m targetMeanInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c targetCityMax]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-b includeBeige]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d resultsInDm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s warRange]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-n relativeNavalStrength]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war find enemy
Find a war target that you can hit, who is in a specified alliance/coalition/none/*
Defaults to `enemies` coalition

### Arguments:

`[targets=~enemies]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[numResults=8]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[-r attackerScore]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-i includeInactives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeApplicants]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p onlyPriority]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-w onlyWeak]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c onlyLessCities]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d resultsInDm]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s includeStrong]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war find none
Get a raw list of alliance-less nations in war range. This is NOT sorted by loot

### Arguments:

`[nations=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[numResults=5]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-s score]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER,APPLICANT }, any: true)</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war find unblockade
Find nations blockading your allies
Allies with requests to have their blockade lifted are prioritized

### Arguments:

`[allies]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[targets=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s myShips]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-r numResults=5]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war find unprotected
Find nations who aren't protected, or are in an alliance unable to provide suitable counters
Not suitable if you have no military

### Arguments:

`<targets>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-r numResults=10]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

`[-d ignoreDNR]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a includeAllies]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n nationsToBlitzWith]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-s maxRelativeTargetStrength=1.2]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-c maxRelativeCounterStrength=1.2]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-w withinAllAttackersRange]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war info
`This command is public`

Show war info for a nation

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url


---

## /war room create
Create a war room
Add `-p` to ping users that are added
Add `-a` to skip adding users
Add `-f` to force create channels (if checks fail)
Add `-m` to send standard counter messages

### Arguments:

`<enemy>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

`<attackers>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[max=3]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[-f force]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-w excludeWeakAttackers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d requireDiscord]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-o allowAttackersWithMaxOffensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p pingMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a skipAddMembers]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-m sendMail]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war room pin
Update the pin in the current war room channel

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war room setCategory
Run this command in a war room to assign it to a category
`$war room setcategory category:raid`

### Arguments:

`<category>` - [Category](https://github.com/xdnw/locutus/wiki/Arguments#Category)

> A discord category name or mention

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war room sort
Sorts the war rooms into the correct discord category
e.g. `warcat-c1-10`

`This command has no arguments`

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war sheet ReimburseByNation
Generate csv of war cost by nation between alliances (for reimbursement)
Filters out wars where nations did not perform actions

### Arguments:

`<allies>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<enemies>` - [Set&lt;[DBAlliance](#DBAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBAlliance)

> A comma separated list of alliances

`<cutoff>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<removeWarsWithNoDefenderActions>` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

#### Required Permissions: 

<details><summary>RolePermission(value: { ADMIN })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war sheet blitzSheet
Generates a a blitz sheet
A blitz sheet contains a list of defenders (left column) and auto assigns attackers (right columns)
Note: If the blitz sheet generated has a lot of city updeclares or unslotted enemies it is recommended to go through and remove low priority defenders
 - Low priority could be enemies without a recent offensive war, inactive, low military, or poor activity
 - Example defNations: `~enemies,#position>1,#active_m<4880,#dayssincelastoffensive>200,#dayssince3consecutivelogins>120,#aircraftpct<0.8,#tankpct<=0.6`Note: To avoid updeclares enable `onlyEasyTargets`

### Arguments:

`<attNations>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`<defNations>` - [NationList](https://github.com/xdnw/locutus/wiki/Arguments#NationList)

> A comma separated list of nations, alliances and filters

`[maxOff=3]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[sameAAPriority=0]` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

`[sameActivityPriority=0]` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

`[turn=-1]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[attActivity=0]` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

`[defActivity=0]` - [double](https://github.com/xdnw/locutus/wiki/Arguments#double)

> A decimal number

`[-w processActiveWars]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-e onlyEasyTargets]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c maxCityRatio]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-g maxGroundRatio]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-a maxAirRatio]` - [Double](https://github.com/xdnw/locutus/wiki/Arguments#Double)

> A decimal number

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war sheet costByResource
Transfer sheet of war cost (for each nation) broken down by resource type
Useful to see costs incurred by fighting for each nation, to plan for future wars, or to help with reimbursement

### Arguments:

`<attackers>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<defenders>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-c excludeConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i excludeInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l excludeLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u excludeUnitCost]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-g includeGray]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-d includeDefensives]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n normalizePerCity]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-w normalizePerWar]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war sheet costSheet
War cost (for each nation) broken down by war type

### Arguments:

`<attackers>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<defenders>` - [Set&lt;[NationOrAlliance](#NationOrAlliance)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetNationOrAlliance)

> A comma separated list of nations and alliances

`<time>` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-c excludeConsumption]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i excludeInfra]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-l excludeLoot]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-u excludeUnitCost]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-n normalizePerCity]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheet]` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war sheet validate
Run checks on a blitz sheet
Check that all nations are in range of their blitz targets, are still in the alliance and have no more than the provided number of offensive wars

### Arguments:

`<sheet>` - [SpreadSheet](https://github.com/xdnw/locutus/wiki/Arguments#SpreadSheet)

> A google spreadsheet id or url

`[maxWars=3]` - [int](https://github.com/xdnw/locutus/wiki/Arguments#int)

> A whole number

`[nationsFilter=*]` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[-h headerRow]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /war sheet warSheet
Generate a sheet of active wars between two coalitions (allies, enemies)
Add `-i` to list concluded wars

### Arguments:

`<allies>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`<enemies>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[cutoff=5d]` - [long\[Timestamp\]](https://github.com/xdnw/locutus/wiki/Arguments#longTimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-i includeConcludedWars]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-s sheetId]` - [String](https://github.com/xdnw/locutus/wiki/Arguments#String)

> A single line of text

#### Required Permissions: 

<details><summary>RolePermission(value: { MILCOM })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /web grants
`No description provided`

### Arguments:

`<nation>` - [DBNation](https://github.com/xdnw/locutus/wiki/Arguments#DBNation)

> nation id, name or url

#### Required Permissions: 

<details><summary>WhitelistPermission()</summary><p>Must be run in a guild whitelisted by the bot developer</p></details>
<details><summary>RolePermission(value: { MEMBER })</summary><p>Must have the provided Locutus roles on discord<br>If <code>any</code> is set then you only need one of the roles instead of all<br>If <code>root</code> is set you need the role on the Locutus server<br>If <code>guild</code> is set you need the role in the guild matching that id<br>If <code>alliance</code> is set you need the role in the guild for that alliance</p></details>

---

## /who
`This command is public`

Get detailed information about a nation
Nation argument can be nation name, id, link, or discord tag
e.g. `$who @borg`

### Arguments:

`<nations>` - [Set&lt;[DBNation](#DBNation)&gt;](https://github.com/xdnw/locutus/wiki/Arguments#SetDBNation)

> A comma separated list of nations, alliances and filters

`[sortBy]` - [NationPlaceholder](https://github.com/xdnw/locutus/wiki/Arguments#NationPlaceholder)

> See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>

`[-l list]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-a listAlliances]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-r listRawUserIds]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-m listMentions]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-i listInfo]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-c listChannels]` - [boolean](https://github.com/xdnw/locutus/wiki/Arguments#boolean)

`[-p page]` - [Integer](https://github.com/xdnw/locutus/wiki/Arguments#Integer)

> A whole number


---



Deprecated Gradle features were used in this build, making it incompatible with Gradle 8.0.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

See https://docs.gradle.org/7.6/userguide/command_line_interface.html#sec:command_line_warnings

BUILD SUCCESSFUL in 4s
5 actionable tasks: 2 executed, 3 up-to-date
8:37:02 PM: Execution finished ':DocPrinter2.main()'.
