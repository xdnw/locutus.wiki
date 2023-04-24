## long\[Timestamp\]
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

Examples:
- 5d
- 1w10h3m25s
- dd/MM/yyyy
- timestamp:1682013943000
---
## long
A whole number

Examples:
- 3
- 3*4-6/2
- 50.3k
---
## long\[Timediff\]
A time difference or unix timestamp which will resolve as a difference relative to the current date

Examples:
- 5d
- 1w10h3m25s
- timestamp:1682013943000
---
## Long\[Timestamp\]
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

Examples:
- 5d
- 1w10h3m25s
- dd/MM/yyyy
- timestamp:1682013943000
---
## Long
A whole number

Examples:
- 3
- 3*4-6/2
- 50.3k
---
## Long\[Timediff\]
A time difference or unix timestamp which will resolve as a difference relative to the current date

Examples:
- 5d
- 1w10h3m25s
- timestamp:1682013943000
---
## Color
A color name or hex code

Examples:
- #420420
---
## boolean
`No description provided`

Examples:
- true
- false
---
## Boolean
`No description provided`

Examples:
- true
- false
---
## int
A whole number

Examples:
- 3
- 3*4-6/2
- 50.3m
---
## Integer
A whole number

Examples:
- 3
- 3*4-6/2
- 50.3m
---
## double
A decimal number

Examples:
- 3.0
- 3*4.5-6/2
- 50.3m
---
## Double
A decimal number

Examples:
- 3.0
- 3*4.5-6/2
- 50.3m
---
## List<[String](#String)>
Multiple words or text separated by spaces

Examples:
- a b c
---
## Number
A decimal number

Examples:
- 3.0
- 3.2*4-6/2
- 50.3k
---
## UUID
Universally Unique IDentifier

Examples:
- 8-4-4-4-12
---
## String
A single line of text

Examples:
- hello
---
## String\[GuildCoalition\]
A name for a default or custom Locutus coalition

`No examples provided`

---
## Set<[Member](#Member)>
A comma separated list of discord user mentions, or if a nation name, id or url if they are registered

Examples:
- @member1,@member2
- `*`
---
## Permission
A discord role permission

Options:
- **MANAGE_CHANNEL**
- **MANAGE_SERVER**
- **VIEW_AUDIT_LOGS**
- **VIEW_CHANNEL**
- **VIEW_GUILD_INSIGHTS**
- **MANAGE_ROLES**
- **MANAGE_PERMISSIONS**
- **MANAGE_WEBHOOKS**
- **MANAGE_EMOTES_AND_STICKERS**
- **CREATE_INSTANT_INVITE**
- **KICK_MEMBERS**
- **BAN_MEMBERS**
- **NICKNAME_CHANGE**
- **NICKNAME_MANAGE**
- **MODERATE_MEMBERS**
- **MESSAGE_ADD_REACTION**
- **MESSAGE_SEND**
- **MESSAGE_TTS**
- **MESSAGE_MANAGE**
- **MESSAGE_EMBED_LINKS**
- **MESSAGE_ATTACH_FILES**
- **MESSAGE_HISTORY**
- **MESSAGE_MENTION_EVERYONE**
- **MESSAGE_EXT_EMOJI**
- **USE_APPLICATION_COMMANDS**
- **MESSAGE_EXT_STICKER**
- **MANAGE_THREADS**
- **CREATE_PUBLIC_THREADS**
- **CREATE_PRIVATE_THREADS**
- **MESSAGE_SEND_IN_THREADS**
- **PRIORITY_SPEAKER**
- **VOICE_STREAM**
- **VOICE_CONNECT**
- **VOICE_SPEAK**
- **VOICE_MUTE_OTHERS**
- **VOICE_DEAF_OTHERS**
- **VOICE_MOVE_OTHERS**
- **VOICE_USE_VAD**
- **VOICE_START_ACTIVITIES**
- **REQUEST_TO_SPEAK**
- **ADMINISTRATOR**
- **UNKNOWN**
---
## Message
A discord message url

Examples:
- https://discord.com/channels/647252780817448972/973848742769885194/975827690877780050
---
## Member
A discord user mention, or if a nation name, id or url if they are registered

Examples:
- @member
- borg
---
## MessageChannel
A discord channel name or mention

Examples:
- #channel
---
## User
A discord user mention, or if a nation name, id or url if they are registered

Examples:
- @user
- borg
---
## Category
A discord category name or mention

Examples:
- category-name
---
## Guild
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

Examples:
- 647252780817448972
---
## Role
A discord role name or mention

Examples:
- @role
- role
---
## OnlineStatus
A discord user online status

Options:
- **ONLINE**
- **IDLE**
- **DO_NOT_DISTURB**
- **INVISIBLE**
- **OFFLINE**
- **UNKNOWN**
---
## Set<[Role](#Role)>
A comma separated list of discord role names or mentions

Examples:
- @role1,@role2
---
## TextChannel
A discord guild channel name or mention

Examples:
- #channel
---
## ICategorizableChannel
A categorized discord guild channel name or mention

Examples:
- #channel
---
## DBAlliancePosition
An in-game position

`No examples provided`

---
## Map<[ResourceType](#ResourceType), [Double](#Double)>
A comma separated list of resources and their amounts

Examples:
- {money=1.2,food=6}
- food 5,money 3
- 5f 3$ 10.5c
- $53
- {food=1}*1.5
---
## Map<[ResourceType](#ResourceType), [Double](#Double)>\[AllianceDepositLimit\]
A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance

Examples:
- {money=1.2,food=6}
- food 5,money 3
- 5f 3$ 10.5c
- $53
---
## Map<[ResourceType](#ResourceType), [Double](#Double)>\[NationDepositLimit\]
A comma separated list of resources and their amounts, which will be restricted by an nations's account balance

Examples:
- {money=1.2,food=6}
- food 5,money 3
- 5f 3$ 10.5c
- $53
---
## Key
Locutus guild settings

Options:
- **ALLIANCE_ID**
> Your alliance id. `null` if no alliance

- **API_KEY**
> APi key found on: <https://politicsandwar.com/account/>.

- **ESPIONAGE_ALERT_CHANNEL**
> The channel to get alerts when a member is spied

- **EMBASSY_CATEGORY**
> The name or id of the CATEGORY you would like embassy channels created in (for `/embassy`)

- **ASSIGNABLE_ROLES**
> Map roles that can be assigned (or removed). See ``/self create`` `/role removeAssignableRole` `/role add` `/role remove`

- **DEFENSE_WAR_CHANNEL**
> The #channel to receive alerts for defensive wars

- **OFFENSIVE_WAR_CHANNEL**
> The #channel to receive alerts for offensive wars

- **WAR_PEACE_ALERTS**
> The #channel to receive alerts for changes to any war peace offers

- **UNBLOCKADE_REQUESTS**
> The #channel to receive alerts for unblockade requests

- **BLOCKADED_ALERTS**
> The #channel to receive alerts for blockades

- **UNBLOCKADED_ALERTS**
> The #channel to receive alerts for unblockades

- **SHOW_ALLY_OFFENSIVE_WARS**
> Whether to show offensive war alerts for allies (true/false)

- **SHOW_ALLY_DEFENSIVE_WARS**
> Whether to show offensive war alerts for allies (true/false)

- **HIDE_APPLICANT_WARS**
> Whether to hide war alerts for applicants

- **MEMBER_CAN_SET_BRACKET**
> Whether members can use `/nation set taxbracket`

- **MEMBER_CAN_OFFSHORE**
> Whether members can use `/offshore send` (true/false)

- **MEMBER_CAN_WITHDRAW**
> Whether members can use `/transfer resources` or !grant` to access their own funds (true/false)

- **MEMBER_CAN_WITHDRAW_WARTIME**
> Whether members can withdraw during wartime (true/false)

- **MEMBER_CAN_WITHDRAW_IGNORES_GRANTS**
> Whether members's withdraw limit ignores their grants (true/false)

- **DISPLAY_ITEMIZED_DEPOSITS**
> Whether members's deposits are displayed by default with a breakdown of each category (true/false)

- **LOST_WAR_CHANNEL**
> The #channel to post wars when our side loses a war

- **WON_WAR_CHANNEL**
> The #channel to post wars when our side wins a war (only includes actives)

- **DEPOSIT_ALERT_CHANNEL**
> The #channel to receive alerts when a nation makes a deposit (this will no longer reliably alert)

- **WITHDRAW_ALERT_CHANNEL**
> The #channel to receive alerts when a nation requests a transfer

- **ADDBALANCE_ALERT_CHANNEL**
> The #channel to receive alerts when balance is added

- **BANK_ALERT_CHANNEL**
> The #channel to receive alerts e.g. for custom `!BankAlerts`

- **REROLL_ALERT_CHANNEL**
> The #channel to receive alerts for nation rerolls

- **DELETION_ALERT_CHANNEL**
> The channel to receive alerts when a nation deletes (in all of orbis)

- **AUTONICK**
> Options: { FALSE,LEADER,NATION,DISCORD }
See also: `/role clearNicks`

- **AUTOROLE**
> Options: { FALSE,ALL,ALLIES }
See also:
 - `/coalition create coalitionStr: MASKEDALLIANCES`
 - `/role clearAllianceRoles`
 - `/settings key: AUTOROLE_ALLIANCE_RANK`
 - `/settings key: AUTOROLE_TOP_X`

- **AUTOROLE_ALLIANCE_RANK**
> The ingame rank required to get an alliance role. (default: member) Options: { LEADER,HEIR,OFFICER,MEMBER,APPLICANT,REMOVE,BAN,UNBAN,INVITE,UNINVITE }

- **AUTOROLE_TOP_X**
> The number of top alliances to provide roles for, defaults to `0`

- **DO_NOT_RAID_TOP_X**
> The number of top alliances to include in the DNR defaults to `0`

- **AUTOROLE_ALLY_GOV**
> Whether to give gov/member roles to allies (this is intended for coalition servers), `true` or `false`

- **AUTOROLE_ALLY_ROLES**
> List of roles to autorole from ally servers
(this is intended for coalition servers to give gov roles to allies)

- **MENTION_MILCOM_FILTER**
> A nation filter to apply to limit what wars milcom gets pinged for. 

- **WAR_ALERT_FOR_OFFSHORES**
> Whether to do war alerts for offshore alliances

- **ENABLE_WAR_ROOMS**
> If war rooms should be enabled (i.e. auto generate a channel for wars against active nations)
Note: Defensive war channels must be enabled to have auto war room creation

- **WAR_SERVER**
> The guild to defer war rooms to

- **DELEGATE_SERVER**
> The guild to delegate unset settings to

- **FA_SERVER**
> The guild to defer coalitions to

- **RESOURCE_CONVERSION**
> If the alliance can convert resources to cash.
This is done virtually in `/deposits check`Resources are converted using market average
Use `#cash` as the note when depositing or transferring funds

- **DEPOSIT_INTEREST**
> 

- **TRADE_ALERT_CHANNEL**
> The #channel to receive alerts for trades

- **RECRUIT_MESSAGE_SUBJECT**
> The recruit message subject

- **RECRUIT_MESSAGE_CONTENT**
> The recruit message body

- **RECRUIT_MESSAGE_OUTPUT**
> The #channel to receive recruitment message output

- **RECRUIT_MESSAGE_DELAY**
> The amount of time to delay recruitment messages by

- **BEIGE_ALERT_CHANNEL**
> The #channel to receive alerts when a raid target leaves beige.
`/role setAlias locutusRole: BEIGE_ALERT` must also be set and have members in range

- **ENEMY_BEIGED_ALERT**
> The #channel to receive alerts when an enemy gets beiged

- **ENEMY_BEIGED_ALERT_VIOLATIONS**
> The #channel to receive alerts when an enemy gets beiged (without reason)

- **REQUIRED_INTERNAL_TAXRATE**
> This setting maps nation filters to internal tax rate for bulk automation.
To list nations current rates: `/tax listBracketAuto`
To bulk move nations: `/nation set taxinternal`
Tax rate is in the form: `money/rss`
In the form: 
```
#cities<10:100/100
#cities>=10:25/25
```
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

- **REQUIRED_TAX_BRACKET**
> This setting maps nation filters to ingame tax id for bulk automation.
To list nations current rates: `/tax listBracketAuto`
To bulk move nations: `/nation set taxbracketAuto`
In the form:
```
#cities<10:1234
#cities>=10:5678
```
All nation filters are supported
Priority is first to last (so put defaults at the bottom)

- **REQUIRED_MMR**
> A list of filters to required MMR.
In the form:
```
#cities<10:505X
#cities>=10:0250
```
All nation filters are supported

- **ALLOWED_BEIGE_REASONS**
> A list of city ranges to beige reasons that are permitted.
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

Also set: `/coalition create` with ENEMIES: `Enemies`

- **ENEMY_ALERT_CHANNEL**
> The #channel to receive alerts when an enemy nation leaves beige

- **BOUNTY_ALERT_CHANNEL**
> The channel to receive alerts when a bounty is placed

- **TREASURE_ALERT_CHANNEL**
> The channel to receive alerts when a bounty is placed

- **MEMBER_REBUY_INFRA_ALERT**
> The channel to receive alerts when a member buys infra

- **MEMBER_LEAVE_ALERT_CHANNEL**
> The channel to receive alerts when a member leaves

- **LOW_TIER_BUY_CITY_ALERTS**
> The channel to receive alerts when a <c10 member buys a city

- **INTERVIEW_INFO_SPAM**
> The channel to receive info spam about expired interview channels

- **INTERVIEW_PENDING_ALERTS**
> The channel to receive alerts when a member requests an interview

- **ARCHIVE_CATEGORY**
> The name or id of the CATEGORY you would like `/channel close current` to move channels to

- **RESOURCE_REQUEST_CHANNEL**
> The #channel for users to request resources in.
For multiple alliances, use the form:
```
#defaultChannel
alliance1:#channel
```


- **GRANT_REQUEST_CHANNEL**
> The #channel for users to request grants in

- **TREATY_ALERTS**
> The #channel to receive alerts for treaty changes

- **ORBIS_LEADER_CHANGE_ALERT**
> The #channel to receive alerts when a nation is promoted to leader in an alliance (top 80)

- **ORBIS_OFFICER_LEAVE_ALERTS**
> The #channel to receive alerts when officers leave an alliance  (top 50)

- **ORBIS_ALLIANCE_EXODUS_ALERTS**
> The #channel to receive alerts when multiple 5+ members leave an alliance  (top 80)

- **ORBIS_OFFICER_MMR_CHANGE_ALERTS**
> The #channel to receive alerts when gov members increase MMR (top 80)

- **ENEMY_MMR_CHANGE_ALERTS**
> The #channel to receive alerts when a member in `enemies` coalitions changes MMR

- **ESCALATION_ALERTS**
> The #channel to receive alerts for war escalation alerts in orbis

- **ACTIVITY_ALERTS**
> The #channel to receive alerts for activity (e.g. pre blitz)

- **BANKER_WITHDRAW_LIMIT**
> The daily withdraw limit (from the offshore) of non admins

- **BANKER_WITHDRAW_LIMIT_INTERVAL**
> The time period the withdraw limit applies to (defaults to 1 day)

- **TAX_BASE**
> The internal tax amount ($/rss) in the format e.g. `25/25` to be excluded in deposits.
Defaults to `100/100` (i.e. no taxes are included in depos).
Setting is retroactive. See also: `/nation set taxinternal`

- **MEMBER_AUDIT_ALERTS**
> The #channel to ping members about audits

- **DISABLED_MEMBER_AUDITS**
> A comma separated list of audit types to ignore: { GRAY,HIGH_INFRA,RAIDING_W_TANKS,UNPROFITABLE_FARMS,UNEVEN_INFRA,WIND_POWER,WAR_TYPE_NOT_RAID,WAR_POLICY,INACTIVE }

- **GRANT_ALERT_CHANNEL**
> A #channel to alert when a member's timer expires

- **WARCHEST_PER_CITY**
> Amount of warchest to recommend per city in form `{steel=1234,aluminum=5678,gasoline=69,munitions=420}`

- **REWARD_REFERRAL**
> The reward (resources) for referring a nation in the form `{food=1,money=3.2}`

- **REWARD_MENTOR**
> The reward (resources) for mentoring a nation in the form `{food=1,money=3.2}`

- **PUBLIC_OFFSHORING**
> Public offshores allow other alliances to see and register to use this alliance as an offshore without approval

- **CHANNEL_BLACKLIST**
> List of channels to disable Locutus in

- **CHANNEL_WHITELIST**
> List of channels to whitelist Locutus in

- **MEMBER_REWARDS**
> A map of rewards to give members e.g.
```
#wars_won>50:{food=5,munitions=1}
#cities>5,#correctalliancemmr=1:{coal=1}
```


- **FA_CONTACT_SHEET**
> 

- **TRANSFER_SHEET**
> 

- **BANK_TRANSACTION_SHEET**
> 

- **NOTE_SHEET**
> 

- **IA_SHEET**
> 

- **WAR_BUILDUP_SHEET**
> 

- **GRANT_SHEET**
> 

- **COALITION_SHEET**
> 

- **NATION_SHEET**
> 

- **DESERTER_SHEET**
> 

- **MAIL_RESPONSES_SHEET**
> 

- **ALLIANCES_SHEET**
> 

- **ROI_SHEET**
> 

- **TAX_SHEET**
> 

- **TAX_RECORD_SHEET**
> 

- **TAX_GRAPH_SHEET**
> 

- **WAR_SHEET**
> 

- **ACTIVE_COMBATANT_SHEET**
> 

- **COUNTER_SHEET**
> 

- **MMR_SHEET**
> 

- **SPYOP_SHEET**
> 

- **DEPOSITS_SHEET**
> 

- **TAX_BRACKET_SHEET**
> 

- **STOCKPILE_SHEET**
> 

- **WAR_COST_SHEET**
> 

- **CURRENT_LOOT_SHEET**
> 

- **WAR_COST_BY_ALLIANCE_SHEET**
> 

- **WAR_COST_BY_RESOURCE_SHEET**
> 

- **ACTIVITY_SHEET**
> 

- **CITY_GRAPH_SHEET**
> 

- **WAR_COST_BY_CITY_SHEET**
> 

- **MILITARY_GRAPH_SHEET**
> 

- **REVENUE_SHEET**
> 

- **REVENUE_BY_ALLIANCE**
> 

- **PROJECT_SHEET**
> 

- **INTERVIEW_SHEET**
> 

- **NATION_META_SHEET**
> 

- **TRADE_PROFIT_SHEET**
> 

- **TRADE_VOLUME_SHEET**
> 

- **MMR_BY_SCORE_SHEET**
> 

- **WARCHEST_SHEET**
> 

---
## WarStatus
A war status

Options:
- **ACTIVE**
- **DEFENDER_VICTORY**
- **ATTACKER_VICTORY**
- **PEACE**
- **DEFENDER_OFFERED_PEACE**
- **ATTACKER_OFFERED_PEACE**
- **EXPIRED**
---
## MilitaryUnit
Military unit name

Options:
- **SOLDIER**
- **TANK**
- **AIRCRAFT**
- **SHIP**
- **MONEY**
- **MISSILE**
- **NUKE**
- **SPIES**
---
## Operation
Math comparison operation

Options:
- **LESSER_EQUAL**
- **GREATER_EQUAL**
- **NOT_EQUAL**
- **EQUAL**
- **GREATER**
- **LESSER**
---
## Map<[MilitaryUnit](#MilitaryUnit), [Long](#Long)>
A comma separated list of units and their amounts

Examples:
- {soldiers=12,tanks=56}
---
## Set<[AllianceMetric](#AllianceMetric)>
A comma separated list of alliance metrics

`No examples provided`

---
## ResourceType
The name of a resource

Options:
- **MONEY**
- **CREDITS**
- **FOOD**
- **COAL**
- **OIL**
- **URANIUM**
- **LEAD**
- **IRON**
- **BAUXITE**
- **GASOLINE**
- **MUNITIONS**
- **STEEL**
- **ALUMINUM**
---
## DBNation
nation id, name or url

Examples:
- Borg
- <@664156861033086987>
- Danzek
- 189573
- https://politicsandwar.com/nation/id=189573
---
## TaxBracket
A tax id or url

Examples:
- tax_id=1234
- https://politicsandwar.com/index.php?id=15&tax_id=1234
---
## Roles
A discord role name, mention or id

Options:
- **REGISTERED: `auto role for anyone who is verified with the bot`**
- **MEMBER: `Members can run commands`**
- **ADMIN: `Admin has access to alliance / guild management commands`**
- **MILCOM: `Access to milcom related commands`**
- **MILCOM_NO_PINGS: `Access to milcom related commands - doesn't receive pings`**
- **ECON: `Has access to econ gov commands`**
- **ECON_STAFF: `Has access to basic econ commands`**
- **ECON_GRANT_ALERTS: `Gets pinged for member grant requests`**
- **ECON_DEPOSIT_ALERTS: `Gets pinged when there is a deposit`**
- **ECON_WITHDRAW_ALERTS: `Gets pinged when there is a withdrawal`**
- **ECON_WITHDRAW_SELF: `Can withdraw own funds`**
- **ECON_GRANT_SELF: `Role to allow member to grant themselves`**
- **FOREIGN_AFFAIRS: `Role required to see other alliance's embassy channel`**
- **FOREIGN_AFFAIRS_STAFF: `Role for some basic FA commands`**
- **INTERNAL_AFFAIRS: `Access to IA related commands`**
- **INTERNAL_AFFAIRS_STAFF: `Role for some basic IA commands`**
- **APPLICANT: `Applying to join the alliance (this role doesn't grant any elevated permissions)`**
- **INTERVIEWER: `Role to get pinged when a user requests an interview`**
- **MENTOR: `Role to get pinged when a user requests mentoring (can be same as interviewer)`**
- **GRADUATED: `Members with this role will have their interview channels archived`**
- **RECRUITER: `Role to get pinged for recruitment messages (if enabled)`**
- **TRADE_ALERT: `Gets pinged for trade alerts`**
- **BEIGE_ALERT: `Gets pinged when a nation leaves beige (in their score range), and they have a slot free`**
- **BEIGE_ALERT_OPT_OUT: `Overrides the beige alert role`**
- **BOUNTY_ALERT: `Gets pings when bounties are placed in their score range`**
- **WAR_ALERT_OPT_OUT: `Opt out of received war target alerts`**
- **AUDIT_ALERT_OPT_OUT: `Opt out of received audit alerts`**
- **BLITZ_PARTICIPANT: `Opt in to blitz participation (clear this regularly)`**
- **BLITZ_PARTICIPANT_OPT_OUT: `Opt in to blitz participation (clear this regularly)`**
- **TEMP: `Role to signify temporary member`**
- **MAIL: `Can use mail commands`**
- **BLOCKADED_ALERT: `Gets alerts when you are blockaded`**
- **UNBLOCKADED_ALERT: `Gets alerts when you are unblockaded`**
- **UNBLOCKADED_GOV_ROLE_ALERT: `Gets alerts when any member is fully unblockaded`**
- **TREASURE_ALERT: `Gets alerts in the TREASURE_ALERT_CHANNEL if a treasure is spawning in their range`**
- **TREASURE_ALERT_OPT_OUT: `Does not receive treasure alerts (even with the treasure alert role)`**
- **ENEMY_BEIGE_ALERT_AUDITOR: `Role to receive pings when an enemy gets beiged`**
---
## Set<[DBNation](#DBNation)>
A comma separated list of nations, alliances and filters

Examples:
- borg,AA:Cataclysm,#position>1
---
## DepositTypeInfo
A DepositType optionally with a value and a city tag

Examples:
- #grant #city=1
---
## DBWar
A war id or url

Examples:
- https://politicsandwar.com/nation/war/timeline/war=1234
---
## CityBuild
City build json or url

Examples:
- city/id=371923
- {city-json}
- city/id=1{json-modifiers}
---
## DBCity
City url

Examples:
- city/id=371923
---
## CityRanges
A range of city counts (inclusive)

Examples:
- c1-10
- c11+
---
## MMRInt
4 whole numbers representing barracks,factory,hangar,drydock

Examples:
- 5553
- 0/2/5/0
---
## MMRDouble
4 decimal numbers representing barracks, factory, hangar, drydock

Examples:
- 0.0/2.0/5.0/0.0
- 5553
---
## TaxRate
A tax rate in the form of `money/rss`

Examples:
- 25/25
---
## NationPlaceholder
See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>

Examples:
- {nation}
---
## Set<[Operation](#Operation)>
A comma separated list of spy operation types

`No examples provided`

---
## NationList
A comma separated list of nations, alliances and filters

Examples:
- borg,AA:Cataclysm,#position>1
---
## Set<[Continent](#Continent)>
A comma separated list of continents, or `*`

`No examples provided`

---
## Set<[Project](#Project)>
A comma separated list of alliance projects

`No examples provided`

---
## Set<[AuditType](#AuditType)>
A comma separated list of audit types

`No examples provided`

---
## Project
A project name. Replace spaces with `_`. See: <https://politicsandwar.com/nation/projects/>

Examples:
- ACTIVITY_CENTER
---
## Set<[NationAttribute](#NationAttribute)>
A comma separated list of nation attributes

Examples:
- warpolicy,color
---
## Coalition
One of the default Locutus coalition names

Options:
- **DNR: `Alliances to inclide members and applicants in the Do Not Raid list`**
- **DNR_MEMBER: `Alliances to include members of in the Do Not Raid list`**
- **CAN_RAID: `Alliances to not include in the Do Not Raid list`**
- **FA_FIRST: `Alliances to e.g. request peace before countering`**
- **CAN_RAID_INACTIVE: `Alliances to not include inactives in the Do Not Raid list`**
- **COUNTER: `Alliances to always counter`**
- **IGNORE_FA: `Alliances to not ping fa for`**
- **ENEMIES: `Enemies`**
- **ALLIES: `Allies`**
- **MASKEDALLIANCES: `Additional alliances to mask with `/role autoassign` (if alliance masking is enabled)`**
- **TRADE: ``**
- **OFFSHORE: `Alliances that this guild offshores to`**
- **OFFSHORING: `Alliances that offshore to this alliance's bank`**
- **TRACK_DEPOSITS: `Alliances to track the deposits of`**
- **UNTRACKED: `Dont track war alerts from these alliances`**
- **WHITELISTED: `Is whitelisted to use locutus commands (root admin)`**
- **WHITELISTED_AUTO: `Auto generated whitelist, any changes will be reverted`**
- **RAIDPERMS: `Root coalition - for allowing access to raid tools`**
- **FROZEN_FUNDS: `Funds frozen by game admin or by member ban ingame`**
---
## Set<[DBAlliance](#DBAlliance)>
A comma separated list of alliances

Examples:
- Cataclysm,790
---
## Set<[WarType](#WarType)>
A comma separated list of war declaration types

Examples:
- ATTRITION,RAID
---
## Set<[AttackType](#AttackType)>
A comma separated list of attack types

Examples:
- GROUND,VICTORY
---
## List<[ResourceType](#ResourceType)>
A comma separated list of resource types

Examples:
- aluminum
- money
- `*`
- manu
- raws
- !food
---
## Set<[WarStatus](#WarStatus)>
A comma separated list of war statuses

Examples:
- ACTIVE,EXPIRED
---
## NationLootType
The reason for a nation's loot being known

Options:
- **ESPIONAGE**
- **WAR_LOSS**
- **ESTIMATE**
---
## AttackType
An attack type

Options:
- **GROUND**
- **VICTORY**
- **FORTIFY**
- **Alliance Loot**
- **Airstrike Infrastructure**
- **Airstrike Soldiers**
- **Airstrike Tanks**
- **Airstrike Money**
- **Airstrike Ships**
- **Dogfight**
- **NAVAL**
- **PEACE**
- **MISSILE**
- **NUKE**
---
## Rank
One of the default in-game position levels

Options:
- **leader**
- **heir**
- **officer**
- **member**
- **applicant**
- **remove**
- **ban**
- **unban**
- **invite**
- **uninvite**
---
## DepositType
A note to use for a bank transfer

Options:
- **DEPOSIT**
- **TAX**
- **LOAN**
- **GRANT**
- **IGNORE**
- **CITY**
- **PROJECT**
- **INFRA**
- **LAND**
- **BUILD**
- **WARCHEST**
- **EXPIRE**
---
## WarType
A war declaration type

Options:
- **raid**
- **ordinary**
- **attrition**
- **nuclear**
---
## ReportType
`No description provided`

Options:
- **MULTI**
- **REROLL**
- **STEALING**
- **DEFAULT**
- **LEAKING**
- **BEHAVIOR**
- **FA_BLUNDER**
---
## ClearRolesEnum
Types of users to clear roles of

Options:
- **UNUSED**
- **ALLIANCE**
- **UNREGISTERED**
---
## Safety
Spy safety level

Options:
- **QUICK**
- **NORMAL**
- **COVERT**
---
## Continent
Continent name

Options:
- **NORTH_AMERICA**
- **SOUTH_AMERICA**
- **EUROPE**
- **AFRICA**
- **ASIA**
- **AUSTRALIA**
- **ANTARCTICA**
---
## AlliancePermission
In-game permission in an alliance

Options:
- **VIEW_BANK**
- **WITHDRAW_BANK**
- **CHANGE_PERMISSIONS**
- **SEE_SPIES**
- **SEE_RESET_TIMERS**
- **TAX_BRACKETS**
- **POST_ANNOUNCEMENTS**
- **MANAGE_ANNOUNCEMENTS**
- **ACCEPT_APPLICANTS**
- **REMOVE_MEMBERS**
- **EDIT_ALLIANCE_INFO**
- **MANAGE_TREATIES**
- **MANAGE_MARKET_SHARE**
- **MANAGE_EMBARGOES**
- **PROMOTE_SELF_TO_LEADER**
---
## BeigeAlertMode
A mode for receiving alerts when a nation leaves beige

Options:
- **NO_ALERTS**
- **INACTIVE_NONES**
- **NONES**
- **NONES_INACTIVE_APPS**
- **ANYONE_NOT_BLACKLISTED**
---
## TreatyType
An in-game treaty type

Options:
- **NONE**
- **MDP**
- **MDOAP**
- **ODP**
- **ODOAP**
- **PROTECTORATE**
- **PIAT**
- **NAP**
- **NPT**
---
## AllianceMetric
A locutus metric for alliances

Options:
- **SOLDIER**
- **SOLDIER_PCT**
- **TANK**
- **TANK_PCT**
- **AIRCRAFT**
- **AIRCRAFT_PCT**
- **SHIP**
- **SHIP_PCT**
- **INFRA**
- **INFRA_AVG**
- **LAND**
- **LAND_AVG**
- **SCORE**
- **SCORE_AVG**
- **CITY**
- **CITY_AVG**
- **MEMBERS**
- **MEMBERS_ACTIVE_1W**
- **VM**
- **INACTIVE_1W**
- **VM_PCT**
- **INACTIVE_PCT**
- **WARCOST_DAILY**
- **REVENUE**
- **OFFENSIVE_WARS**
- **OFFENSIVE_WARS_AVG**
- **DEFENSIVE_WARS**
- **DEFENSIVE_WARS_AVG**
- **REVENUE_MONEY**
- **REVENUE_FOOD**
- **REVENUE_COAL**
- **REVENUE_OIL**
- **REVENUE_URANIUM**
- **REVENUE_LEAD**
- **REVENUE_IRON**
- **REVENUE_BAUXITE**
- **REVENUE_GASOLINE**
- **REVENUE_MUNITIONS**
- **REVENUE_STEEL**
- **REVENUE_ALUMINUM**
- **BARRACKS_PCT**
- **FACTORY_PCT**
- **HANGAR_PCT**
- **DRYDOCK_PCT**
- **INFRA_VALUE**
- **LAND_VALUE**
- **PROJECT_VALUE**
- **CITY_VALUE**
---
## Set<[NationOrAllianceOrGuildOrTaxid](#NationOrAllianceOrGuildOrTaxid)>
A comma separated list of nations, alliances, guild ids and tax ids or urls

Examples:
- borg,AA:Cataclysm,647252780817448972
---
## NationOrAllianceOrGuildOrTaxid
A nation or alliance name, url or id, or a guild id, or a tax id or url

Examples:
- Borg
- alliance/id=7452
- 647252780817448972
- tax_id=1234
---
## Set<[NationAttributeDouble](#NationAttributeDouble)>
A comma separated list of numeric nation attributes

Examples:
- score,soldiers
---
## BeigeAlertRequiredStatus
A discord status for receiving alerts when a nation leaves beige

Options:
- **ONLINE**
- **ONLINE_AWAY**
- **ONLINE_AWAY_DND**
- **ANY**
---
## Set<[NationOrAllianceOrGuild](#NationOrAllianceOrGuild)>
A comma separated list of nations, alliances and guild ids

Examples:
- borg,AA:Cataclysm,647252780817448972
---
## NationOrAllianceOrGuild
A nation or alliance name, url or id, or a guild id

Examples:
- Borg
- alliance/id=7452
- 647252780817448972
---
## DBAlliance
An alliance name id or url

Examples:
- 'Error 404'
- 7413
- https://politicsandwar.com/alliance/id=7413
---
## NationOrAlliance
A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

Examples:
- Borg
- https://politicsandwar.com/alliance/id=1234
- aa:1234
---
## Set<[NationOrAlliance](#NationOrAlliance)>
A comma separated list of nations and alliances

Examples:
- borg,AA:Cataclysm
---
## NationAttributeDouble
A numeric nation attribute. See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>

Examples:
- score
- ships
- land
---
## NationAttribute
A nation attribute. See: <https://github.com/xdnw/locutus/wiki/Nation-Filters>

Examples:
- color
- war_policy
- continent
---
## TransferSheet
A google spreadsheet id or url. Must have a `nation` or `leader` column as well as the names of each resource

Examples:
- sheet:1X2Y3Z4
- https://docs.google.com/spreadsheets/d/1X2Y3Z4/edit#gid=0
---
## SpreadSheet
A google spreadsheet id or url

Examples:
- sheet:1X2Y3Z4
- https://docs.google.com/spreadsheets/d/1X2Y3Z4/edit#gid=0
---
