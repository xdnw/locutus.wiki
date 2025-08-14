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


## /admin bot import_emojis
Import all emojis from another guild

**Arguments:**

`<guild>` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /admin bot remove_deleted_offshores
Remove deleted alliances or guilds from a coalition
Note: Do not remove deleted offshores or banks if you want to use their previous transactions in deposit calculations

**Arguments:**

`<coalition>` - [Coalition](arguments#coalition)
One of the default Bot coalition names

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /admin command format_for_nations
Format a command for each nation, and run it as yourself

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<command>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /admin debug msg_info
`This command is public`

View a list of reactions on a message sent by or mentioning the bot

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`[-i useIds]` - [boolean](arguments#boolean)
List the ids of users who reacted

---

## /admin debug trade_id
`This command is public`

View info about trades with a given id

**Arguments:**

`<ids>` - [Set&lt;Integer&gt;](arguments#setinteger)

---

## /admin list login_times
Generate a sheet of recorded login times for a set of nations within a time range

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<cutoff>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /admin list multis
List players currently sharing a network or an active ban

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-e listExpired]` - [boolean](arguments#boolean)
`[-a onlySameAlliance]` - [boolean](arguments#boolean)
`[-t onlySimilarTime]` - [Long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date
`[-d sortByAgeDays]` - [boolean](arguments#boolean)
`[-l sortByLogin]` - [boolean](arguments#boolean)
`[-f forceUpdate]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /admin list multis_land
Generate a sheet of nation customization (or lack thereof), and mark specific nation ids in the sheet with the ids provided

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-m mark]` - [Set&lt;DBNation&gt;](arguments#setdbnation)

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /admin set_v2
`This command is public`

Set the v2 flag

**Arguments:**

`<value>` - [boolean](arguments#boolean)

---

## /admin sync syncNations
`This command is public`

Fetch and update nations from the API
If no nations are specified, then all will be fetched
Note: This does not update cities

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-d dirtyNations]` - [boolean](arguments#boolean)

---

## /admin sync warrooms
Sync and debug war rooms

**Arguments:**

`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN/MILCOM, any)](permissions#role)

---

## /admin sync2 mail
Force a fetch and update of mail for a nation

**Arguments:**

`[account]` - [DBNation](arguments#dbnation)
nation id, name or url

**Permission:**
- [Role(MAIL)](permissions#role)

---

## /alerts audit optout
Toggle your opt out of audit alerts

`This command has no arguments`


**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /alerts bank list
List your subscriptions to large bank transfers

`This command has no arguments`


**Permission:**
- [Whitelist](permissions#whitelist)
- [Role(MEMBER)](permissions#role)

---

## /alerts bank min_value
Set the required transfer market value required for automatic bank alerts
Defaults to $100m, minimum value of 100m

**Arguments:**

`<requiredValue>` - [double](arguments#double)
Require the bank transfer to be worth this much
Resources are valued at weekly market average prices
(A decimal number)

**Permission:**
- [Coalition(RAIDPERMS: `Root coalition- for allowing access to raid tools`)](permissions#coalition)

---

## /alerts bank subscribe
Get an alert when a nation or alliance sends a large bank transfer
Use `*` to subscribe to all nations

**Arguments:**

`<nation_or_alliances>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances
`<send_or_receive>` - [String](arguments#string)
A single line of text
`<amount>` - [long](arguments#long)
A whole number
`<duration>` - [long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date

**Permission:**
- [Whitelist](permissions#whitelist)
- [Role(MEMBER)](permissions#role)

---

## /alerts bank unsubscribe
Remove your subscriptions to large bank transfers

**Arguments:**

`<nation_or_alliances>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances

**Permission:**
- [Whitelist](permissions#whitelist)
- [Role(MEMBER)](permissions#role)

---

## /alerts beige beigeAlert
Set a reminder for when a nation leaves beige or VM

**Arguments:**

`<targets>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[requiredLoot]` - [Double](arguments#double)
Require targets to have at least this much loot
Resources are valued at weekly market average prices
(A decimal number)
`[-s allowOutOfScore]` - [boolean](arguments#boolean)
Allow targets this much ns below your score range

**Permission:**
- [Whitelist](permissions#whitelist)
- [Coalition(RAIDPERMS: `Root coalition- for allowing access to raid tools`)](permissions#coalition)
- [Role(BEIGE_ALERT)](permissions#role)

---

## /alerts beige beigeAlertMode
Set the types of nations to receive automatic beige alerts for

**Arguments:**

`<mode>` - [BeigeAlertMode](arguments#beigealertmode)
A mode for receiving alerts when a nation leaves beige

**Permission:**
- [Whitelist](permissions#whitelist)
- [Role(BEIGE_ALERT/BEIGE_ALERT_OPT_OUT, any)](permissions#role)
- [Coalition(RAIDPERMS: `Root coalition- for allowing access to raid tools`)](permissions#coalition)

---

## /alerts beige beigeAlertOptOut
Opt out of beige alerts

`This command has no arguments`


**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /alerts beige beigeAlertRequiredLoot
Set the required amount of loot for automatic beige alerts
Defaults to $15m

**Arguments:**

`<requiredLoot>` - [double](arguments#double)
Require the target to have at least this much estimated loot
Resources are valued at weekly market average prices
(A decimal number)

**Permission:**
- [Whitelist](permissions#whitelist)
- [Coalition(RAIDPERMS: `Root coalition- for allowing access to raid tools`)](permissions#coalition)

---

## /alerts beige beigeAlertRequiredStatus
Only get the automatic beige alerts if you have the online status on discord
Note: You will still receive alerts for targets you have subscribed to via `/alerts beige beigereminders`

**Arguments:**

`<status>` - [BeigeAlertRequiredStatus](arguments#beigealertrequiredstatus)
A discord status for receiving alerts when a nation leaves beige

**Permission:**
- [Whitelist](permissions#whitelist)
- [Coalition(RAIDPERMS: `Root coalition- for allowing access to raid tools`)](permissions#coalition)

---

## /alerts beige beigeReminders
List your current beige reminders

`This command has no arguments`


**Permission:**
- [Whitelist](permissions#whitelist)
- [Coalition(RAIDPERMS: `Root coalition- for allowing access to raid tools`)](permissions#coalition)

---

## /alerts beige removeBeigeReminder
`This command is public`

Remove your beige reminders

**Arguments:**

`<nationsToRemove>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## /alerts beige setBeigeAlertScoreLeeway
Allow receiving automatic beige alerts a certain nation score below your current war range

**Arguments:**

`<scoreLeeway>` - [double](arguments#double)
A decimal number

**Permission:**
- [Whitelist](permissions#whitelist)
- [Coalition(RAIDPERMS: `Root coalition- for allowing access to raid tools`)](permissions#coalition)

---

## /alerts beige test_auto
View and test that the current automatic beige alert settings allow for notification

`This command has no arguments`


**Permission:**
- [Whitelist](permissions#whitelist)
- [Role(BEIGE_ALERT/BEIGE_ALERT_OPT_OUT, any)](permissions#role)
- [Coalition(RAIDPERMS: `Root coalition- for allowing access to raid tools`)](permissions#coalition)

---

## /alerts bounty opt_out
`This command is public`

Toggle your opt out of bounty alerts

`This command has no arguments`


---

## /alerts enemy optout
`This command is public`

Toggle your opt out of enemy alerts

`This command has no arguments`


---

## /alerts login
`This command is public`

Get an alert on discord when a target logs in within the next 5 days
Useful if you want to know when they might defeat you in war or perform an attack

**Arguments:**

`<target>` - [DBNation](arguments#dbnation)
nation id, name or url
`[-w doNotRequireWar]` - [boolean](arguments#boolean)

---

## /alerts trade list
`This command is public`

View your trade alert subscriptions

`This command has no arguments`


---

## /alerts trade margin
Create an alert for specific differences between buy and sell prices for in-game resource trades

**Arguments:**

`<resources>` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
A comma separated list of resource types
`<aboveOrBelow>` - [String](arguments#string)
A single line of text
`<ppu>` - [int](arguments#int)
Price per unit
(A whole number)
`<duration>` - [long\[Timediff\]](arguments#longtimediff)
How long to subscribe for
(A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [Whitelist](permissions#whitelist)

---

## /alerts trade mistrade
Create an alert when an in-game trade for a resource is past the top price point of the opposite buy or sell offer

**Arguments:**

`<resources>` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
A comma separated list of resource types
`<aboveOrBelow>` - [String](arguments#string)
A single line of text
`<ppu>` - [int](arguments#int)
Price per unit
(A whole number)
`<duration>` - [long\[Timediff\]](arguments#longtimediff)
How long to subscribe for
(A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [Whitelist](permissions#whitelist)

---

## /alerts trade no_offers
Create an alert when there are no standing offers for resources in-game

**Arguments:**

`<resources>` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
A comma separated list of resource types
`<duration>` - [long\[Timediff\]](arguments#longtimediff)
How long to subscribe for
(A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [Whitelist](permissions#whitelist)

---

## /alerts trade price
Create an alert when an in-game trade for a resource at an absolute price point

**Arguments:**

`<resource>` - [ResourceType](arguments#resourcetype)
The name of a resource
`<buyOrSell>` - [String](arguments#string)
A single line of text
`<aboveOrBelow>` - [String](arguments#string)
`<ppu>` - [int](arguments#int)
Price per unit
(A whole number)
`<duration>` - [long\[Timediff\]](arguments#longtimediff)
How long to subscribe for
(A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Permission:**
- [Role(TRADE_ALERT)](permissions#role)
- [Whitelist](permissions#whitelist)

---

## /alerts trade undercut
Create an alert when a top offer you have in-game is undercut by another nation

**Arguments:**

`<resources>` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
A comma separated list of resource types
`<buyOrSell>` - [String](arguments#string)
A single line of text
`<duration>` - [long\[Timediff\]](arguments#longtimediff)
How long to subscribe for
(A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [Whitelist](permissions#whitelist)

---

## /alerts trade unsubscribe
`This command is public`

Unsubscribe from trade alerts

**Arguments:**

`<resource>` - [ResourceType](arguments#resourcetype)
The name of a resource

---

## /alliance cost
`This command is public`

Get the value of nations including their cities, projects and units

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-u update]` - [boolean](arguments#boolean)
`[-p includeProjects]` - [Set&lt;Project&gt;](arguments#setproject)
Only include the cost of specific projects
(A comma separated list of nation projects)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## /alliance edit
Edit an attribute of your in-game alliance
Attributes match the in-game fields and are case sensitive
Run the command without arguments to get a list of attributes

**Arguments:**

`<alliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url
`[attribute]` - [String](arguments#string)
A single line of text
`[value]` - [String\[TextArea\]](arguments#stringtextarea)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /alliance listAllianceMembers
List all in-game alliance members

**Arguments:**

`<page>` - [int](arguments#int)
A whole number

**Permission:**
- [IsAlliance](permissions#isalliance)

---

## /alliance stats attribute_ranking
`This command is public`

Rank alliances by an alliance attribute

**Arguments:**

`<attribute>` - [TypedFunction&lt;DBAlliance,Double&gt;](arguments#typedfunctiondballiancedouble)
<https://github.com/xdnw/locutus/wiki/alliance_placeholders>
`[alliances]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`[-n num_results]` - [Integer](arguments#integer)
A whole number
`[-r reverseOrder]` - [boolean](arguments#boolean)
`[-f uploadFile]` - [boolean](arguments#boolean)
`[-h highlight]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)

---

## /alliance stats compare_past_positions
`This command is public`

Compare historical positions of nations then and now

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<snapshotDate>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## /alliance stats loot_ranking
`This command is public`

Get the largest alliance bank loot per score

**Arguments:**

`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-t show_total]` - [boolean](arguments#boolean)
Display the estimated bank size instead of per score
`[-f attach_file]` - [boolean](arguments#boolean)
`[-min min_score]` - [Double](arguments#double)
Ignore alliances without nations above a certain score
(A decimal number)
`[-max max_score]` - [Double](arguments#double)
Ignore alliances without nations below a certain score
(A decimal number)
`[-h highlight]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`[-n num_results]` - [Integer](arguments#integer)
A whole number

---

## /alliance stats merges
List the potential alliance merges over a period of time
Determined by finding alliances where a large percent of members leave to join another alliance

**Arguments:**

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-t threshold]` - [Double](arguments#double)
Required percent of departures percent(between 0 and 1)
Default: 0.3
(A decimal number)
`[-w dayWindow]` - [Integer](arguments#integer)
Number of days to check the departures over
Default: 30
(A whole number)
`[-m minMembers]` - [Integer](arguments#integer)
Minimum number of starting members per alliance
Default: 10
(A whole number)

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /alliance stats metricsByTurn
`This command is public`

Graph the metric over time for a coalition

**Arguments:**

`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`<coalition>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-s attach_sheet]` - [boolean](arguments#boolean)

---

## /alliance stats militarization
Get the militirization levels of top 80 alliances.
Each bar is segmented into four sections, from bottom to top: (soldiers, tanks, planes, ships)
Each alliance is grouped by sphere and color coded.

**Arguments:**

`[nations]` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-n top_n_alliances]` - [Integer](arguments#integer)
A whole number
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-t removeUntaxable]` - [boolean](arguments#boolean)
`[-i removeInactive]` - [boolean](arguments#boolean)
`[-a includeApplicants]` - [boolean](arguments#boolean)
`[-l snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /alliance stats militarization_time
`This command is public`

Graph militarization (soldier, tank, aircraft, ship) over time of an alliance

**Arguments:**

`<alliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url
`[start_time=7d]` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-e end_time]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-j attach_json]` - [boolean](arguments#boolean)
`[-c attach_csv]` - [boolean](arguments#boolean)
`[-s attach_sheet]` - [boolean](arguments#boolean)

---

## /alliance stats ranking
`This command is public`

Rank alliances by a metric

**Arguments:**

`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`[alliances]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`[-r reverseOrder]` - [boolean](arguments#boolean)
`[-f uploadFile]` - [boolean](arguments#boolean)
`[-n num_results]` - [Integer](arguments#integer)
A whole number
`[-h highlight]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)

---

## /alliance stats rankingTime
`This command is public`

Rank alliances by a metric over a specified time period

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`<timeStart>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<timeEnd>` - [long\[Timestamp\]](arguments#longtimestamp)
`[-r reverseOrder]` - [boolean](arguments#boolean)
`[-f uploadFile]` - [boolean](arguments#boolean)
`[-n num_results]` - [Integer](arguments#integer)
A whole number
`[-h highlight]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)

---

## /announcement archive
Set the archive status of the bot's announcement

**Arguments:**

`<announcementId>` - [int](arguments#int)
A whole number
`[archive]` - [Boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS/MILCOM/ADMIN/FOREIGN_AFFAIRS/ECON, any)](permissions#role)

---

## /announcement create
Send an announcement to multiple nations, with random variations for each receiver


**Arguments:**

`<sendTo>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<subject>` - [String](arguments#string)
The subject used for sending an in-game mail if a discord direct message fails
(A single line of text)
`<announcement>` - [String\[TextArea\]](arguments#stringtextarea)
The message you want to send
(A single line of text)
`<replacements>` - [String\[TextArea\]](arguments#stringtextarea)
Lines of replacement words or phrases, separated by `|` for each variation
Add multiple lines for each replacement you want
You can use \n for newline for discord slash commands
(A single line of text)
`[-c channel]` - [MessageChannel](arguments#messagechannel)
The channel to post the announcement to (must be same server)
(A discord channel name or mention)
`[-b bottomText]` - [String](arguments#string)
The text to post in the channel below the hidden announcement (e.g. mentions)
(A single line of text)
`[-v requiredVariation=0]` - [Integer](arguments#integer)
The required number of differences between each message
(A whole number)
`[-r requiredDepth=0]` - [Integer](arguments#integer)
The required depth of changes from the original message
(A whole number)
`[-s seed]` - [Long](arguments#long)
Variation seed. The same seed will produce the same variations, otherwise results are random
(A whole number)
`[-m sendMail]` - [boolean](arguments#boolean)
If messages are sent in-game
`[-d sendDM]` - [boolean](arguments#boolean)
If messages are sent via discord direct message
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)
- [HasApi](permissions#hasapi)

---

## /announcement document
Create an embed to view a google document for multiple nations, with random variations for each receiver

**Arguments:**

`<original>` - [GoogleDoc](arguments#googledoc)
A google document id or url
`<sendTo>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<replacements>` - [String\[TextArea\]](arguments#stringtextarea)
Lines of replacement words or phrases, separated by `|` for each variation
Add multiple lines for each replacement you want
(A single line of text)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /announcement find
Find the announcement closest matching a message

**Arguments:**

`<announcementId>` - [int](arguments#int)
A whole number
`<message>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /announcement find_invite
Find the announcement for the closest matching invite

**Arguments:**

`<invite>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /announcement invite
Create, send and record unique invites to a set of nations
The invite can be sent via discord direct message, mail, viewed from an embed, or command
If `allowCreation` is not enabled, only a single invite will be created per nation; invites may expire and no new invites are permitted.

**Arguments:**

`<message>` - [String](arguments#string)
A single line of text
`<inviteTo>` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>
`[sendTo]` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date
`[-u maxUsesEach]` - [Integer](arguments#integer)
A whole number
`[-d sendDM]` - [boolean](arguments#boolean)
Send the invite via discord direct message
`[-m sendMail]` - [boolean](arguments#boolean)
`[-c allowCreation]` - [boolean](arguments#boolean)
Allow creating an invite when any nation matches `sendTo`, when they don't already have an invite, or theirs has expired
Invites can be created by using viewing the announcement embed or running the announcement view command
Defaults to false
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /announcement ocr
`This command is public`

Get the text from a discord image
It is recommended to crop the image first

**Arguments:**

`<discordImageUrl>` - [String](arguments#string)
A single line of text

---

## /announcement read
Mark an announcement by the bot as read/unread

**Arguments:**

`<ann_id>` - [int](arguments#int)
A whole number
`[markRead]` - [Boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /announcement view
View an announcement you have access to

**Arguments:**

`<ann_id>` - [int](arguments#int)
A whole number
`[-n nation]` - [DBNation](arguments#dbnation)
nation id, name or url

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /announcement watermark
`This command is public`

Add a watermark to a discord image
Use \n to add a new line
Default color will be light gray if image is dark and dark gray if image is light
Set `repeat: True` to repeat the watermark down the entire image

**Arguments:**

`<imageUrl>` - [String](arguments#string)
A single line of text
`<watermarkText>` - [String](arguments#string)
`[color]` - [Color](arguments#color)
A color name or hex code
`[opacity=0.05]` - [double](arguments#double)
A decimal number
`[font=Arial]` - [Font](arguments#font)
A font name
`[-r repeat]` - [boolean](arguments#boolean)

---

## /audit hasNotBoughtSpies
Returns the audit excerpt and lists nations who have not bought spies

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /audit run
Generate an audit report of a list of nations

**Arguments:**

`<nationList>` - [NationList](arguments#nationlist)
Nations to audit
(A comma separated list of nations, alliances and filters)
`[audits]` - [Set&lt;AuditType&gt;](arguments#setaudittype)
Only perform these audits (default: all)
(A comma separated list of audit types)
`[-u pingUser]` - [boolean](arguments#boolean)
Ping the user on discord with their audit
`[-m mailResults]` - [boolean](arguments#boolean)
Mail the audit to each nation in-game
`[-c postInInterviewChannels]` - [boolean](arguments#boolean)
Post the audit in the interview channels (if exists)
`[-s skipUpdate]` - [boolean](arguments#boolean)
Skip updating nation info from the game

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /audit sheet
Run audits on member nations and generate a google sheet of the results

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The nations to audit
Must be in your alliance
(A comma separated list of nations, alliances and filters)
`[-i includeAudits]` - [Set&lt;AuditType&gt;](arguments#setaudittype)
The audits to include in the sheet
Defaults to all audits
(A comma separated list of audit types)
`[-e excludeAudits]` - [Set&lt;AuditType&gt;](arguments#setaudittype)
The audits to exclude from the sheet
Defaults to none
(A comma separated list of audit types)
`[-u forceUpdate]` - [boolean](arguments#boolean)
Update nation information before running the audit
Otherwise the audit will be run on the last fetched info
`[-v verbose]` - [boolean](arguments#boolean)
Include full descriptions in the audit sheet results
Otherwise only raw data will be included
`[-n allowNonAlliance]` - [boolean](arguments#boolean)
`[-d skipDiscordAudits]` - [boolean](arguments#boolean)
`[-a skipApiAudits]` - [boolean](arguments#boolean)
`[-w warningOrHigher]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [IsAlliance](permissions#isalliance)
- [Role(INTERNAL_AFFAIRS_STAFF/MENTOR/INTERVIEWER, any)](permissions#role)

---

## /bank deposit
Instruct nations to deposit resources into the alliance bank
If multiple calculation options are set the largest values will be used

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
__Mode 1: Using a Sheet:__
> `[-s sheetAmounts]` - [TransferSheet](arguments#transfersheet)
> A spreadsheet of nations and amounts to deposit
> Columns must be named after the resource names
> (A google spreadsheet id or url. Must have a `nation` or `leader` column as well as the names of each resource)
__Mode 2: Specify an Amount:__
> `[-a amount]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
> Exact amount of resources to deposit (capped at resources on nation)
> Cannot be used with other deposit modes are set
> (A comma separated list of resources and their amounts)
__Mode 3: Calculate an Amount:__
> `[-r rawsDays]` - [Double](arguments#double)
> Number of days of city raw resource consumption to keep
> Recommended value: 5
> (A decimal number)
> `[-rb raws_days_by_resource]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
> Alternatively specify a number of days of raws for each individual resource type
> Overrides any value set for `rawsDays`
> Ommitted resources will use 0 if `rawsDays` is not provided
> (A comma separated list of resources and their amounts)
> `[-d rawsNoDailyCash]` - [boolean](arguments#boolean)
> Do not keep money above the daily login bonus
> Requires `rawsDays` to be set
> `[-c rawsNoCash]` - [boolean](arguments#boolean)
> Do not keep any money
> Requires `rawsDays` to be set 
> `[-wcf keepWarchestFactor]` - [Double](arguments#double)
> Number of default warchests to keep per city
> Recommended value: 1
> Default warchest is is set via the settings command
> (A decimal number)
> `[-pc keepPerCity]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
> Amount of resources to keep per city
> (A comma separated list of resources and their amounts)
> `[-kt keepTotal]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
> Amount of resources to keep in total
> (A comma separated list of resources and their amounts)
> `[-ur unitResources]` - [Map&lt;MilitaryUnit,Long&gt;](arguments#mapmilitaryunitlong)
> Keep resources for purchasing specific units
> (A comma separated list of units and their amounts)
> `[-uc units_no_cash]` - [boolean](arguments#boolean)
> Do not keep any money for units
__Message Settings:__
> `[-n note]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Note to add to the deposit
> Defaults to deposits
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
__Deposit Via Api:__
> `[-cm customMessage]` - [String](arguments#string)
> The message to append to the mail or dm message
> You must specify either `mailResults` or `dm` if this is set
> (A single line of text)
> `[-m mailResults]` - [boolean](arguments#boolean)
> Send deposit urls to nations via in-game mail
> `[-dm dm]` - [boolean](arguments#boolean)
> Send deposit urls to nations in discord direct messages (dm)
> `[-u useApi]` - [boolean](arguments#boolean)
> Use the API to do a deposit instead of sending a message

`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /bank import_transfers
`No description provided`

**Arguments:**

`<server>` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>
`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /bank limits setTransferLimit
Set the withdrawal limit (per interval) of a banker

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<limit>` - [double](arguments#double)
A decimal number

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /bank records
Get a sheet of a nation or alliances transactions (excluding taxes)

**Arguments:**

`<nationOrAllianceOrGuild>` - [NationOrAllianceOrGuildOrTaxid](arguments#nationorallianceorguildortaxid)
A nation or alliance name, url or id, or a guild id, or a tax id or url
__Optional: Specify timeframe:__
> `[start_time]` - [Long\[Timestamp\]](arguments#longtimestamp)
> Only show transactions after this time
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[end_time]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
__Display Options:__
> `[includeTaxBase=false]` - [boolean](arguments#boolean)
> Include the tax record resources below the internal tax rate
> Default: False
> `[useOffset=true]` - [boolean](arguments#boolean)
> Include balance offset records (i.e. from commands)
> Default: True

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-o onlyOffshoreTransfers]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /bank stats weeklyInterest
`This command is public`

Calculate weekly interest payments for a loan

**Arguments:**

`<amount>` - [double](arguments#double)
Principle amount
(A decimal number)
`<pct>` - [double](arguments#double)
Percent weekly interest
(A decimal number)
`<weeks>` - [int](arguments#int)
Number of weeks to loan for
(A whole number)

---

## /baseball baseBallChallengeInflow
`This command is public`

List the baseball wager inflows for a nation id

**Arguments:**

`<nationId>` - [int](arguments#int)
A whole number
`[dateSince=timestamp:0]` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-u uploadFile]` - [boolean](arguments#boolean)

---

## /baseball baseballChallengeEarningsRanking
`This command is public`

Rank of nations by challenge baseball challenge earnings

**Arguments:**

`[-f uploadFile]` - [boolean](arguments#boolean)
`[-a byAlliance]` - [boolean](arguments#boolean)
Group the rankings by alliance instead of nations

---

## /baseball baseballChallengeRanking
`This command is public`

Rank of nations by number of challenge baseball games

**Arguments:**

`[-f uploadFile]` - [boolean](arguments#boolean)
`[-a byAlliance]` - [boolean](arguments#boolean)
Group the rankings by alliance instead of nations

---

## /baseball baseballEarningsRanking
`This command is public`

Rank of nations by challenge baseball game earnings

**Arguments:**

`<date>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-f uploadFile]` - [boolean](arguments#boolean)
`[-a byAlliance]` - [boolean](arguments#boolean)
Group the rankings by alliance instead of nations

---

## /baseball baseballRanking
`This command is public`

Rank of nations by number of challenge baseball games from a specified date

**Arguments:**

`<date>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-f uploadFile]` - [boolean](arguments#boolean)
`[-a byAlliance]` - [boolean](arguments#boolean)

---

## /build add
Add a build to a category with the specified city ranges

**Arguments:**

`<category>` - [String](arguments#string)
A single line of text
`<ranges>` - [CityRanges](arguments#cityranges)
A range of city counts (inclusive)
`<build>` - [CityBuild](arguments#citybuild)
City build json or url

**Permission:**
- [Role(ECON)](permissions#role)

---

## /build assign
Have the bot provide a pre set build based on city count

**Arguments:**

`<category>` - [String](arguments#string)
A single line of text
`[nation=%user%]` - [DBNation](arguments#dbnation)
nation id, name or url
`[cities]` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /build delete
Delete a build registered in a specific category with the provided min-cities

**Arguments:**

`<category>` - [String](arguments#string)
A single line of text
`<minCities>` - [int](arguments#int)
A whole number

**Permission:**
- [Role(ECON)](permissions#role)

---

## /build get
`This command is public`

Print the current city builds being used by a nation

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /build listall
List the currently set build categories

`This command has no arguments`


**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /build matches_sheet
Check and match a spreadsheet of city builds to a set of nations
The sheet must have columns: `filter` and `build` where `filter` is a nation filter and `build` is a city build json.
The `filter` column can be empty, in which case all nations are matched.
This command will output a sheet of nations that match a filter but did not match any of the builds provided

**Arguments:**

`<builds>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-s output]` - [SpreadSheet](arguments#spreadsheet)

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF/ECON_STAFF/ECON, any)](permissions#role)

---

## /building cost
`This command is public`

Get the cost a specific amount of buildings

**Arguments:**

`<build>` - [CityBuild](arguments#citybuild)
City build json or url

---

## /channel channelMembers
List members who can see a discord channel

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS/ADMIN, any)](permissions#role)

---

## /channel close current
Close a war room, interview or embassy discord channel

**Arguments:**

`[-f forceDelete]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS/MILCOM/ECON/ECON_STAFF, any)](permissions#role)

---

## /channel close inactive
Close inactive channels in a category

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention
`<age>` - [long\[Timediff\]](arguments#longtimediff)
Close channels older than age
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/INTERNAL_AFFAIRS/ECON_STAFF/ECON/MILCOM/MILCOM_NO_PINGS/FOREIGN_AFFAIRS/FOREIGN_AFFAIRS_STAFF, any)](permissions#role)

---

## /channel count
list channels

**Arguments:**

`[-m list_added_members]` - [boolean](arguments#boolean)
`[-r list_added_roles]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /channel create
`This command is public`

Create a channel with name in a specified category and ping the specified roles upon creation.

**Arguments:**

`<channelName>` - [String](arguments#string)
A single line of text
`<category>` - [Category](arguments#category)
A discord category name or mention
`[copypasta]` - [String](arguments#string)
`[-i addInternalAffairsRole]` - [boolean](arguments#boolean)
`[-m addMilcom]` - [boolean](arguments#boolean)
`[-f addForeignAffairs]` - [boolean](arguments#boolean)
`[-e addEcon]` - [boolean](arguments#boolean)
`[-p pingRoles]` - [boolean](arguments#boolean)
`[-a pingAuthor]` - [boolean](arguments#boolean)

---

## /channel delete current
Delete a discord channel

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /channel delete inactive
Purge a category's channels older than the time specified

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention
`<cutoff>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /channel memberChannels
List discord channels a member has access to

**Arguments:**

`<member>` - [Member](arguments#member)
A discord user mention, or if a nation name, id or url if they are registered

**Permission:**
- [Role(INTERNAL_AFFAIRS/ADMIN, any)](permissions#role)

---

## /channel members
List all guild channels and what members have access to each

`This command has no arguments`


**Permission:**
- [Role(ADMIN, any)](permissions#role)

---

## /channel move Down
Move a discord channel down 1 position

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /channel move Up
Move a discord channel up 1 position

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /channel open
Move an interview channel from the `interview-archive` category

**Arguments:**

`[category]` - [Category](arguments#category)
A discord category name or mention

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /channel permissions
Modify the permissions for a list of nations in a channel.

**Arguments:**

`<channel>` - [TextChannel](arguments#textchannel)
A discord guild channel name or mention
`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<permission>` - [Permission](arguments#permission)
A discord role permission
`[-n negate]` - [boolean](arguments#boolean)
Negate the permission
`[-r removeOthers]` - [boolean](arguments#boolean)
Remove the permission from all other users
`[-l listChanges]` - [boolean](arguments#boolean)
Log the changes to user permissions that are made
`[-p pingAddedUsers]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /channel rename bulk
Bulk rename channels using a google sheet or AI generated emojis
The sheet expects columns `id`, `name` and optionally `description`
If you do not provide a sheet, emojis and descriptions will be generated from the channel names

**Arguments:**

`[sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-e excludeCategories]` - [Set&lt;Category&gt;](arguments#setcategory)
A comma separated list of discord categories
`[-c includeCategories]` - [Set&lt;Category&gt;](arguments#setcategory)
`[-f force]` - [boolean](arguments#boolean)
`[-j popCultureQuotes]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /channel setCategory
Set the category for a discord channel

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /channel sort category_filter
Sort the channels in a set of categories into new categories based on the category name
The channels must be in the form `{nation}-{nation_id}`
Receiving categories must resolve to a nation filter: <https://github.com/xdnw/locutus/wiki/Nation_placeholders>
Set a category prefix to only send channels to categories starting with a specific word (e.g. `interview-`)
Set a filter to only sort channels for those nations

**Arguments:**

`<from>` - [Set&lt;Category&gt;](arguments#setcategory)
Categories to sort from
(A comma separated list of discord categories)
`<categoryPrefix>` - [String](arguments#string)
Category prefix to sort channels into
(A single line of text)
`[filter]` - [NationFilter](arguments#nationfilter)
Optional filter to only sort channels for those nations
(A comma separated list of filters (can include nations and alliances))
`[-w warn_on_filter_fail]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## /channel sort category_rule_sheet
`This command is public`

Sort the channels in a set of categories based on sorting rules in a spreadsheet
The channels must be in the form `{nation}-{nation_id}`
The sheet must have columns: `category` and `filter`
If a nation matches multiple filters, it will prioritize its current category, then the next free category (max channels 50 per category)
Add a channel filter to only sort channels for those nations

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[filter]` - [NationFilter](arguments#nationfilter)
Optional filter to only sort channels for those nations
(A comma separated list of filters (can include nations and alliances))
`[-w warn_on_filter_fail]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

---

## /channel sort sheet
Sort the channels in a set of categories into new categories based on a spreadsheet
The channels must be in the form `{nation}-{nation_id}`
The sheet must have columns: (`nation` or `leader`) and `category`
Set a filter to only sort channels for those nations

**Arguments:**

`<from>` - [Set&lt;Category&gt;](arguments#setcategory)
Categories to sort from
(A comma separated list of discord categories)
`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)
`[-w warn_on_filter_fail]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /chat conversion delete
Delete a conversion task for a google document to a chat dataset

**Arguments:**

`<source>` - [EmbeddingSource](arguments#embeddingsource)
The name of an data set

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /chat conversion list
Show the documents currently converting to a dataset
Datasets are a list of information that can be used to generate chat responses

**Arguments:**

`[-r showRoot]` - [boolean](arguments#boolean)
`[-a showOtherGuilds]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /chat conversion pause
Pause conversion for a google document to a chat dataset
Conversion can be resumed later

**Arguments:**

`<source>` - [EmbeddingSource](arguments#embeddingsource)
The name of an data set

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /chat conversion resume
Resume conversion for a google document to a chat dataset

**Arguments:**

`<source>` - [EmbeddingSource](arguments#embeddingsource)
The name of an data set

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /chat dataset delete
Delete your custom datasets.
Default datasets cannot be deleted, and if a custom dataset is deleted, tasks will fall back to using the base datasets.

**Arguments:**

`<source>` - [EmbeddingSource](arguments#embeddingsource)
The name of an data set
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /chat dataset import_sheet
Save Google spreadsheet contents to a named embedding dataset.
Requires two columns labeled "fact" or "question" and "answer" for vectors.
Search finds nearest fact, or searches questions and returns corresponding answers if two columns.

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`<document_name>` - [String](arguments#string)
A single line of text
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /chat dataset list
This command provides a list of accessible embedding datasets used for prompting GPT.
Embedding datasets consist of vectors representing text strings, allowing for comparison between different strings.
See: <https://github.com/xdnw/locutus/wiki> or <https://politicsandwar.fandom.com/wiki/Politics_and_War_Wiki>
To view a specific dataset see: /chat embedding view

**Arguments:**

`[-r listRoot]` - [boolean](arguments#boolean)

**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /chat dataset select
`This command is public`

Set the data sources you want to use to generate natural language responses for chat queries

**Arguments:**

`<excludeTypes>` - [Set&lt;EmbeddingType&gt;](arguments#setembeddingtype)
A comma separated list of embedding types
`[-w includeWikiCategories]` - [Set&lt;String&gt;\[WikiCategory\]](arguments#setstringwikicategory)
A comma separated list of wiki categories
`[-n excludeWikiCategories]` - [Set&lt;String&gt;\[WikiCategory\]](arguments#setstringwikicategory)
`[-e excludeSources]` - [Set&lt;EmbeddingSource&gt;](arguments#setembeddingsource)
A comma separated list of data sets
`[-a addSources]` - [Set&lt;EmbeddingSource&gt;](arguments#setembeddingsource)

---

## /chat dataset view
Save Google spreadsheet contents to a named embedding dataset.
Requires two columns labeled "fact" or "question" and "answer" for vectors.
Search finds nearest fact, or searches questions and returns corresponding answers if two columns.

**Arguments:**

`<source>` - [EmbeddingSource](arguments#embeddingsource)
The name of an data set
`[-a getAnswers]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /chat providers configure
Customize options for a chat provider.
Defaults apply if not set.
Configurations for all new messages.
Refer to API docs for details: <https://platform.openai.com/docs/api-reference/chat/create>

**Arguments:**

`<provider>` - [GPTProvider](arguments#gptprovider)
`<options>` - [Map&lt;String,String&gt;](arguments#mapstringstring)

**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /chat providers list
List available chat providers, and their information.
This includes status, rate limits, execution time, model, permissions, options.

`This command has no arguments`


**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /chat providers pause
Pause a chat provider.
Other providers will not be paused.
Halts document conversion using this provider.
Providers may be resumed.

**Arguments:**

`<provider>` - [GPTProvider](arguments#gptprovider)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /chat providers resume
Resume paused chat provider (i.e. manual/error).
Check provider status with list command.

**Arguments:**

`<provider>` - [GPTProvider](arguments#gptprovider)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /chat providers set
Configure chat provider types used for conversations.
Settings applies to all new messages.
Use provider list command to view types.

**Arguments:**

`<providerTypes>` - [Set&lt;ProviderType&gt;](arguments#setprovidertype)
A comma separated list of provider types

**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /city cost
`This command is public`

Calculate the costs of purchasing cities (from current to max)

**Arguments:**

`<currentCity>` - [int](arguments#int)
A whole number
`<maxCity>` - [int](arguments#int)
`[manifestDestiny=false]` - [boolean](arguments#boolean)
`[governmentSupportAgency=false]` - [boolean](arguments#boolean)
`[domestic_affairs=false]` - [boolean](arguments#boolean)

---

## /city optimalBuild
`This command is public`

Generate an optimal build json for a city

**Arguments:**

`<build>` - [CityBuild](arguments#citybuild)
A city url or build json to optimize
(City build json or url)
__Optional: City Build Parameters:__
> `[days]` - [Integer](arguments#integer)
> Set the days the build is expected to last before replacement (or destruction)
> This factors in the cost to switch builds
> Defaults to None
> (A whole number)
> `[-x buildMMR]` - [String](arguments#string)
> Set the MMR (military building counts) of the city to optimize
> Defaults to the current MMR of the build provided, else `0000`
> (A single line of text)
> `[-a age]` - [Integer](arguments#integer)
> Set the age of the city to optimize
> Defaults to the current city age, else `0`
> You can also specify `age: 1234` in the city json
> (A whole number)
> `[-i infra]` - [Integer](arguments#integer)
> Set the infrastructure level of buildings in the city to optimize
> Defaults to the current infrastructure level
> You can also specify `infra:1234` in the city json
> (A whole number)
> `[-b baseReducedInfra]` - [Integer](arguments#integer)
> Set the damaged infrastructure level of the city to optimize
> i.e. To simulate a city with a infra level required for its buildings
> Defaults to the infra level
> (A whole number)
> `[-l land]` - [Integer](arguments#integer)
> Set the land level of the city to optimize
> Defaults to the current land level, else the infra level
> You can specify `land: 1234` in the city json
> (A whole number)
> `[-r radiation]` - [Double](arguments#double)
> Set the radiation level
> Defaults to the cities current radiation, or your nation's radiation level
> (A decimal number)
__Optional: Optimization restrictions:__
> `[-d diseaseCap]` - [Double](arguments#double)
> Set the maximum disease allowed
> (A decimal number)
> `[-c crimeCap]` - [Double](arguments#double)
> Set the maximum crime allowed
> (A decimal number)
> `[-p minPopulation]` - [Double](arguments#double)
> Set the minimum population allowed
> (A decimal number)
> `[-u useRawsForManu]` - [boolean](arguments#boolean)
> Require the city to produce all raw resources it uses for manufacturing
> `[-m moneyPositive]` - [boolean](arguments#boolean)
> Require the city build to be cash positive
__Optional: Nation Setting (Continent, Projects, Tax Rate):__
> `[-n nationalProjects]` - [Set&lt;Project&gt;](arguments#setproject)
> Set the projects a city has access to
> Defaults to the projects of the nation
> (A comma separated list of nation projects)
> `[-g geographicContinent]` - [Continent](arguments#continent)
> Set the continent the city is in
> Defaults the the continent of the nation
> (Continent name)
> `[-t taxRate]` - [TaxRate](arguments#taxrate)
> Maximize untaxed revenue for a tax rate
> Defaults to 0/0
> (A tax rate in the form of `money/rss`)
__Display Options:__
> `[-w writePlaintext]` - [boolean](arguments#boolean)
> Return a result on discord in plain text

`[-calc calc_time]` - [Long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date

---

## /city revenue
`This command is public`

Get the revenue of a city or build json
Accepts `land` and `age` as json attributes

**Arguments:**

`<city>` - [CityBuild](arguments#citybuild)
The city url or build json
(City build json or url)
`[nation=%user%]` - [DBNation](arguments#dbnation)
The nation to calculate the revenue for
i.e. Projects, radiation, continent
(nation id, name or url)
`[-b excludeNationBonus]` - [boolean](arguments#boolean)
Exclude the new nation bonus
`[-l land]` - [Double](arguments#double)
A decimal number
`[-a age]` - [Integer](arguments#integer)
A whole number

---

## /coalition add
Add alliances to an existing coalition
Note: Use `/coalition create` to use a nonstandard coalition

**Arguments:**

`<alliances>` - [Set&lt;NationOrAllianceOrGuild&gt;](arguments#setnationorallianceorguild)
A comma separated list of nations, alliances and guild ids
`<coalitionName>` - [String\[GuildCoalition\]](arguments#stringguildcoalition)
A name for a default or custom Bot coalition

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /coalition create
Create a new coalition with the provided alliances

**Arguments:**

`<alliances>` - [Set&lt;NationOrAllianceOrGuild&gt;](arguments#setnationorallianceorguild)
A comma separated list of nations, alliances and guild ids
`<coalitionName>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /coalition delete
Delete an entire coalition

**Arguments:**

`<coalitionName>` - [String\[GuildCoalition\]](arguments#stringguildcoalition)
A name for a default or custom Bot coalition

**Permission:**
- [Role(FOREIGN_AFFAIRS)](permissions#role)

---

## /coalition generate
Generate a named coalition by the treaty web of an alliance

**Arguments:**

`<coalition>` - [String](arguments#string)
A single line of text
`<rootAlliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url
`[topX=80]` - [int](arguments#int)
Include only the top alliances
(A whole number)

**Permission:**
- [Role(FOREIGN_AFFAIRS)](permissions#role)

---

## /coalition list
List the bot coalitions

**Arguments:**

`[filter]` - [String](arguments#string)
Only list alliances or guilds containing this filter
(A single line of text)
`[-i listIds]` - [boolean](arguments#boolean)
List the alliance and guild ids instead of names
`[-d ignoreDeleted]` - [boolean](arguments#boolean)
Ignore deleted alliances

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /coalition remove
Remove alliances to a coalition
Note: Use `/coalition delete` to delete an entire coalition

**Arguments:**

`<alliances>` - [Set&lt;NationOrAllianceOrGuild&gt;](arguments#setnationorallianceorguild)
A comma separated list of nations, alliances and guild ids
`<coalitionName>` - [String\[GuildCoalition\]](arguments#stringguildcoalition)
A name for a default or custom Bot coalition

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /coalition sheet
Generate a sheet of this guild's coalitions

**Arguments:**

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(FOREIGN_AFFAIRS)](permissions#role)

---

## /color revenue
`This command is public`

List the color blocs and their revenue
Optionally switch nations or alliances to a color to view potential revenue changes

**Arguments:**

`[set_aqua]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[set_black]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_blue]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_brown]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_green]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_lime]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_maroon]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_olive]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_orange]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_pink]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_purple]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_red]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_white]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_yellow]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_gray_or_beige]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_mint]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_lavender]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_turquoise]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[set_gold]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

---

## /conflict alliance add
Add a set of alliances to a conflict
This does NOT update conflict stats

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`[-col1 isCoalition1]` - [boolean](arguments#boolean)
`[-col2 isCoalition2]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict alliance remove
Remove a set of alliances from a conflict
This does NOT update conflict stats

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict create
Manually create an ongoing conflict between two coalitions
Use `-1` for end date to specify no end date


**Arguments:**

`<category>` - [ConflictCategory](arguments#conflictcategory)
The category for a conflict
`<coalition1>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<coalition2>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<end>` - [long\[Timestamp\]](arguments#longtimestamp)
`[-n conflictName]` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict create_temp
Create a temporary conflict between two coalitions
Conflict is not auto updated

**Arguments:**

`<col1>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<col2>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-g includeGraphs]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /conflict delete
Delete a conflict from the database
Does not push changes to the website

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit add_forum_post
Purge permenent conflicts that aren't in the database

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<url>` - [String](arguments#string)
A single line of text
`[desc]` - [String](arguments#string)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit casus_belli
Sets the wiki page for a conflict

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<casus_belli>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit category
Sets the wiki page for a conflict

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<category>` - [ConflictCategory](arguments#conflictcategory)
The category for a conflict

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit end
Set the end date for a conflict
Use a value of `-1` to specify no end date
This does not push the data to the site

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-a alliance]` - [DBAlliance](arguments#dballiance)
Only set the end date for a single alliance
(An alliance name id or url)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit rename
Set the name of a conflict, or the name of a conflict's coalition

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<name>` - [String](arguments#string)
A single line of text
`[-col1 isCoalition1]` - [boolean](arguments#boolean)
`[-col2 isCoalition2]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit start
Set the start date for a conflict
Use a value of `-1` to specify no start date (if prividing an alliance)
This does not push the data to the site

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-a alliance]` - [DBAlliance](arguments#dballiance)
An alliance name id or url

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit status
Sets the wiki page for a conflict

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<status>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit wiki
Sets the wiki page for a conflict

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<url>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict featured add_rule
Configure the guilds and conflict ids that will be featured by this guild
By default all conflicts are featured
Specify either a set of conflicts, or a guild to feature all conflicts from that guild

**Arguments:**

`[conflicts]` - [Set&lt;Conflict&gt;](arguments#setconflict)
The name of a stored conflict between two coalitions
`[guild]` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict featured list_rules
List the ruleset for which conflicts are featured by this guild (if any are set)
This consists of a list of either guilds that created the conflict, or individual conflicts

`This command has no arguments`


**Permission:**
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict featured remove_rule
Configure the guilds and conflict ids that will be featured by this guild
By default all conflicts are featured
Specify either a set of conflicts, or a guild to feature all conflicts from that guild

**Arguments:**

`[conflicts]` - [Set&lt;Conflict&gt;](arguments#setconflict)
The name of a stored conflict between two coalitions
`[guild]` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict info
`This command is public`

View a conflict's configured information

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<showParticipants>` - [boolean](arguments#boolean)
`[-d hideDeleted]` - [boolean](arguments#boolean)
`[-i showIds]` - [boolean](arguments#boolean)

---

## /conflict list
`This command is public`

Get a list of the conflicts in the database

**Arguments:**

`[-i includeInactive]` - [boolean](arguments#boolean)

---

## /conflict purge featured
Purge permenent conflicts that aren't in the database

**Arguments:**

`[olderThan]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict purge user_generated
Purge permenent conflicts on the website that aren't in the database

**Arguments:**

`<olderThan>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict sync alliance_names
Import alliance names (to match with the ids of deleted alliances)
This does not push the data to the site

`This command has no arguments`


**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict sync multiple_sources
Bulk import conflict data from multiple sources
Including ctowned, wiki, graph data, alliance names or ALL
This does not push the data to the site unless `all` is used

**Arguments:**

`[-c ctowned]` - [boolean](arguments#boolean)
`[-g graphData]` - [Set&lt;Conflict&gt;](arguments#setconflict)
The name of a stored conflict between two coalitions
`[-a allianceNames]` - [boolean](arguments#boolean)
`[-w wiki]` - [boolean](arguments#boolean)
`[-s all]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict sync recalculate_graphs
Recalculate the graph data for a set of conflicts
This does not push the data to the site

**Arguments:**

`<conflicts>` - [Set&lt;Conflict&gt;](arguments#setconflict)
The name of a stored conflict between two coalitions

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict sync recalculate_tables
Recalculate the table data for a set of conflicts
This does not push the data to the site

**Arguments:**

`<conflicts>` - [Set&lt;Conflict&gt;](arguments#setconflict)
The name of a stored conflict between two coalitions

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict sync website
Pushes conflict data to the AWS bucket for the website

**Arguments:**

`[conflicts]` - [Set&lt;Conflict&gt;](arguments#setconflict)
The name of a stored conflict between two coalitions
`[-u upload_graph]` - [boolean](arguments#boolean)
`[-w reinitialize_wars]` - [boolean](arguments#boolean)
`[-g reinitialize_graphs]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict sync wiki_all
Import all wiki pages as conflicts
This does not push the data to the site

**Arguments:**

`[useCache=true]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict sync wiki_page
Import a wiki page as a conflict
This does not push the data to the site

**Arguments:**

`<name>` - [String](arguments#string)
The name of the wiki page
(A single line of text)
`[url]` - [String](arguments#string)
The url of the wiki page
(A single line of text)
`[useCache=true]` - [boolean](arguments#boolean)
`[-p skipPushToSite]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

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

`[key]` - [String](arguments#string)
What to name the saved message
(A single line of text)
`[message]` - [String\[TextArea\]](arguments#stringtextarea)
A single line of text
`[requiredRolesAny]` - [Set&lt;Role&gt;](arguments#setrole)
Require roles to paste the message
(A comma separated list of discord role names or mentions)
`[-n formatNation]` - [DBNation](arguments#dbnation)
nation id, name or url

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /credentials addApiKey
`This command is public`

Set your api and bot key for the bot
Your API key can be found on the account page: <https://politicsandwar.com/account/>
See: <https://forms.gle/KbszjAfPVVz3DX9A7> and DM <@258298021266063360> to get a bot key

**Arguments:**

`<apiKey>` - [String](arguments#string)
A single line of text
`[verifiedBotKey]` - [String](arguments#string)

---

## /credentials login
Login to allow the bot to run scripts through your account
(Avoid using this if possible)

**Arguments:**

`<username>` - [String](arguments#string)
Your username (i.e. email) for Politics And War
(A single line of text)
`<password>` - [String](arguments#string)
A single line of text

**Permission:**
- [CmdAlliance(WITHDRAW_BANK)](permissions#cmdalliance)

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

`<accounts>` - [Set&lt;NationOrAllianceOrGuildOrTaxid&gt;](arguments#setnationorallianceorguildortaxid)
A comma separated list of nations, alliances, guild ids and tax ids or urls
`<amount>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts
`<note>` - [String](arguments#string)
A single line of text
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /deposits addSheet
Add account balance using a google sheet of nation's and resource amounts
The google sheet must have a column for nation (name, id or url) and a column named for each in-game resource

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`<note>` - [String](arguments#string)
The transaction note to use
(A single line of text)
`[-f force]` - [boolean](arguments#boolean)
`[-n negative]` - [boolean](arguments#boolean)
Subtract the amounts instead of add

**Permission:**
- [Role(ECON)](permissions#role)

---

## /deposits check
Displays the account balance for a nation, alliance or guild
Balance info includes deposits, loans, grants, taxes and escrow

**Arguments:**

`<nationOrAllianceOrGuild>` - [NationOrAllianceOrGuildOrTaxid](arguments#nationorallianceorguildortaxid)
Account to check holdings for
(A nation or alliance name, url or id, or a guild id, or a tax id or url)
__Account Selection:__
> `[-a offshores]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
> The alliances to check transfers from. Defaults to guild-configured offshores.
> (A comma separated list of alliances)
> `[-c start_time]` - [Long\[Timestamp\]](arguments#longtimestamp)
> Only include transfers after this time
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
> `[-et end_time]` - [Long\[Timestamp\]](arguments#longtimestamp)
> `[-z allowCheckDeleted]` - [boolean](arguments#boolean)
> Allow checking deleted records
__Source & Time Filters:__
> `[-b includeBaseTaxes]` - [boolean](arguments#boolean)
> Include all taxes in account balance
> `[-o ignoreInternalOffsets]` - [boolean](arguments#boolean)
> Exclude manual offsets from balance
> `[-e includeExpired]` - [boolean](arguments#boolean)
> Include expired transfers
> `[-i includeIgnored]` - [boolean](arguments#boolean)
> Include ignored transfers
> `[-h hideEscrowed]` - [boolean](arguments#boolean)
> Hide escrowed balance section
__Balance Options:__
> `[-t showCategories]` - [Boolean](arguments#boolean)
> Separate sections for taxes and deposits
> `[-d replyInDMs]` - [boolean](arguments#boolean)
> Reply via direct message
> `[-s show_expiring_records]` - [boolean](arguments#boolean)
> Show records nearing expiration

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /deposits convert
Adjust nation's holdings by converting negative resource values of a specific note to a different resource or money

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<mode>` - [RssConvertMode](arguments#rssconvertmode)
The mode for calculating resource conversion
__Optional: Resources to convert:__
> `If no resources are specified, all negative resources are converted to money`
> `[from_resources=manu,raws,food]` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
> The resources to convert
> (A comma separated list of resource types)
> `[to_resource=money]` - [ResourceType](arguments#resourcetype)
> What resource to convert to
> Conversion uses weekly market average prices
> (The name of a resource)
__Optional (max 1): Specify the deposit notes to convert:__
> `Defaults to all types, except grants`
> `[-g includeGrants]` - [boolean](arguments#boolean)
> If grants are also converted
> `[-t depositType]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Convert transfers of this note category
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
__Conversion Options:__
> `[-f conversionFactor]` - [Double](arguments#double)
> What factor to multiple the converted resources by
> e.g. Use a value below 1.0 to incur a fee
> (A decimal number)
> `[-n note]` - [String](arguments#string)
> The transfer note to use for the adjustment
> (A single line of text)

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-force force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON/RESOURCE_CONVERSION, any)](permissions#role)

---

## /deposits flows
Check the flow for a specific transaction note, showing the net by internal addbalance, withdrawals, and deposits

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`<note>` - [DepositType](arguments#deposittype)
A note to use for a bank transfer

**Permission:**
- [Role(ECON_STAFF)](permissions#role)

---

## /deposits interest
Add or subtract interest to a nation's balance based on their current balance

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<interestPositivePercent>` - [double](arguments#double)
A percent (out of 100) to apply to POSITIVE resources counts in their account balance
(A decimal number)
`<interestNegativePercent>` - [double](arguments#double)
A percent (out of 100) to apply to NEGATIVE resources counts in their account balance
(A decimal number)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /deposits reset
Resets a nations deposits to net zero (of the specific note categories)

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
__Reset Options:__
> `[-g ignoreGrants]` - [boolean](arguments#boolean)
> Do NOT reset grants
> `[-l ignoreLoans]` - [boolean](arguments#boolean)
> Do NOT reset loans
> `[-t ignoreTaxes]` - [boolean](arguments#boolean)
> Do NOT reset taxes
> `[-d ignoreBankDeposits]` - [boolean](arguments#boolean)
> Do NOT reset deposits
> `[-e ignoreEscrow]` - [boolean](arguments#boolean)
> Do NOT reset escrow

`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /deposits sheet
Get a sheet with member nations and their deposits
Each nation's safekeep should match the total balance given by deposits command

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
__Deposit Tracking:__
> `[offshores]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
> The alliances to track transfers from
> (A comma separated list of alliances)
> `[-p includePastDepositors]` - [Set&lt;Integer&gt;](arguments#setinteger)
> Include past depositors
__Transaction Filtering:__
> `[-b ignoreTaxBase]` - [boolean](arguments#boolean)
> Use 0/0 as the tax base
> `[-o ignoreOffsets]` - [boolean](arguments#boolean)
> Do NOT include any manual deposit offsets
> `[-ex includeExpired]` - [boolean](arguments#boolean)
> Include ALL #expire and #decay transfers
> `[-i includeIgnored]` - [boolean](arguments#boolean)
> Include #ignore transfers
> `[-t noTaxes]` - [boolean](arguments#boolean)
> Do NOT include taxes
> `[-l noLoans]` - [boolean](arguments#boolean)
> Do NOT include loans
> `[-g noGrants]` - [boolean](arguments#boolean)
> Do NOT include grants
> `[-d noDeposits]` - [boolean](arguments#boolean)
> Do NOT include deposits
> `[-e noEscrowSheet]` - [boolean](arguments#boolean)
> Do NOT include escrow sheet
__Flow Options:__
> `[-n useFlowNote]` - [DepositType](arguments#deposittype)
> Only show the flow for this note
> i.e. To only see funds marked as #TRADE
> This is for transfer flow breakdown internal, withdrawal, and deposit
> (A note to use for a bank transfer)

`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /deposits shift
Bulk shift resources in a nations holdings to another note category

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`<from>` - [DepositType](arguments#deposittype)
The note to change FROM
(A note to use for a bank transfer)
`<to>` - [DepositType](arguments#deposittype)
The new note to use
(A note to use for a bank transfer)
`[expireTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
Make the funds expire
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[decayTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
Make the funds decay
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /deposits shiftFlow
Shift the transfer note category flows for a nation.
For adjusting whether amounts are internal, withdrawn or deposited.
Does not change overall or note balance unless it is shifted to `#ignore`

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`<noteFrom>` - [DepositType](arguments#deposittype)
A note to use for a bank transfer
`<flowType>` - [FlowType](arguments#flowtype)
Bank transaction flow type (internal, withdrawal, depost)
`<amount>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts
`[noteTo]` - [DepositType](arguments#deposittype)
`[-a alliance]` - [DBAlliance](arguments#dballiance)
An alliance name id or url
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /embassy
`This command is public`

Create an embassy channel in the embassy category

**Arguments:**

`[nation=%user%]` - [DBNation](arguments#dbnation)
The nation to create an embassy for
(nation id, name or url)

---

## /embed add command
Add a button to a discord embed from this bot which runs a command

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`<label>` - [String](arguments#string)
A single line of text
`<behavior>` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button
`<command>` - [ICommand](arguments#icommand)
A discord slash command reference for the bot
`[arguments]` - [String](arguments#string)
The arguments and values you want to submit to the command
Example: `myarg1:myvalue1 myarg2:myvalue2`
For placeholders: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
(A single line of text)
`[-c channel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed add modal
Add a modal button to a discord embed from this bot, which creates a prompt for a command

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`<label>` - [String](arguments#string)
A single line of text
`<behavior>` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button
`<command>` - [ICommand](arguments#icommand)
A discord slash command reference for the bot
`<arguments>` - [String](arguments#string)
A comma separated list of the command arguments to prompt for
Arguments can be one of the named arguments for the command, or the name of any `{placeholder}` you have for `defaults`
(A single line of text)
`[defaults]` - [String](arguments#string)
The default arguments and values you want to submit to the command
Example: `myarg1:myvalue1 myarg2:myvalue2`
For placeholders: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
(A single line of text)
`[-c channel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed add raw
Add a button to a discord embed from this bot which runs a command
Supports legacy commands and user command syntax.
Unlike `embed add button`, this does not parse and validate command input.

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`<label>` - [String](arguments#string)
A single line of text
`<behavior>` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button
`<command>` - [String](arguments#string)
`[-c channel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed commands
Generate a card which runs a command when users react to it.
Put commands inside "quotes".
Prefix a command with a #channel e.g. `"#channel /embedcommand"` to have the command output go there

Prefix the command with:`~/command` to remove the user's reaction upon use and keep the card
`_/command` to remove ALL reactions upon use and keep the card
`./command` to keep the card upon use

Example:
`/embed 'Some Title' 'My First Embed' '~/fun say Hello {nation}' '/fun say "Goodbye {nation}"'`

**Arguments:**

`<title>` - [String](arguments#string)
A single line of text
`<body>` - [String](arguments#string)
`<commands>` - [List&lt;String&gt;\[TextArea\]](arguments#liststringtextarea)
Multiple words or text separated by spaces
Use quotes for multi-word arguments

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed create
Create a simple embed with a title and description

**Arguments:**

`<title>` - [String](arguments#string)
A single line of text
`<description>` - [String](arguments#string)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed description
Set the description of an embed from this bot
Use backslash n for newline and `{description}` to include the existing description

**Arguments:**

`<discMessage>` - [Message](arguments#message)
A discord message url
`<description>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed info
`This command is public`

Show the title, description and commands for a bot embed

**Arguments:**

`<embedMessage>` - [Message](arguments#message)
A discord message url
`[copyToMessage]` - [Message](arguments#message)
Show commands to update`copyToMessage` with the info from the `embedMessage`
(A discord message url)

---

## /embed remove button
Remove a button from an embed from this bot

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`<labels>` - [List&lt;String&gt;\[TextArea\]](arguments#liststringtextarea)
A comma separated list of button labels
(Multiple words or text separated by spaces
Use quotes for multi-word arguments)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed rename button
Remove a button from an embed from this bot

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`<label>` - [String](arguments#string)
A single line of text
`<rename_to>` - [String](arguments#string)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed template ally_enemy_sheets
Generates sheets for a coalition war:- All enemies
- Priority enemies
- All allies
- Underutilized allies

**Arguments:**

`[outputChannel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[allEnemiesSheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[priorityEnemiesSheet]` - [SpreadSheet](arguments#spreadsheet)
`[allAlliesSheet]` - [SpreadSheet](arguments#spreadsheet)
`[underutilizedAlliesSheet]` - [SpreadSheet](arguments#spreadsheet)
`[behavior]` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /embed template deposits
Discord embed for checking deposits, withdrawing funds, viewing your stockpile, depositing resources and offshoring funds

**Arguments:**

`[bankerNation]` - [DBNation](arguments#dbnation)
Only applicable to corporate servers. The nation accepting trades for bank deposits. Defaults to the bot owner's nation
(nation id, name or url)
`[-c outputChannel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[behavior]` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button

**Permission:**
- [HasOffshore()](permissions#hasoffshore)
- [Role(ADMIN)](permissions#role)

---

## /embed template econ_gov
Discord embed for Econ Staff to view deposits, stockpiles, revenue, tax brackets, tax income, warchest and offshore funds

**Arguments:**

`[-c outputChannel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[-b behavior]` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button
`[-n useFlowNote]` - [DepositType](arguments#deposittype)
A note to use for a bank transfer
`[-p includePastDepositors]` - [Set&lt;Integer&gt;](arguments#setinteger)
Include past depositors in deposits sheet

**Permission:**
- [Role(ADMIN)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /embed template guerilla
High infra targets where you are losing
To find contestable range, see: strengthTierGraph

**Arguments:**

`[outputChannel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[behavior]` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /embed template ia_gov
Discord embed for Internal Affairs Staff to auto-assign roles and view member activity, audit results, daychange, spy purchase, mmr

**Arguments:**

`[-c outputChannel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[-b behavior]` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button

**Permission:**
- [Role(ADMIN)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /embed template member_econ
Econ panel for members

**Arguments:**

`[outputChannel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[behavior]` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button
`[-d showDepositsInDms]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /embed template raid
Makes a raid panel, which is a discord embed with buttons for different options for finding raid targets

**Arguments:**

`[outputChannel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[behavior]` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /embed template spy_enemy
Enemy espionage finder discord embed template

**Arguments:**

`[coalition]` - [String\[GuildCoalition\]](arguments#stringguildcoalition)
A name for a default or custom Bot coalition
`[outputChannel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[behavior]` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /embed template spy_sheets
Discord embed for sheet to update ally and enemy spy counts, generate and send spy blitz targets

**Arguments:**

`[allies=spyops]` - [String\[GuildCoalition\]](arguments#stringguildcoalition)
A name for a default or custom Bot coalition
`[outputChannel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[spySheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[behavior]` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /embed template unblockade_requests
Blockader Target & Requests discord embed template

**Arguments:**

`[outputChannel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[behavior]` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /embed template war_contested_range
Enemy war targets where a score range is not contestable
To find contestable range, see: strengthTierGraph

**Arguments:**

`<greaterOrLess>` - [MathOperation](arguments#mathoperation)
If the cutoff is greater or less than the score
(Math comparison operation)
`<score>` - [double](arguments#double)
The score at which the conflict is not contestable
(A decimal number)
`[outputChannel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[behavior]` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button
`[-d resultsInDm]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /embed template war_winning
Enemy war targets when you are winning
Prioritizes down declares
To find contestable range, see: strengthTierGraph

**Arguments:**

`[outputChannel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[behavior]` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button
`[-d resultsInDm]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /embed title
Set the title of an embed from this bot

**Arguments:**

`<discMessage>` - [Message](arguments#message)
A discord message url
`<title>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed update
`This command is public`

Update a bot embed

**Arguments:**

`[-r requiredRole]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-c color]` - [Color](arguments#color)
A color name or hex code
`[-t title]` - [String](arguments#string)
A single line of text
`[-d desc]` - [String](arguments#string)

---

## /escrow add
Add funds to the escrow account for a set of nations
Escrow funds can be withdrawn at a later date by the receiver, such as when a blockade ends
To transfer funds from a nation's deposits into their escrow, see the transfer command

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-b amountBase]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
The base amount of resources to escrow
If per city is set, the highest value of each resource is chosen
(A comma separated list of resources and their amounts)
`[-p amountPerCity]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
Amount of resources to escrow for each city the receiver has
If base is set, the highest value of each resource is chosen
This uses the city count now, not when the funds are withdrawn later
(A comma separated list of resources and their amounts)
`[-e amountExtra]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
Additional resources to escrow
If a base or per city are set, this adds to what is calculated for that
(A comma separated list of resources and their amounts)
`[-s subtractStockpile]` - [boolean](arguments#boolean)
Don't add escrow resources that the nation has in their stockpile
`[-m subtractNationsUnits]` - [Set&lt;MilitaryUnit&gt;](arguments#setmilitaryunit)
When the nation has these units, don't add the resources equivalent to their cost
Useful to only give resources to those missing units
(A comma separated list of military units)
`[-d subtractDeposits]` - [boolean](arguments#boolean)
Do not add escrow resources that the nation has in their deposits
`[expireAfter]` - [Long\[Timediff\]](arguments#longtimediff)
Delete all receiver escrow after a time period
Recommended: 5d
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)
- [IsAlliance](permissions#isalliance)
- [HasOffshore()](permissions#hasoffshore)

---

## /escrow set
Set the escrow account balances for a set of nations
Escrow funds can be withdrawn at a later date by the receiver, such as when a blockade ends
To transfer funds from a nation's deposits into their escrow, see the transfer command

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-b amountBase]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
The base amount of resources to escrow
If per city is set, the highest value of each resource is chosen
(A comma separated list of resources and their amounts)
`[-p amountPerCity]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
Amount of resources to escrow for each city the receiver has
If base is set, the highest value of each resource is chosen
This uses the city count now, not when the funds are withdrawn later
(A comma separated list of resources and their amounts)
`[-e amountExtra]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
Additional resources to escrow
If a base or per city are set, this adds to what is calculated for that
(A comma separated list of resources and their amounts)
`[-s subtractStockpile]` - [boolean](arguments#boolean)
Don't add escrow resources that the nation has in their stockpile
`[-m subtractNationsUnits]` - [Set&lt;MilitaryUnit&gt;](arguments#setmilitaryunit)
When the nation has these units, don't add the resources equivalent to their cost
Useful to only give resources to those missing units
(A comma separated list of military units)
`[-d subtractDeposits]` - [boolean](arguments#boolean)
Do not add escrow resources that the nation has in their deposits
`[expireAfter]` - [Long\[Timediff\]](arguments#longtimediff)
Delete all receiver escrow after a time period
Recommended: 5d
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)
- [IsAlliance](permissions#isalliance)
- [HasOffshore()](permissions#hasoffshore)

---

## /escrow set_sheet
Set the escrow account balances for nation to the values in a spreadshet
The sheet must have a `nation` column, and then a column for each resource type
Escrow funds can be withdrawn at a later date by the receiver, such as when a blockade ends
Use the deposits sheet command to get a spreadsheet of the current escrow balances

**Arguments:**

`<sheet>` - [TransferSheet](arguments#transfersheet)
A google spreadsheet id or url. Must have a `nation` or `leader` column as well as the names of each resource
`[expireAfter]` - [Long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)
- [IsAlliance](permissions#isalliance)
- [HasOffshore()](permissions#hasoffshore)

---

## /escrow view_sheet
Create a google sheet of escrowed resources amounts for a set of nations

**Arguments:**

__Optional 1: Specific Nations:__
> `[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
> Specify the nations to include in the sheet
> Defaults to current members
> (A comma separated list of nations, alliances and filters)
__Optional 2: Include past members:__
> `[-p includePastDepositors]` - [Set&lt;Integer&gt;](arguments#setinteger)
> Include all nations that have deposited in the past

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(ECON)](permissions#role)

---

## /escrow withdraw
Send a nation funds from their escrowed balance, if they have any

**Arguments:**

`<receiver>` - [DBNation](arguments#dbnation)
nation id, name or url
`<amount>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [HasOffshore()](permissions#hasoffshore)
- [Role(ECON_STAFF/ECON/ECON_WITHDRAW_SELF, any)](permissions#role)

---

## /fun borg
`This command is public`

We are the borg

**Arguments:**

`[msg]` - [String](arguments#string)
A single line of text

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

`<msg>` - [String\[TextArea\]](arguments#stringtextarea)
A single line of text

---

## /fun stealborgscity
`This command is public`

Steal one of borgs cities

`This command has no arguments`


---

## /grant build
Grant consumptions resources for a specified number of attacks at max MMR (military units)

**Arguments:**

`<receivers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<build>` - [CityBuild](arguments#citybuild)
City build json or url
__Specify Cities:__
> `<is_new_city>` - [boolean](arguments#boolean)
> Grant only for a single new city
> `[-id city_ids]` - [Set&lt;Integer&gt;](arguments#setinteger)
> Grant for a specific city ids
__Send Modes (Infra/Land/Bonus/Missing):__
> `[-infra grant_infra]` - [Boolean](arguments#boolean)
> Send funds for infrastructure (if specified in build)
> Default: False
> `[-land grant_land]` - [Boolean](arguments#boolean)
> Send funds for land (if specified in build)
> Default: False
> `[-p bonus_percent]` - [Integer](arguments#integer)
> Attach a bonus percent, to account for loot losses
> (A whole number)
> `[-m onlySendMissingFunds]` - [boolean](arguments#boolean)
> Only send funds the receiver is lacking from the amount
__Account options:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Note options:__
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly from balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[bank_note=#grant]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Transfer note
> Use `#IGNORE` to not deduct from deposits
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
> `[-c deduct_as_cash]` - [boolean](arguments#boolean)
> Have the transfer valued as cash in nation holdings
__Escrow:__
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)

`[-pr ping_role]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-ps ping_when_sent]` - [boolean](arguments#boolean)
`[-b bypass_checks]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /grant city
Grant cities to a set of nations

**Arguments:**

`<receivers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<amount>` - [int](arguments#int)
Number of cities to grant
(A whole number)
__Amount options:__
> `[-u upTo]` - [boolean](arguments#boolean)
> If buying up to a city count, instead of additional cities
> `[-m onlySendMissingFunds]` - [boolean](arguments#boolean)
> Only send funds the receiver is lacking from the amount
__Account options:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Note options:__
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly from balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[bank_note=#grant]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Transfer note
> Use `#IGNORE` to not deduct from deposits
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
> `[-c deduct_as_cash]` - [boolean](arguments#boolean)
> Have the transfer valued as cash in nation holdings
__Escrow:__
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)
__Policy/Project cost reduction:__
> `[-md manifest_destiny]` - [Boolean](arguments#boolean)
> Apply the specified domestic policy for determining cost
> `[-gsa gov_support_agency]` - [Boolean](arguments#boolean)
> Apply the specified project for determining cost
> `[-bda domestic_affairs]` - [Boolean](arguments#boolean)

`[-er exclude_city_refund]` - [boolean](arguments#boolean)
`[-pr ping_role]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-ps ping_when_sent]` - [boolean](arguments#boolean)
`[-b bypass_checks]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /grant consumption
Grant consumptions resources for a specified number of attacks
Consumption assumes at max MMR (military units) for the receivers city count

**Arguments:**

`<receivers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
__Number of Attacks:__
> `<soldier_attacks>` - [Integer](arguments#integer)
> Number of Soldier attacks with munitions
> (A whole number)
> `<tank_attacks>` - [Integer](arguments#integer)
> Number of Tank attacks
> (A whole number)
> `<airstrikes>` - [Integer](arguments#integer)
> Number of Airstrikes
> (A whole number)
> `<naval_attacks>` - [Integer](arguments#integer)
> Number of Naval Attacks
> (A whole number)
> `[missiles]` - [Integer](arguments#integer)
> Number of Missiles
> (A whole number)
> `[nukes]` - [Integer](arguments#integer)
> Number of Nukes
> (A whole number)
__Send Amount Modes:__
> `[-p bonus_percent]` - [Integer](arguments#integer)
> Attach a bonus percent, to account for loot losses
> (A whole number)
> `[-m onlySendMissingFunds]` - [boolean](arguments#boolean)
> Only send funds the receiver is lacking from the amount
__Account options:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Note options:__
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly from balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[bank_note=#grant]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Transfer note
> Use `#IGNORE` to not deduct from deposits
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
> `[-c deduct_as_cash]` - [boolean](arguments#boolean)
> Have the transfer valued as cash in nation holdings
__Escrow:__
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)

`[-pr ping_role]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-ps ping_when_sent]` - [boolean](arguments#boolean)
`[-b bypass_checks]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /grant cost
Generate a sheet and summary of the cost of purchasing cities, infra, land, and projects for a set of nations

**Arguments:**

`<receivers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-c cities]` - [Integer](arguments#integer)
A whole number
`[-u cities_up_to]` - [boolean](arguments#boolean)
`[-p buy_projects]` - [Set&lt;Project&gt;](arguments#setproject)
A comma separated list of nation projects
`[-i infra_level]` - [Integer](arguments#integer)
`[-l land_level]` - [Integer](arguments#integer)
`[-d force_policy]` - [Set&lt;DomesticPolicy&gt;](arguments#setdomesticpolicy)
Force the use of the provided policies for cost reduction
(A comma separated list of domestic policies)
`[-fp force_projects]` - [Set&lt;Project&gt;](arguments#setproject)
These projects are not purchased but are included for cost reduction calculations
(A comma separated list of nation projects)
`[-er exclude_city_refund]` - [boolean](arguments#boolean)
`[-r research]` - [Map&lt;Research,Integer&gt;](arguments#mapresearchinteger)
A comma separated list of research and their amounts
`[-rz research_from_zero]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /grant infra
Grant infra to a set of nations

**Arguments:**

`<receivers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<infra_level>` - [int](arguments#int)
A whole number
__Infra options:__
> `[-new single_new_city]` - [boolean](arguments#boolean)
> If the grant is for a new city
> `[-m onlySendMissingFunds]` - [boolean](arguments#boolean)
> Only send funds the receiver is lacking from the amount
__Account options:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Note options:__
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly from balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[bank_note=#grant]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Transfer note
> Use `#IGNORE` to not deduct from deposits
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
> `[-c deduct_as_cash]` - [boolean](arguments#boolean)
> Have the transfer valued as cash in nation holdings
__Escrow:__
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)
__Policy/Project cost reduction:__
> `[-u urbanization]` - [Boolean](arguments#boolean)
> Apply the specified domestic policy for determining cost
> `[-aec advanced_engineering_corps]` - [Boolean](arguments#boolean)
> Apply the specified project for determining cost
> `[-cfce center_for_civil_engineering]` - [Boolean](arguments#boolean)
> `[-gsa gov_support_agency]` - [Boolean](arguments#boolean)
> `[-bda domestic_affairs]` - [Boolean](arguments#boolean)

`[-pr ping_role]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-ps ping_when_sent]` - [boolean](arguments#boolean)
`[-b bypass_checks]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /grant land
Grant land to a set of nations

**Arguments:**

`<receivers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<to_land>` - [int](arguments#int)
A whole number
__Amount options:__
> `[-new single_new_city]` - [boolean](arguments#boolean)
> If the grant is for a new city
> `[-m onlySendMissingFunds]` - [boolean](arguments#boolean)
> Only send funds the receiver is lacking from the amount
__Account options:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Note options:__
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly from balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[bank_note=#grant]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Transfer note
> Use `#IGNORE` to not deduct from deposits
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
> `[-c deduct_as_cash]` - [boolean](arguments#boolean)
> Have the transfer valued as cash in nation holdings
__Escrow:__
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)
__Policy/Project cost reduction:__
> `[-ra rapid_expansion]` - [Boolean](arguments#boolean)
> Apply the specified domestic policy for determining cost
> `[-aec advanced_engineering_corps]` - [Boolean](arguments#boolean)
> Apply the specified project for determining cost
> `[-ala arable_land_agency]` - [Boolean](arguments#boolean)
> `[-gsa gov_support_agency]` - [Boolean](arguments#boolean)
> `[-bda domestic_affairs]` - [Boolean](arguments#boolean)

`[-pr ping_role]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-ps ping_when_sent]` - [boolean](arguments#boolean)
`[-b bypass_checks]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /grant mmr
Grant units equivalent to an MMR value to a set of nations

**Arguments:**

`<receivers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<mmr>` - [MMRDouble](arguments#mmrdouble)
4 decimal numbers representing barracks, factory, hangar, drydock
`[multiplier=1]` - [int](arguments#int)
Number of buys to multiply this grant by
(A whole number)
`[mode=FULL]` - [MMRBuyMode](arguments#mmrbuymode)
If to grant as a daily buy, or full MMR
__MMR options:__
> `[-u is_additional_units]` - [boolean](arguments#boolean)
> If the mmr being granted is for new units, rather than only the difference from current units
> `[-m onlySendMissingFunds]` - [boolean](arguments#boolean)
> Only send funds the receiver is lacking from the amount
__Account options:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Note options:__
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly from balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[bank_note=#grant]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Transfer note
> Use `#IGNORE` to not deduct from deposits
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
> `[-c deduct_as_cash]` - [boolean](arguments#boolean)
> Have the transfer valued as cash in nation holdings
__Escrow:__
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)

`[-pr ping_role]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-ps ping_when_sent]` - [boolean](arguments#boolean)
`[-b bypass_checks]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /grant project
Grant a project to a set of nations

**Arguments:**

`<receivers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<project>` - [Project](arguments#project)
A project name. Replace spaces with `_`. See: <https://politicsandwar.com/nation/projects/>
__Project options:__
> `[-m onlySendMissingFunds]` - [boolean](arguments#boolean)
> Only send funds the receiver is lacking from the amount
__Account options:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Note options:__
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly from balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[bank_note=#grant]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Transfer note
> Use `#IGNORE` to not deduct from deposits
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
> `[-c deduct_as_cash]` - [boolean](arguments#boolean)
> Have the transfer valued as cash in nation holdings
__Escrow:__
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)
__Policy/Project cost reduction:__
> `[-dpta technological_advancement]` - [Boolean](arguments#boolean)
> Apply the specified domestic policy for determining cost
> `[-gsa gov_support_agency]` - [Boolean](arguments#boolean)
> Apply the specified project for determining cost
> `[-bda domestic_affairs]` - [Boolean](arguments#boolean)

`[-pr ping_role]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-ps ping_when_sent]` - [boolean](arguments#boolean)
`[-b bypass_checks]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /grant request approve
Confirm a grant request

**Arguments:**

`<request>` - [GrantRequest](arguments#grantrequest)
A grant request id

**Permission:**
- [Role(ECON, any)](permissions#role)

---

## /grant request cancel
`No description provided`

**Arguments:**

`<request>` - [GrantRequest](arguments#grantrequest)
A grant request id

**Permission:**
- [Role(ECON/ECON_STAFF, any)](permissions#role)

---

## /grant request create
Request a grant from the grant request channel

**Arguments:**

`<reason>` - [String](arguments#string)
A single line of text
`<receiver>` - [NationOrAlliance](arguments#nationoralliance)
A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id
`<command>` - [JSONObject](arguments#jsonobject)
`<estimate_amount>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts

**Permission:**
- [Role(ECON_WITHDRAW_SELF/ECON/ECON_STAFF/MEMBER, any)](permissions#role)

---

## /grant research
Grant research cost to nations

**Arguments:**

`<receivers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<research>` - [Map&lt;Research,Integer&gt;](arguments#mapresearchinteger)
A comma separated list of research and their amounts
__Amount option:__
> `[-z research_from_zero]` - [boolean](arguments#boolean)
> Grant the research cost from zero prior research
> `[-m onlySendMissingFunds]` - [boolean](arguments#boolean)
> Only send funds the receiver is lacking from the amount
__Account options:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Note options:__
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly from balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[bank_note=#grant]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Transfer note
> Use `#IGNORE` to not deduct from deposits
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
> `[-c deduct_as_cash]` - [boolean](arguments#boolean)
> Have the transfer valued as cash in nation holdings
__Escrow:__
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)

`[-pr ping_role]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-ps ping_when_sent]` - [boolean](arguments#boolean)
`[-b bypass_checks]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /grant unit
Grant units to a set of nations

**Arguments:**

`<receivers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<units>` - [Map&lt;MilitaryUnit,Long&gt;](arguments#mapmilitaryunitlong)
A comma separated list of units and their amounts
__Unit options:__
> `<scale_per_city>` - [boolean](arguments#boolean)
> Multiple the units specified by the receivers cities
> `<only_missing_units>` - [boolean](arguments#boolean)
> Only send funds for units the receiver is lacking
> `[-m onlySendMissingFunds]` - [boolean](arguments#boolean)
> Only send funds the receiver is lacking from the amount
> `[-nc no_cash]` - [boolean](arguments#boolean)
> Don't send any cash, only other resources
__Account options:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Note options:__
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly from balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[bank_note=#grant]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Transfer note
> Use `#IGNORE` to not deduct from deposits
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
> `[-c deduct_as_cash]` - [boolean](arguments#boolean)
> Have the transfer valued as cash in nation holdings
__Escrow:__
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)

`[-pr ping_role]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-ps ping_when_sent]` - [boolean](arguments#boolean)
`[-b bypass_checks]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /grant warchest
Grant a multiple of the warchest requirements to a set of nations
Use 1 for the default warchest
If no warchest is configured, a default will be used, see setting `WARCHEST_PER_CITY`

**Arguments:**

`<receivers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<ratio>` - [double](arguments#double)
A decimal number
__Amount option:__
> `[-m onlySendMissingFunds]` - [boolean](arguments#boolean)
> Only send funds the receiver is lacking from the amount
__Account options:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Note options:__
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly from balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[bank_note=#grant]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Transfer note
> Use `#IGNORE` to not deduct from deposits
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
> `[-c deduct_as_cash]` - [boolean](arguments#boolean)
> Have the transfer valued as cash in nation holdings
__Escrow:__
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)

`[-pr ping_role]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-ps ping_when_sent]` - [boolean](arguments#boolean)
`[-b bypass_checks]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /grant_template create build
Create a new build grant template

**Arguments:**

`<name>` - [String](arguments#string)
The name of the template
Alphanumerical
(A single line of text)
`<allowedRecipients>` - [NationFilter](arguments#nationfilter)
A filter for nations allowed to receive this grant
Use your alliance link for all nations
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
(A comma separated list of filters (can include nations and alliances))
`[-c build]` - [CityBuild](arguments#citybuild)
Only grant this specific city build
Defaults to allow any city build
(City build json or url)
`[-m mmr]` - [MMRInt](arguments#mmrint)
The MMR required for grants via this template
(4 whole numbers representing barracks,factory,hangar,drydock)
`[-o only_new_cities]` - [boolean](arguments#boolean)
Only allow granting builds for new cities
(Past 10 days)
`[-t allow_after_days]` - [Integer](arguments#integer)
Allow grants to cities that have not received a build in the past X days
Defaults to no limit
(A whole number)
`[-a allow_after_offensive]` - [boolean](arguments#boolean)
Allow sending to cities after the receiver has had an offensive war
e.g. For for switching builds after a counter
Defaults to False
`[-i allow_after_infra]` - [boolean](arguments#boolean)
Allow sending to cities where infrastructure has been damaged
Defaults to False
`[-aa allow_all]` - [boolean](arguments#boolean)
Always allow granting (even if they have received another city build grant)
`[-lp allow_after_land_or_project]` - [boolean](arguments#boolean)
Allow granting after purchasing land or a project
Defaults to False
`[-e econRole]` - [Role](arguments#role)
The role that can grant this template to others
Defaults to the ECON role (see `{prefix}role setalias`)
(A discord role name or mention)
`[-s selfRole]` - [Role](arguments#role)
The role that can grant this template to itself
Defaults to disabled
(A discord role name or mention)
`[-b bracket]` - [TaxBracket](arguments#taxbracket)
The tax bracket account to use for withdrawals
e.g. For a growth circle
Defaults to None
See: <https://github.com/xdnw/locutus/wiki/tax_automation#tax-bracket-accounts>
(A tax id or url)
`[-r useReceiverBracket]` - [boolean](arguments#boolean)
If the receiver's tax bracket is used as the tax bracket account
Defaults to false
Alternative to `bracket`
`[-mt maxTotal]` - [Integer](arguments#integer)
Global grants allowed for this template
Defaults to unlimited
(A whole number)
`[-md maxDay]` - [Integer](arguments#integer)
Grants allowed for this template per day
Defaults to unlimited
(A whole number)
`[-mgd maxGranterDay]` - [Integer](arguments#integer)
Grants allowed for this template per day by the same sender
Defaults to unlimited
(A whole number)
`[-mgt maxGranterTotal]` - [Integer](arguments#integer)
Grants allowed for this template by the same sender
Defaults to unlimited
(A whole number)
`[-expire expireTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-decay decayTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default decaying expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-ignore allowIgnore]` - [boolean](arguments#boolean)
Do not include grants in member balances by default
Defaults to false
`[-repeat repeatable_time]` - [Long\[Timediff\]](arguments#longtimediff)
If the template can be sent to the same receiver multiple times
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-infra include_infra]` - [boolean](arguments#boolean)
If the build grant includes infra
`[-land include_land]` - [Integer](arguments#integer)
The amount of land to include in the build
Defaults to none
(A whole number)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /grant_template create city
Create a new city grant template

**Arguments:**

`<name>` - [String](arguments#string)
The name of the template
Alphanumerical
(A single line of text)
`<allowedRecipients>` - [NationFilter](arguments#nationfilter)
A filter for nations allowed to receive this grant
Use your alliance link for all nations
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
(A comma separated list of filters (can include nations and alliances))
`<minCity>` - [Integer](arguments#integer)
The minimum city range allowed to receive grants
(A whole number)
`<maxCity>` - [Integer](arguments#integer)
The maximum city allowed to grant up to
(A whole number)
`[-e econRole]` - [Role](arguments#role)
The role that can grant this template to others
Defaults to the ECON role (see `{prefix}role setalias`)
(A discord role name or mention)
`[-s selfRole]` - [Role](arguments#role)
The role that can grant this template to itself
Defaults to disabled
(A discord role name or mention)
`[-b bracket]` - [TaxBracket](arguments#taxbracket)
The tax bracket account to use for withdrawals
e.g. For a growth circle
Defaults to None
See: <https://github.com/xdnw/locutus/wiki/tax_automation#tax-bracket-accounts>
(A tax id or url)
`[-r useReceiverBracket]` - [boolean](arguments#boolean)
If the receiver's tax bracket is used as the tax bracket account
Defaults to false
Alternative to `bracket`
`[-mt maxTotal]` - [Integer](arguments#integer)
Global grants allowed for this template
Defaults to unlimited
(A whole number)
`[-md maxDay]` - [Integer](arguments#integer)
Grants allowed for this template per day
Defaults to unlimited
(A whole number)
`[-mgd maxGranterDay]` - [Integer](arguments#integer)
Grants allowed for this template per day by the same sender
Defaults to unlimited
(A whole number)
`[-mgt maxGranterTotal]` - [Integer](arguments#integer)
Grants allowed for this template by the same sender
Defaults to unlimited
(A whole number)
`[-expire expireTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-decay decayTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default decaying expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-ignore allowIgnore]` - [boolean](arguments#boolean)
Do not include grants in member balances by default
Defaults to false
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /grant_template create infra
Create a new infra grant template

**Arguments:**

`<name>` - [String](arguments#string)
The name of the template
Alphanumerical
(A single line of text)
`<allowedRecipients>` - [NationFilter](arguments#nationfilter)
A filter for nations allowed to receive this grant
Use your alliance link for all nations
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
(A comma separated list of filters (can include nations and alliances))
`<level>` - [Integer](arguments#integer)
The infra level allowed to grant to
(A whole number)
`[-n onlyNewCities]` - [boolean](arguments#boolean)
Only allow grants to new cities (past 10 days)
Defaults to false
`[-o requireNOffensives]` - [Integer](arguments#integer)
Require N offensive wars before allowing infra grants
(A whole number)
`[-a allowRebuild]` - [boolean](arguments#boolean)
Allow granting infra to cities that have received a grant in the past provided it has received damage
`[-e econRole]` - [Role](arguments#role)
The role that can grant this template to others
Defaults to the ECON role (see `{prefix}role setalias`)
(A discord role name or mention)
`[-s selfRole]` - [Role](arguments#role)
The role that can grant this template to itself
Defaults to disabled
(A discord role name or mention)
`[-b bracket]` - [TaxBracket](arguments#taxbracket)
The tax bracket account to use for withdrawals
e.g. For a growth circle
Defaults to None
See: <https://github.com/xdnw/locutus/wiki/tax_automation#tax-bracket-accounts>
(A tax id or url)
`[-r useReceiverBracket]` - [boolean](arguments#boolean)
If the receiver's tax bracket is used as the tax bracket account
Defaults to false
Alternative to `bracket`
`[-mt maxTotal]` - [Integer](arguments#integer)
Global grants allowed for this template
Defaults to unlimited
(A whole number)
`[-md maxDay]` - [Integer](arguments#integer)
Grants allowed for this template per day
Defaults to unlimited
(A whole number)
`[-mgd maxGranterDay]` - [Integer](arguments#integer)
Grants allowed for this template per day by the same sender
Defaults to unlimited
(A whole number)
`[-mgt maxGranterTotal]` - [Integer](arguments#integer)
Grants allowed for this template by the same sender
Defaults to unlimited
(A whole number)
`[-expire expireTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-decay decayTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default decaying expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-ignore allowIgnore]` - [boolean](arguments#boolean)
Do not include grants in member balances by default
Defaults to false
`[-repeat repeatable_time]` - [Long\[Timediff\]](arguments#longtimediff)
If the template can be sent to the same receiver multiple times
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /grant_template create land
Create a new land grant template

**Arguments:**

`<name>` - [String](arguments#string)
The name of the template
Alphanumerical
(A single line of text)
`<allowedRecipients>` - [NationFilter](arguments#nationfilter)
A filter for nations allowed to receive this grant
Use your alliance link for all nations
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
(A comma separated list of filters (can include nations and alliances))
`<level>` - [Integer](arguments#integer)
The land level to grant up to (inclusive)
(A whole number)
`[-n onlyNewCities]` - [boolean](arguments#boolean)
Only allow grants to new cities (past 10 days)
`[-e econRole]` - [Role](arguments#role)
The role that can grant this template to others
Defaults to the ECON role (see `{prefix}role setalias`)
(A discord role name or mention)
`[-s selfRole]` - [Role](arguments#role)
The role that can grant this template to itself
Defaults to disabled
(A discord role name or mention)
`[-b bracket]` - [TaxBracket](arguments#taxbracket)
The tax bracket account to use for withdrawals
e.g. For a growth circle
Defaults to None
See: <https://github.com/xdnw/locutus/wiki/tax_automation#tax-bracket-accounts>
(A tax id or url)
`[-r useReceiverBracket]` - [boolean](arguments#boolean)
If the receiver's tax bracket is used as the tax bracket account
Defaults to false
Alternative to `bracket`
`[-mt maxTotal]` - [Integer](arguments#integer)
Global grants allowed for this template
Defaults to unlimited
(A whole number)
`[-md maxDay]` - [Integer](arguments#integer)
Grants allowed for this template per day
Defaults to unlimited
(A whole number)
`[-mgd maxGranterDay]` - [Integer](arguments#integer)
Grants allowed for this template per day by the same sender
Defaults to unlimited
(A whole number)
`[-mgt maxGranterTotal]` - [Integer](arguments#integer)
Grants allowed for this template by the same sender
Defaults to unlimited
(A whole number)
`[-expire expireTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-decay decayTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default decaying expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-ignore allowIgnore]` - [boolean](arguments#boolean)
Do not include grants in member balances by default
Defaults to false
`[-repeat repeatable_time]` - [Long\[Timediff\]](arguments#longtimediff)
If the template can be sent to the same receiver multiple times
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /grant_template create project
Create a new project grant template

**Arguments:**

`<name>` - [String](arguments#string)
The name of the template
Alphanumerical
(A single line of text)
`<allowedRecipients>` - [NationFilter](arguments#nationfilter)
A filter for nations allowed to receive this grant
Use your alliance link for all nations
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
(A comma separated list of filters (can include nations and alliances))
`<project>` - [Project](arguments#project)
The project to grant
(A project name. Replace spaces with `_`. See: <https://politicsandwar.com/nation/projects/>)
`[-e econRole]` - [Role](arguments#role)
The role that can grant this template to others
Defaults to the ECON role (see `{prefix}role setalias`)
(A discord role name or mention)
`[-s selfRole]` - [Role](arguments#role)
The role that can grant this template to itself
Defaults to disabled
(A discord role name or mention)
`[-b bracket]` - [TaxBracket](arguments#taxbracket)
The tax bracket account to use for withdrawals
e.g. For a growth circle
Defaults to None
See: <https://github.com/xdnw/locutus/wiki/tax_automation#tax-bracket-accounts>
(A tax id or url)
`[-r useReceiverBracket]` - [boolean](arguments#boolean)
If the receiver's tax bracket is used as the tax bracket account
Defaults to false
Alternative to `bracket`
`[-mt maxTotal]` - [Integer](arguments#integer)
Global grants allowed for this template
Defaults to unlimited
(A whole number)
`[-md maxDay]` - [Integer](arguments#integer)
Grants allowed for this template per day
Defaults to unlimited
(A whole number)
`[-mgd maxGranterDay]` - [Integer](arguments#integer)
Grants allowed for this template per day by the same sender
Defaults to unlimited
(A whole number)
`[-mgt maxGranterTotal]` - [Integer](arguments#integer)
Grants allowed for this template by the same sender
Defaults to unlimited
(A whole number)
`[-expire expireTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-decay decayTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default decaying expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-ignore allowIgnore]` - [boolean](arguments#boolean)
Do not include grants in member balances by default
Defaults to false
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /grant_template create raws
Create a new raws grant template

**Arguments:**

`<name>` - [String](arguments#string)
The name of the template
Alphanumerical
(A single line of text)
`<allowedRecipients>` - [NationFilter](arguments#nationfilter)
A filter for nations allowed to receive this grant
Use your alliance link for all nations
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
(A comma separated list of filters (can include nations and alliances))
`<days>` - [long](arguments#long)
Allow disbursing raw resources to run cities for up to a number of days
(A whole number)
`[-o overdrawPercent]` - [Long](arguments#long)
Allow oversupply of resources by a certain percent
Defaults to: 20 (percent)
(A whole number)
`[-e econRole]` - [Role](arguments#role)
The role that can grant this template to others
Defaults to the ECON role (see `{prefix}role setalias`)
(A discord role name or mention)
`[-s selfRole]` - [Role](arguments#role)
The role that can grant this template to itself
Defaults to disabled
(A discord role name or mention)
`[-b bracket]` - [TaxBracket](arguments#taxbracket)
The tax bracket account to use for withdrawals
e.g. For a growth circle
Defaults to None
See: <https://github.com/xdnw/locutus/wiki/tax_automation#tax-bracket-accounts>
(A tax id or url)
`[-r useReceiverBracket]` - [boolean](arguments#boolean)
If the receiver's tax bracket is used as the tax bracket account
Defaults to false
Alternative to `bracket`
`[-mt maxTotal]` - [Integer](arguments#integer)
Global grants allowed for this template
Defaults to unlimited
(A whole number)
`[-md maxDay]` - [Integer](arguments#integer)
Grants allowed for this template per day
Defaults to unlimited
(A whole number)
`[-mgd maxGranterDay]` - [Integer](arguments#integer)
Grants allowed for this template per day by the same sender
Defaults to unlimited
(A whole number)
`[-mgt maxGranterTotal]` - [Integer](arguments#integer)
Grants allowed for this template by the same sender
Defaults to unlimited
(A whole number)
`[-expire expireTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-decay decayTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default decaying expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-ignore allowIgnore]` - [boolean](arguments#boolean)
Do not include grants in member balances by default
Defaults to false
`[-repeat repeatable_time]` - [Long\[Timediff\]](arguments#longtimediff)
If the template can only sent to the same receiver once
Defaults to 1d
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /grant_template create research
Create a new research grant template

**Arguments:**

`<name>` - [String](arguments#string)
The name of the template
Alphanumerical
(A single line of text)
`<allowedRecipients>` - [NationFilter](arguments#nationfilter)
A filter for nations allowed to receive this grant
Use your alliance link for all nations
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
(A comma separated list of filters (can include nations and alliances))
`<research>` - [Map&lt;Research,Integer&gt;](arguments#mapresearchinteger)
The project to grant
(A comma separated list of research and their amounts)
`<from_zero>` - [boolean](arguments#boolean)
If the research cost should be granted from 0
Instead of the price from the receiver's current research is
`[-e econRole]` - [Role](arguments#role)
The role that can grant this template to others
Defaults to the ECON role (see `{prefix}role setalias`)
(A discord role name or mention)
`[-s selfRole]` - [Role](arguments#role)
The role that can grant this template to itself
Defaults to disabled
(A discord role name or mention)
`[-b bracket]` - [TaxBracket](arguments#taxbracket)
The tax bracket account to use for withdrawals
e.g. For a growth circle
Defaults to None
See: <https://github.com/xdnw/locutus/wiki/tax_automation#tax-bracket-accounts>
(A tax id or url)
`[-r useReceiverBracket]` - [boolean](arguments#boolean)
If the receiver's tax bracket is used as the tax bracket account
Defaults to false
Alternative to `bracket`
`[-mt maxTotal]` - [Integer](arguments#integer)
Global grants allowed for this template
Defaults to unlimited
(A whole number)
`[-md maxDay]` - [Integer](arguments#integer)
Grants allowed for this template per day
Defaults to unlimited
(A whole number)
`[-mgd maxGranterDay]` - [Integer](arguments#integer)
Grants allowed for this template per day by the same sender
Defaults to unlimited
(A whole number)
`[-mgt maxGranterTotal]` - [Integer](arguments#integer)
Grants allowed for this template by the same sender
Defaults to unlimited
(A whole number)
`[-expire expireTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-decay decayTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default decaying expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-ignore allowIgnore]` - [boolean](arguments#boolean)
Do not include grants in member balances by default
Defaults to false
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /grant_template create warchest
Create a new warchest grant template

**Arguments:**

`<name>` - [String](arguments#string)
The name of the template
Alphanumerical
(A single line of text)
`<allowedRecipients>` - [NationFilter](arguments#nationfilter)
A filter for nations allowed to receive this grant
Use your alliance link for all nations
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
(A comma separated list of filters (can include nations and alliances))
`[-a allowancePerCity]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
The warchest allowed to grant (per city)
Defaults to the guild setting: `WARCHEST_PER_CITY`
(A comma separated list of resources and their amounts)
`[-t trackDays]` - [Long](arguments#long)
Allow granting warchest if they have not received it in the past number of days
(A whole number)
`[-c subtractExpenditure]` - [boolean](arguments#boolean)
Allow granting warchest that has been consumed in war
`[-o overdrawPercent]` - [Long](arguments#long)
Allow granting a certain percent above the allowance to account for unintended losses (e.g. looting)
Defaults to 0 (percent)
(A whole number)
`[-e econRole]` - [Role](arguments#role)
The role that can grant this template to others
Defaults to the ECON role (see `{prefix}role setalias`)
(A discord role name or mention)
`[-s selfRole]` - [Role](arguments#role)
The role that can grant this template to itself
Defaults to disabled
(A discord role name or mention)
`[-b bracket]` - [TaxBracket](arguments#taxbracket)
The tax bracket account to use for withdrawals
e.g. For a growth circle
Defaults to None
See: <https://github.com/xdnw/locutus/wiki/tax_automation#tax-bracket-accounts>
(A tax id or url)
`[-r useReceiverBracket]` - [boolean](arguments#boolean)
If the receiver's tax bracket is used as the tax bracket account
Defaults to false
Alternative to `bracket`
`[-mt maxTotal]` - [Integer](arguments#integer)
Global grants allowed for this template
Defaults to unlimited
(A whole number)
`[-md maxDay]` - [Integer](arguments#integer)
Grants allowed for this template per day
Defaults to unlimited
(A whole number)
`[-mgd maxGranterDay]` - [Integer](arguments#integer)
Grants allowed for this template per day by the same sender
Defaults to unlimited
(A whole number)
`[-mgt maxGranterTotal]` - [Integer](arguments#integer)
Grants allowed for this template by the same sender
Defaults to unlimited
(A whole number)
`[-expire expireTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-decay decayTime]` - [Long\[Timediff\]](arguments#longtimediff)
Add a default decaying expiry time to grants sent via this template
e.g. 60d
The granter can specify an expiry shorter than this value
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-ignore allowIgnore]` - [boolean](arguments#boolean)
Do not include grants in member balances by default
Defaults to false
`[-repeat repeatable_time]` - [Long\[Timediff\]](arguments#longtimediff)
If the template can be sent to the same receiver multiple times
Defaults to 1d
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /grant_template delete
Delete a grant template

**Arguments:**

`<template>` - [AGrantTemplate](arguments#agranttemplate)
The name of a created grant template
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /grant_template disable
Set an active grant template as disabled

**Arguments:**

`<template>` - [AGrantTemplate](arguments#agranttemplate)
The name of a created grant template

**Permission:**
- [Role(ECON)](permissions#role)

---

## /grant_template enable
Set a disabled grant template as enabled

**Arguments:**

`<template>` - [AGrantTemplate](arguments#agranttemplate)
The name of a created grant template

**Permission:**
- [Role(ECON)](permissions#role)

---

## /grant_template info
Full information about a grant template

**Arguments:**

`<template>` - [AGrantTemplate](arguments#agranttemplate)
The name of a created grant template
`[receiver]` - [DBNation](arguments#dbnation)
View additional info related to granting the template to this nation
Such as cost/eligability
(nation id, name or url)
`[value]` - [String](arguments#string)
The value to provide to the grant template
Such as:
- Number (infra, land, grant, city, raws)
- City build json (build)
- Resources (warchest)
(A single line of text)
`[-e show_command]` - [boolean](arguments#boolean)
Show the command used to create this template
i.e. If you want to copy or recreate the template

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /grant_template list
List all grant templates for the specified category

**Arguments:**

`[category]` - [TemplateTypes](arguments#templatetypes)
The category of templates to list
Defaults to all categories
(A category for a grant template)
`[-d listDisabled]` - [boolean](arguments#boolean)
List the disabled grant templates

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /grant_template send
`This command is public`

Attempt to send a grant template to a nation if they are eligable
Reports the missing requirements if the grant cannot be sent
You must create templates in order to use this command
Alternatively use the non template grant commands to send funds if you don't need access controls

**Arguments:**

`<template>` - [AGrantTemplate](arguments#agranttemplate)
The name of a created grant template
`<receiver>` - [DBNation](arguments#dbnation)
nation id, name or url
`[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date
`[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
`[-i ignore]` - [Boolean](arguments#boolean)
`[-p customValue]` - [String](arguments#string)
A single line of text
`[-em escrowMode]` - [EscrowMode](arguments#escrowmode)
The mode for escrowing funds for a transfer, such as when a receiver is blockaded
`[-f force]` - [boolean](arguments#boolean)

---

## /help argument
`This command is public`

Display help information for a command argument type

**Arguments:**

`<argument>` - [Parser](arguments#parser)
`[-s skipOptionalArgs]` - [boolean](arguments#boolean)

---

## /help command
`This command is public`

Show the description, usage information and permissions for a command

**Arguments:**

`<command>` - [ICommand](arguments#icommand)
A discord slash command reference for the bot

---

## /help find_argument
Locate a nation placeholder you are looking for.
Use keywords for relevant results, or ask a question.

**Arguments:**

`<search>` - [String](arguments#string)
A single line of text
`[instructions]` - [String](arguments#string)
`[-g useGPT]` - [boolean](arguments#boolean)
`[-n numResults]` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /help find_command
Locate a command you are looking for.
Use keywords for relevant results, or ask a question.

**Arguments:**

`<search>` - [String](arguments#string)
A single line of text
`[instructions]` - [String](arguments#string)
`[-g useGPT]` - [boolean](arguments#boolean)
`[-n numResults]` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /help find_nation_placeholder
Locate a nation placeholder you are looking for.
Use keywords for relevant results, or ask a question.

**Arguments:**

`<search>` - [String](arguments#string)
A single line of text
`[instructions]` - [String](arguments#string)
`[-g useGPT]` - [boolean](arguments#boolean)
`[-n numResults]` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /help find_setting
`This command is public`

Locate a setting you are looking for.
Use keywords for relevant results, or ask a question.

**Arguments:**

`<query>` - [String](arguments#string)
A single line of text
`[num_results=5]` - [int](arguments#int)
A whole number

---

## /help moderation_check
`This command is public`

Check a message for moderation to see if it is flagged

**Arguments:**

`<input>` - [String](arguments#string)
A single line of text

---

## /help nation_placeholder
`This command is public`

Show the description, usage information and permissions for a nation placeholder

**Arguments:**

`<command>` - [ParametricCallable\[NationAttributeCallable\]](arguments#parametriccallablenationattributecallable)
The name of a nation attribute
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>

---

## /infra cost
`This command is public`

Calculate the costs of purchasing infra (from current to max)

**Arguments:**

`<currentInfra>` - [int](arguments#int)
A whole number
`<maxInfra>` - [int](arguments#int)
`[urbanization=false]` - [boolean](arguments#boolean)
`[center_for_civil_engineering=false]` - [boolean](arguments#boolean)
`[advanced_engineering_corps=false]` - [boolean](arguments#boolean)
`[government_support_agency=false]` - [boolean](arguments#boolean)
`[-c cities=1]` - [int](arguments#int)

---

## /infra roi
`This command is public`

Calculate how many days it takes to ROI on the last improvement slot for a specified infra level

**Arguments:**

`<city>` - [DBCity](arguments#dbcity)
City url
`<infraLevel>` - [int](arguments#int)
A whole number
`[-c continent]` - [Continent](arguments#continent)
Continent name
`[-r rad_index]` - [Double](arguments#double)
A decimal number
`[-p forceProjects]` - [Set&lt;Project&gt;](arguments#setproject)
A comma separated list of nation projects
`[-d openMarkets]` - [boolean](arguments#boolean)
`[-m mmr]` - [MMRInt](arguments#mmrint)
4 whole numbers representing barracks,factory,hangar,drydock
`[-l land]` - [Double](arguments#double)

---

## /interview channel auto_rename
Rename channels and set their topic (if empty) in a category to match the nation registered to the user added

**Arguments:**

`<categories>` - [Set&lt;Category&gt;](arguments#setcategory)
A comma separated list of discord categories
`[-m allow_non_members]` - [boolean](arguments#boolean)
`[-v allow_vm]` - [boolean](arguments#boolean)
`[-n list_missing]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## /interview create
`This command is public`

Create an interview channel

**Arguments:**

`[user=%user%]` - [User](arguments#user)
A discord user mention, or if a nation name, id or url if they are registered

---

## /interview iacat
Set the discord category for an interview channel

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)

---

## /interview iachannels
List the interview channels, by category + activity

**Arguments:**

`<filter>` - [String](arguments#string)
A single line of text
`[time=1d]` - [long\[Timediff\]](arguments#longtimediff)
Highlight channels inactive for longer than the time specified
(A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)

---

## /interview incentiveRanking
Ranking of nations by how many incentives they have received
Settings: `REWARD_MENTOR` and `REWARD_REFERRAL`

**Arguments:**

`<timestamp>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Permission:**
- [Role(INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /interview interviewMessage
Send a message to the interview channels of the nations specified

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<message>` - [String](arguments#string)
A single line of text
`[-p pingMentee]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /interview listMentors
List mentors, grouped by their respective mentees

**Arguments:**

`[mentors=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[mentees=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[timediff=2w]` - [long\[Timediff\]](arguments#longtimediff)
Activity requirements for mentors
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-a includeAudit]` - [boolean](arguments#boolean)
Include an audit summary with the list
`[-u ignoreUnallocatedMembers]` - [boolean](arguments#boolean)
Do NOT list members without a mentor
`[-i listIdleMentors]` - [boolean](arguments#boolean)
List mentors without any active mentees

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /interview mentee
Assign yourself as someone's mentor

**Arguments:**

`<mentee>` - [DBNation](arguments#dbnation)
nation id, name or url
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## /interview mentor
Assign a mentor to a mentee

**Arguments:**

`<mentor>` - [DBNation](arguments#dbnation)
nation id, name or url
`<mentee>` - [DBNation](arguments#dbnation)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /interview mymentees
List mentees, grouped by their respective mentors

**Arguments:**

`[mentees=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[timediff=2w]` - [long\[Timediff\]](arguments#longtimediff)
Activity requirements for mentors
(A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /interview questions set
Set the interview message

**Arguments:**

`<message>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /interview questions view
View the interview message

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)

---

## /interview recruitmentRankings
`This command is public`

Rank alliances by their new members over a timeframe
A recruitment is when a NONE which was not a former member within the timeframe gets set to member

**Arguments:**

`<cutoff>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[topX=80]` - [int](arguments#int)
Top X alliances to show in the ranking
(A whole number)
`[-u uploadFile]` - [boolean](arguments#boolean)

---

## /interview setReferrer
Set yourself as the referrer for a user

**Arguments:**

`<user>` - [User](arguments#user)
A discord user mention, or if a nation name, id or url if they are registered

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF/INTERVIEWER/MENTOR/RECRUITER, any)](permissions#role)

---

## /interview setreferrerid
Set yourself as the referrer for a user

**Arguments:**

`<userId>` - [Long](arguments#long)
A whole number

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF/INTERVIEWER/MENTOR/RECRUITER, any)](permissions#role)

---

## /interview sheet
List nations and their interview progress

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /interview sortInterviews
Sort the interview channels to an audit category
An appropriate discord category must exist in the form: `interview-CATEGORY`
Allowed categories: `INACTIVE,ENTRY,RAIDS,BANK,SPIES,BUILD,COUNTERS,TEST,ARCHIVE`

**Arguments:**

`[sortCategorized=true]` - [boolean](arguments#boolean)
Sort channels already in a category

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)

---

## /interview syncInterviews
Force an update of all interview channels, delete unused channels and print the results

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)

---

## /interview unassignMentee
Unassign a mentee from all mentors

**Arguments:**

`<mentee>` - [DBNation](arguments#dbnation)
nation id, name or url

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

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

`<currentLand>` - [int](arguments#int)
A whole number
`<maxLand>` - [int](arguments#int)
`[rapidExpansion=false]` - [boolean](arguments#boolean)
`[arable_land_agency=false]` - [boolean](arguments#boolean)
`[advanced_engineering_corps=false]` - [boolean](arguments#boolean)
`[government_support_agency=false]` - [boolean](arguments#boolean)
`[-c cities=1]` - [int](arguments#int)

---

## /land roi
`This command is public`

Calculate how many days it takes to ROI on the last 50 land for a specified level

**Arguments:**

`<city>` - [DBCity](arguments#dbcity)
City url
`<landLevel>` - [double](arguments#double)
A decimal number
`[-c continent]` - [Continent](arguments#continent)
Continent name
`[-r rad_index]` - [Double](arguments#double)
`[-p forceProjects]` - [Set&lt;Project&gt;](arguments#setproject)
A comma separated list of nation projects
`[-d openMarkets]` - [boolean](arguments#boolean)
`[-m mmr]` - [MMRInt](arguments#mmrint)
4 whole numbers representing barracks,factory,hangar,drydock
`[-l infra]` - [Double](arguments#double)

---

## /mail command
Bulk send the result of a bot command to a list of nations in your alliance
The command will run as each user
Nations which are not registered or lack permission to use a command will result in an error
It is recommended to review the output sheet before confirming and sending the results

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Nations to mail command results to
(A comma separated list of nations, alliances and filters)
`<subject>` - [String](arguments#string)
A single line of text
`<command>` - [String](arguments#string)
The locutus command to run
(A single line of text)
`<body>` - [String\[TextArea\]](arguments#stringtextarea)
Message to send along with the command result
(A single line of text)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-d sendDM]` - [boolean](arguments#boolean)
Send as a discord direct message
`[-m skipMail]` - [boolean](arguments#boolean)
Skip sending in-game mail
(only valid if `sendDM` is true)

**Permission:**
- [Role(ADMIN)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /mail read
Read and display an in-game message for an id from a nation's account
The nation must be your own or in the same alliance
Login details via `/credentials login`

**Arguments:**

`<message_id>` - [int](arguments#int)
A whole number
`[account]` - [DBNation](arguments#dbnation)
nation id, name or url

**Permission:**
- [Role(MAIL)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /mail recruit
Test your alliance recruitment message by sending it to the bot creator's nation

`This command has no arguments`


**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /mail reply
Reply to an in-game mail message
Supports subject and body nation placeholders
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>

**Arguments:**

`<receiver>` - [DBNation](arguments#dbnation)
The nation you are replying to
(nation id, name or url)
`<url>` - [String](arguments#string)
The url of the mail
(A single line of text)
`<message>` - [String](arguments#string)
A single line of text
`[-s sender]` - [DBNation](arguments#dbnation)
The account to reply with
Must be the same account that received the mail
(nation id, name or url)

**Permission:**
- [Role(MAIL)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /mail search
Show ingame mail and optionally the responses
Results are in a spreadsheet
A search term can be specified to only show messages containing that in the subject line
By default only unread messages are checked

**Arguments:**

`[account]` - [DBNation](arguments#dbnation)
The account to check the mail of
Defaults to your own nation
(nation id, name or url)
`[-q search_for]` - [String](arguments#string)
The term to search for
Defaults to show all messages
(A single line of text)
`[-u skip_unread]` - [boolean](arguments#boolean)
Don't search unread messages
Defaults to false
`[-r check_read]` - [boolean](arguments#boolean)
`[-c read_content]` - [boolean](arguments#boolean)
`[-g group_by_nation]` - [boolean](arguments#boolean)
If responses are grouped by nation
`[-n count_replies]` - [boolean](arguments#boolean)
If responses are counted

**Permission:**
- [IsAlliance](permissions#isalliance)

---

## /mail send
`This command is public`

Send in-game mail to a list of nations
Supports subject and body nation placeholders
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
Append the channel id to the subject to direct responses there:
`Hello Nation/12345678910`
(Note: DM Borg to setup mail responses)

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<subject>` - [String](arguments#string)
A single line of text
`<message>` - [String\[TextArea\]](arguments#stringtextarea)
`[-f force]` - [boolean](arguments#boolean)
`[-l sendFromGuildAccount]` - [boolean](arguments#boolean)
Send from the api key registered to the guild
`[-a apiKey]` - [String](arguments#string)
The api key to use to send the mail
(A single line of text)

---

## /mail sheet
Bulk send in-game mail from a google sheet
Columns: `nation`, `subject`, `body`
Other bulk mail commands forward to this command

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-f force]` - [boolean](arguments#boolean)
`[-d dm]` - [boolean](arguments#boolean)
`[-m skipMail]` - [boolean](arguments#boolean)

**Permission:**
- [HasApi](permissions#hasapi)
- [Role(ADMIN)](permissions#role)

---

## /mail targets
Send spy or war blitz sheets to individual nations
Blitz Sheet Columns: `nation`, `attacker 1`, `attacker 2`, `attacker 3`

**Arguments:**

__Sheets:__
> `[blitzSheet]` - [SpreadSheet](arguments#spreadsheet)
> URL of the war blitz sheet to send
> (A google spreadsheet id or url
> For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use)
> `[spySheet]` - [SpreadSheet](arguments#spreadsheet)
> URL of the spy sheet to send
> (A google spreadsheet id or url
> For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use)
> `[-l useLeader]` - [boolean](arguments#boolean)
> Parse using nation leader names instead of nation names
__Filter Nations:__
> `[allowedNations=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
> Which attacker nations to send mails to (defaults to all)
> (A comma separated list of nations, alliances and filters)
> `[allowedEnemies]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
> Which defender nations to include in mails (defaults to all)
> (A comma separated list of nations, alliances and filters)
__Mail Settings:__
> `[header=]` - [String](arguments#string)
> Text to prepend to the message body
> (A single line of text)
> `[-g sendFromGuildAccount]` - [boolean](arguments#boolean)
> Send mail from the guild's registered API key
> `[-a apiKey]` - [String](arguments#string)
> Use this API key to send mails
> (A single line of text)
> `[-b hideDefaultBlurb]` - [boolean](arguments#boolean)
> Hide the default email blurb in the message
> `[-d dm]` - [boolean](arguments#boolean)
> Send messages as direct Discord DMs to recipients

`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /mail web_login
Mail bot web login codes to all guild members, or the nations specified

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-r reset_sessions]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)
- [IsAlliance](permissions#isalliance)
- [HasApi](permissions#hasapi)

---

## /me
`This command is public`

Get info about your own nation

**Arguments:**

`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## /menu button add
Add a labelled button to the custom discord menu set in the guild
Leave the command empty to enter the command in the next step

**Arguments:**

`<menu>` - [AppMenu](arguments#appmenu)
The name of a custom app menu
`<label>` - [String\[MenuLabel\]](arguments#stringmenulabel)
A button label for a custom menu
`[command]` - [String](arguments#string)
A single line of text
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /menu button remove
Remove a button from the custom discord menu set in the guild

**Arguments:**

`<menu>` - [AppMenu](arguments#appmenu)
The name of a custom app menu
`<label>` - [String\[MenuLabel\]](arguments#stringmenulabel)
A button label for a custom menu

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /menu button rename
Rename a button in the custom discord menu set in the guild

**Arguments:**

`<menu>` - [AppMenu](arguments#appmenu)
The name of a custom app menu
`<label>` - [String\[MenuLabel\]](arguments#stringmenulabel)
A button label for a custom menu
`<new_label>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /menu button swap
Swap the positions of two buttons in the custom discord menu set in the guild
Leave the second button empty to prompt for the second button (via pressing it)

**Arguments:**

`<menu>` - [AppMenu](arguments#appmenu)
The name of a custom app menu
`<label1>` - [String\[MenuLabel\]](arguments#stringmenulabel)
A button label for a custom menu
`[label2]` - [String\[MenuLabel\]](arguments#stringmenulabel)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /menu cancel
`This command is public`

Cancel the current menu state and return to displaying the menu description and buttons

**Arguments:**

`<menu>` - [AppMenu](arguments#appmenu)
The name of a custom app menu

---

## /menu context
`This command is public`

Set and display the temporary menu context for yourself
This determines the buttons and their actions, for editing the menu, such as removing, renaming or swapping buttons

**Arguments:**

`<menu>` - [AppMenu](arguments#appmenu)
The name of a custom app menu
`<state>` - [MenuState](arguments#menustate)
The context state of a custom app menu

---

## /menu create
Create a new custom discord menu set in the guild

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<description>` - [String](arguments#string)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /menu delete
Delete a custom discord menu set in the guild, with confirmation

**Arguments:**

`<menu>` - [AppMenu](arguments#appmenu)
The name of a custom app menu
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /menu description
Set the description for a custom discord menu set in the guild

**Arguments:**

`<menu>` - [AppMenu](arguments#appmenu)
The name of a custom app menu
`<description>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /menu edit
Display the custom discord menu edit options for the guild

**Arguments:**

`<menu>` - [AppMenu](arguments#appmenu)
The name of a custom app menu

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /menu info
`This command is public`

Display the information for a custom discord menu set in the guild

**Arguments:**

`<menu>` - [AppMenu](arguments#appmenu)
The name of a custom app menu

---

## /menu list
`This command is public`

List all custom discord menus set in the guild

`This command has no arguments`


---

## /menu open
`This command is public`

Open a custom saved menu for the discord guild

**Arguments:**

`<menu>` - [AppMenu](arguments#appmenu)
The name of a custom app menu

---

## /menu title
Rename a custom discord menu set in the guild

**Arguments:**

`<menu>` - [AppMenu](arguments#appmenu)
The name of a custom app menu
`<name>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /modal create
`This command is public`

Create a discord modal for a bot command
This will make a popup prompting for the command arguments you specify and submit any defaults you provide
Note: This is intended to be used in conjuction with the card command

**Arguments:**

`<command>` - [ICommand](arguments#icommand)
A discord slash command reference for the bot
`<arguments>` - [String](arguments#string)
A comma separated list of the command arguments to prompt for
(A single line of text)
`[defaults]` - [String](arguments#string)
The default arguments and values you want to submit to the command
Example: `myarg1:myvalue1 myarg2:myvalue2`
(A single line of text)

---

## /nation TurnTimer
`This command is public`

Check how many turns are left in the city/project timer

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /nation beigeTurns
`This command is public`

Return number of turns a nation has left of beige color bloc

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /nation canIBeige
List your wars you are allowed to beige
As set by this guild's configured beige policy: `ALLOWED_BEIGE_REASONS`

**Arguments:**

`[nation]` - [DBNation](arguments#dbnation)
The nation which is beiging
Defaults to your own nation
(nation id, name or url)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /nation departures
`This command is public`

List the alliance rank changes of a nation or alliance members

**Arguments:**

`<nationOrAlliance>` - [NationOrAlliance](arguments#nationoralliance)
A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id
`[time]` - [Long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[filter]` - [NationList](arguments#nationlist)
Only include these nations
(A comma separated list of nations, alliances and filters)
`[-a ignoreInactives]` - [boolean](arguments#boolean)
Ignore inactive nations (7 days)
`[-v ignoreVM]` - [boolean](arguments#boolean)
Ignore nations in vacation mode
`[-m ignoreMembers]` - [boolean](arguments#boolean)
Ignore nations currently a member of an alliance
`[-i listIds]` - [boolean](arguments#boolean)
Attach a list of all nation ids found
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

---

## /nation history gray_streak
Get the inactivity streak of a set of nations over a specified timeframe

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<daysInactive>` - [int](arguments#int)
A whole number
`<timeframe>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /nation history vm
Get the VM history of a set of nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /nation list bans
`This command is public`

View the list of bans for a nation id

**Arguments:**

`<nationId>` - [int](arguments#int)
A whole number

---

## /nation list inactive
`This command is public`

Get the top inactive players

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[days=7]` - [Integer](arguments#integer)
Required days inactive
(A whole number)
`[-a includeApplicants]` - [boolean](arguments#boolean)
`[-v includeVacationMode]` - [boolean](arguments#boolean)
`[-p page]` - [Integer](arguments#integer)
A whole number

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

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /nation list rebuy
`This command is public`

Estimate a nation's rebuy time based on unit purchase history

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /nation loot
`This command is public`

Get nation or bank loot history
Shows how much you will receive if you defeat a nation

**Arguments:**

`<nationOrAlliance>` - [NationOrAlliance](arguments#nationoralliance)
A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id
`[nationScore]` - [Double](arguments#double)
Score of the defeated nation
i.e. For determining bank loot percent
(A decimal number)
`[-p pirate]` - [boolean](arguments#boolean)
Loot with pirate war policy
Else: Uses your war policy

---

## /nation reroll
`This command is public`

Check if a nation is a reroll and print their reroll date

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /nation revenue
`This command is public`

Get the revenue of nations or alliances
Equilibrium taxrate is where the value of raws consumed matches the value taxed

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-t includeUntaxable]` - [boolean](arguments#boolean)
Include the revenue of nations unable to be taxed
`[-b excludeNationBonus]` - [boolean](arguments#boolean)
Exclude the new nation bonus
`[-r rad_index]` - [Double](arguments#double)
A decimal number
`[-w forceAtWar]` - [boolean](arguments#boolean)
`[-p forceAtPeace]` - [boolean](arguments#boolean)
`[-c includeWarCosts]` - [Long\[Timediff\]](arguments#longtimediff)
The amount of time to use to add average DAILY war cost
This includes raid profit
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## /nation revenueSheet
Get a sheet of nations and their revenue (compared to optimal city builds)

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-i include_untaxable]` - [boolean](arguments#boolean)
`[-t snapshotTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /nation score
`This command is public`

Calculate the score of various things. Each argument is option, and can go in any order

**Arguments:**

`[nation]` - [DBNation](arguments#dbnation)
nation id, name or url
__Nation Details:__
> `[-c cities]` - [Integer](arguments#integer)
> Number of cities
> (A whole number)
__Military Units:__
> `[-b soldiers]` - [Integer](arguments#integer)
> Number of soldiers
> (A whole number)
> `[-f tanks]` - [Integer](arguments#integer)
> Number of tanks
> (A whole number)
> `[-h aircraft]` - [Integer](arguments#integer)
> Number of aircraft
> (A whole number)
> `[-d ships]` - [Integer](arguments#integer)
> Number of ships
> (A whole number)
> `[-m missiles]` - [Integer](arguments#integer)
> Number of missiles
> (A whole number)
> `[-n nukes]` - [Integer](arguments#integer)
> Number of nukes
> (A whole number)
> `[-p projects]` - [Integer](arguments#integer)
> Number of projects
> (A whole number)
__Infrastructure Details:__
> `[-a avg_infra]` - [Integer](arguments#integer)
> Average infrastructure per city
> (A whole number)
> `[-i infraTotal]` - [Integer](arguments#integer)
> Total infrastructure
> (A whole number)
__MMR / Research:__
> `[-mmr builtMMR]` - [MMRDouble](arguments#mmrdouble)
> Unit MMR value
> (4 decimal numbers representing barracks, factory, hangar, drydock)
> `[-r research]` - [Map&lt;Research,Integer&gt;](arguments#mapresearchinteger)
> Military research levels
> (A comma separated list of research and their amounts)

---

## /nation set rank
Set the in-game position of a player in the alliance.

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`<position>` - [DBAlliancePosition](arguments#dballianceposition)
An in-game position
When there is overlap from multiple alliances registered to the guild, the alliance id must be specified
In the form: `<alliance>:<position>` such as `1234:Member`
`[-f force]` - [boolean](arguments#boolean)
`[-d doNotUpdateDiscord]` - [boolean](arguments#boolean)
Do NOT add/remove the corresponding locutus role

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /nation set taxbracket
List or set your tax bracket.
Notes:
- Internal tax rate affects what portion of taxes are not included in `/deposits check` (typically used when 100/100 taxes)
- Set the alliance internal tax rate with: `/settings key:TAX_BASE` (retroactive)
- This command is not retroactive and overrides the alliance internal taxrate

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[bracket]` - [TaxBracket](arguments#taxbracket)
A tax id or url
`[internalTaxRate]` - [TaxRate](arguments#taxrate)
A tax rate in the form of `money/rss`

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /nation set taxinternal
Set nation's internal taxrate
See also: `/nation set taxbracket` and `/settings key:TAX_BASE`

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<taxRate>` - [TaxRate](arguments#taxrate)
A tax rate in the form of `money/rss`

**Permission:**
- [Role(ECON)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /nation set taxinternalAuto
Bulk set nation internal taxrates as configured in the guild setting: `REQUIRED_INTERNAL_TAXRATE`

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The nations to set internal taxrates for
If not specified, all nations in the alliance will be used
(A comma separated list of nations, alliances and filters)
`[-p ping]` - [boolean](arguments#boolean)
Ping users if their rates are modified

**Permission:**
- [IsAlliance](permissions#isalliance)
- [Role(ECON_STAFF)](permissions#role)

---

## /nation slots
`This command is public`

Check how many projects slots a nation has

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /nation spies
`This command is public`

Calculate spies for a nation.
Nation argument can be nation name, id, link, or discord tag
If `spies-used` is provided, it will cap the odds at using that number of spies
`safety` defaults to what has the best net. Options: quick, normal, covert

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`[spiesUsed=60]` - [int](arguments#int)
Show odds for this spy count
(A whole number)
`[requiredSafety]` - [Safety](arguments#safety)
Show odds for at least this safety level
(Spy safety level)

---

## /nation stockpile
View the resources in a nation or alliance

**Arguments:**

`<nationOrAlliance>` - [NationOrAlliance](arguments#nationoralliance)
A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /nation wars
`This command is public`

Show war info for a nation

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /newsletter auto
Setup a reminder to send a newsletter at an interval

**Arguments:**

`<newsletter>` - [Newsletter](arguments#newsletter)
`<interval>` - [long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date
`[pingRole]` - [Role](arguments#role)
A discord role name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)
- [IsGuild(672217848311054346/672217848311054346)](permissions#isguild)

---

## /newsletter channel add
Add a channel to a newsletter

**Arguments:**

`<newsletter>` - [Newsletter](arguments#newsletter)
`<channel>` - [TextChannel](arguments#textchannel)
A discord guild channel name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)
- [IsGuild(672217848311054346/672217848311054346)](permissions#isguild)

---

## /newsletter channel remove
Remove a channel from a newsletter

**Arguments:**

`<newsletter>` - [Newsletter](arguments#newsletter)
`<channel>` - [TextChannel](arguments#textchannel)
A discord guild channel name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)
- [IsGuild(672217848311054346/672217848311054346)](permissions#isguild)

---

## /newsletter create
Create a new newsletter with a name
After creating, you need to add channels to the newsletter, and subscribe users

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)
- [IsGuild(672217848311054346/672217848311054346)](permissions#isguild)

---

## /newsletter delete
Delete a newsletter

**Arguments:**

`<newsletter>` - [Newsletter](arguments#newsletter)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)
- [IsGuild(672217848311054346/672217848311054346)](permissions#isguild)

---

## /newsletter info
View information about a newsletter

**Arguments:**

`<newsletter>` - [Newsletter](arguments#newsletter)
`[-u listNations]` - [boolean](arguments#boolean)

**Permission:**
- [IsGuild(672217848311054346/672217848311054346)](permissions#isguild)

---

## /newsletter list
List all newsletters

`This command has no arguments`


**Permission:**
- [IsGuild(672217848311054346/672217848311054346)](permissions#isguild)

---

## /newsletter send
Compile and send a newsletter to the subscribed nations
If no time period is specified, the newsletter will be compiled from the messages since the last compilation
If there is no previous compilation, the newsletter creation date will be used

**Arguments:**

`<newsletter>` - [Newsletter](arguments#newsletter)
`[sendSince]` - [Long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date
`[-d document]` - [GoogleDoc](arguments#googledoc)
A google document id or url
`[-e endDate]` - [Long](arguments#long)
A whole number

**Permission:**
- [Role(INTERNAL_AFFAIRS/MAIL)](permissions#role)
- [IsGuild(672217848311054346/672217848311054346)](permissions#isguild)

---

## /newsletter subscribe
Subscribe yourself or a set of nations to a newsletter

**Arguments:**

`<newsletter>` - [Newsletter](arguments#newsletter)
`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

**Permission:**
- [IsGuild(672217848311054346/672217848311054346)](permissions#isguild)

---

## /newsletter unsubscribe
Unsubscribe yourself or a set of nations from a newsletter

**Arguments:**

`[newsletter]` - [Newsletter](arguments#newsletter)
`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

**Permission:**
- [IsGuild(672217848311054346/672217848311054346)](permissions#isguild)

---

## /offshore accountSheet
Compare the stockpile in the offshore alliance in-game bank to the total account balances of all offshoring alliances/guilds

**Arguments:**

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(ECON)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /offshore add
Set the bot managed offshore for this guild
The alliance must use a guild with locutus settings `ALLIANCE_ID` and `API_KEY` set, and the coalitions `offshore` and `offshoring` set to include the offshore alliance

**Arguments:**

`<offshoreAlliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url
`[-n newAccount]` - [boolean](arguments#boolean)
`[-i importAccount]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /offshore find for_coalition
`This command is public`

Find potential offshores used by an alliance
Returns a ranking list of possible offshores by their transfer value with an alliance

**Arguments:**

`<alliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url
`[cutoffMs]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-c transfer_count]` - [boolean](arguments#boolean)
Display the transfer count instead of value

---

## /offshore find for_enemies
`This command is public`

Return potential offshores for a list of enemy alliances
If allies are specified, only offshores that are not allied with any of the allies will be returned

**Arguments:**

`<cutoff>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<enemiesList>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`[alliesList]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)

---

## /offshore list all
`This command is public`

List all possible offshore alliances in the game

`This command has no arguments`


---

## /offshore list prolific
`This command is public`

List potential offshore alliances by the value of their bank transfers to nations over a period of time

**Arguments:**

`<days>` - [int](arguments#int)
A whole number
`[-f upload_file]` - [boolean](arguments#boolean)

---

## /offshore markAsOffshore
`This command is public`

Mark an alliance as the offshore of another
This is solely for informational purposes such as when displaying an alliance's info or militarization

**Arguments:**

`<offshore>` - [DBAlliance](arguments#dballiance)
An alliance name id or url
`<parent>` - [DBAlliance](arguments#dballiance)

---

## /offshore unlockTransfers
Unlock transfers for an alliance or guild using this guild as an offshore
Accounts are automatically locked if there is an error accessing the api, a game captcha, or if an admin of the account is banned in-game
Only locks from game bans persist across restarts

**Arguments:**

`[nationOrAllianceOrGuild]` - [NationOrAllianceOrGuild](arguments#nationorallianceorguild)
A nation or alliance name, url or id, or a guild id
`[-a unlockAll]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /project cost
Shows the cost of a project

**Arguments:**

`<projects>` - [Set&lt;Project&gt;](arguments#setproject)
A comma separated list of nation projects
`[technologicalAdvancement=false]` - [boolean](arguments#boolean)
`[governmentSupportAgency=false]` - [boolean](arguments#boolean)
`[domesticAffairs=false]` - [boolean](arguments#boolean)
`[-n nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-p ignoreProjectSlots]` - [boolean](arguments#boolean)
`[-r ignoreRequirements]` - [boolean](arguments#boolean)
`[-c ignoreProjectCity]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /project roi
`This command is public`

Calculate the ROI of various projects for your set of cities and infra

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`<days>` - [int](arguments#int)
A whole number
`[-p projects]` - [Set&lt;Project&gt;](arguments#setproject)
A comma separated list of nation projects
`[-c continent]` - [Continent](arguments#continent)
Continent name
`[-r rad_index]` - [Double](arguments#double)
A decimal number
`[-m mmr]` - [MMRInt](arguments#mmrint)
4 whole numbers representing barracks,factory,hangar,drydock
`[-i infra]` - [Integer](arguments#integer)
`[-l land]` - [Integer](arguments#integer)

---

## /register
`This command is public`

Register your discord user with your Politics And War nation.

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /report add
`This command is public`

Report a nation or user's game behavior to the bot for things such as fraud
Note: Submitting spam or maliciously false reports may result in being locked out of reporting commands

**Arguments:**

`<type>` - [ReportType](arguments#reporttype)
`<message>` - [String\[TextArea\]](arguments#stringtextarea)
Description of report
(A single line of text)
`[nation]` - [DBNation](arguments#dbnation)
Nation to report
(nation id, name or url)
`[discord_user_id]` - [Long](arguments#long)
Discord user to report
(A whole number)
`[-i imageEvidenceUrl]` - [String](arguments#string)
Image evidence of report
(A single line of text)
`[-p forum_post]` - [String](arguments#string)
Link to relevant forum post
(A single line of text)
`[-m news_post]` - [String](arguments#string)
Link to relevant news post
(A single line of text)
`[-u updateReport]` - [Report](arguments#report)
`[-f force]` - [boolean](arguments#boolean)

---

## /report analyze
`This command is public`

Show an analysis of a nation's risk factors including: Reports, loans, discord & game bans, money trades and proximity with blacklisted nations, multi info, user account age, inactivity predictors

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /report comment add
`This command is public`

Add a short comment to a report

**Arguments:**

`<report>` - [Report](arguments#report)
`<comment>` - [String](arguments#string)
A single line of text
`[-f force]` - [boolean](arguments#boolean)

---

## /report comment delete
`This command is public`

Remove a comment on a report

**Arguments:**

`<report>` - [Report\[ReportPerms\]](arguments#reportreportperms)
`[nationCommenting]` - [DBNation](arguments#dbnation)
nation id, name or url
`[-f force]` - [boolean](arguments#boolean)

---

## /report loan add
Add a loan for a nation or alliance

**Arguments:**

`<receiver>` - [NationOrAlliance](arguments#nationoralliance)
A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id
`[status]` - [Status](arguments#status)
The status of a nation's loan
`[-o overwriteLoan]` - [DBLoan\[GuildLoan\]](arguments#dbloanguildloan)
`[-p principal]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts
`[-r remaining]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
`[-c amountPaid]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
`[-d dueDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-a allianceLending]` - [DBAlliance](arguments#dballiance)
An alliance name id or url
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /report loan purge
Delete all loan information

**Arguments:**

`[guildOrAllianceId]` - [Long](arguments#long)
Purge all loans created by this guild or alliance id
(A whole number)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /report loan remove
Delete a loan for a nation or alliance
Note: To delete all loans use the loan purge command

**Arguments:**

`<loan>` - [DBLoan\[GuildLoan\]](arguments#dbloanguildloan)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /report loan sheet
Generate a google sheet of all loan information banks and alliances have submitted
If no nations are provided, only the loans for this server are returned
If no loan status is provided, all loans are returned

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-l loanStatus]` - [Set&lt;Status&gt;](arguments#setstatus)
A comma separated list of the status of a nation's loan

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /report loan update
Update a loan for a nation or alliance
If no other arguments are provided, only the last updated date will be set

**Arguments:**

`<loan>` - [DBLoan\[GuildLoan\]](arguments#dbloanguildloan)
`[-p principal]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts
`[-r remaining]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
`[-c amountPaid]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
`[-d dueDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /report loan update_all
Mark all active loans by this guild as up to date
It is useful for loan reporting to remain accurate

**Arguments:**

`[loanStatus]` - [Set&lt;Status&gt;](arguments#setstatus)
A comma separated list of the status of a nation's loan
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /report loan upload
Import loan report data from a google sheet
Expects the columns: Receiver, Principal, Remaining, Status, Due Date, Loan Date, Paid, Interest
This is not affect member balances and is solely for sharing information with the public

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[defaultStatus]` - [Status](arguments#status)
The status of a nation's loan
`[-o overwriteLoans]` - [boolean](arguments#boolean)
`[-m overwriteSameNation]` - [boolean](arguments#boolean)
`[-a addLoans]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /report remove
`This command is public`

Remove a report of a nation or user

**Arguments:**

`<report>` - [Report\[ReportPerms\]](arguments#reportreportperms)
`[-f force]` - [boolean](arguments#boolean)

---

## /report search
`This command is public`

List all reports about or submitted by a nation or user

**Arguments:**

`[-n nationIdReported]` - [Integer](arguments#integer)
A whole number
`[-d userIdReported]` - [Long](arguments#long)
`[-i reportingNation]` - [Integer](arguments#integer)
`[-u reportingUser]` - [Long](arguments#long)

---

## /report sheet generate
Generate a sheet of all the community reports for players

**Arguments:**

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /report show
`This command is public`

View a report and its comments

**Arguments:**

`<report>` - [Report](arguments#report)

---

## /research cost
`This command is public`

Get the cost of a research upgrade

**Arguments:**

`<end_level>` - [Map&lt;Research,Integer&gt;](arguments#mapresearchinteger)
A comma separated list of research and their amounts
`[start_level]` - [Map&lt;Research,Integer&gt;](arguments#mapresearchinteger)
`[military_doctrine]` - [Boolean](arguments#boolean)

---

## /research sheet
Get the research sheet

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /research table
`This command is public`

Generate a sheet of the max research level buyable for each city cost

**Arguments:**

`<research>` - [Set&lt;Research&gt;](arguments#setresearch)
A comma separated list of military research
`[percent_of_city_cost=100]` - [Double](arguments#double)
A decimal number
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-g gov_support_agency]` - [boolean](arguments#boolean)
`[-b domestic_affairs]` - [boolean](arguments#boolean)
`[-d military_doctrine]` - [boolean](arguments#boolean)

---

## /research view_nation
`This command is public`

Show the research a nation has

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /role addRoleToAllMembers
Add a discord role to all users in a server

**Arguments:**

`<role>` - [Role](arguments#role)
A discord role name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role autoassign
Add or remove the configured auto roles to all users in this discord guild

**Arguments:**

`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any, alliance)](permissions#role)

---

## /role autorole
`This command is public`

Give the configured bot auto roles to a user on discord

**Arguments:**

`<member>` - [Member](arguments#member)
A discord user mention, or if a nation name, id or url if they are registered
`[-f force]` - [boolean](arguments#boolean)

---

## /role clearAllianceRoles
Clear the bot managed alliance roles on discord
UNUSED: `Alliance name roles which have no members`
ALLIANCE: `All alliance name roles`
DELETED_ALLIANCES: `Alliance name roles with no valid in-game alliance`
INACTIVE_ALLIANCES: `Alliance name roles with no active members`
NOT_ALLOW_LISTED: `Alliance name roles not in the allow list (defined by settings:`AUTOROLE_ALLIANCES,AUTOROLE_TOP_X` and coalition:`MASKEDALLIANCES``
NON_MEMBERS: `Users who are not in the alliance in-game`
NON_ALLIES: `Users who are not in the alliance, or the `allies` / `offshore` coalition in-game`


**Arguments:**

`<type>` - [ClearRolesEnum](arguments#clearrolesenum)
What role types do you want to remove
(Types of users to clear roles of)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role clearNicks
Clear all nicknames on discord

**Arguments:**

`[undo]` - [Boolean](arguments#boolean)
Undo the last recent use of this command

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role hasRole
Lists the shared servers where a user has a role.

**Arguments:**

`<user>` - [User](arguments#user)
A discord user mention, or if a nation name, id or url if they are registered
`<role>` - [Roles](arguments#roles)
A discord role name, mention or id

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /role mask
Add or remove a role from a set of members on discord

**Arguments:**

`<members>` - [Set&lt;Member&gt;](arguments#setmember)
A comma separated list of discord user mentions, or if a nation name, id or url if they are registered
`<role>` - [Role](arguments#role)
A discord role name or mention
`<value>` - [boolean](arguments#boolean)
`[-r toggleMaskFromOthers]` - [boolean](arguments#boolean)
If the role should be added or removed from all other members
If `value` is true, the role will be removed, else added

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role mask_sheet
Add or remove a role from a set of members on discord based on a spreadsheet
By default only roles will be added, specify `removeRoles` to remove roles from users not assigned the role in the sheet
Specify `listMissing` to list nations that are not assigned a role in the sheet
Columns:
- `nation`, `leader`, `user`, `member` (at least one)
- `role`, `role1`, `roleN` (multiple, or use comma separated values in one cell)

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-u removeRoles]` - [Set&lt;Role&gt;](arguments#setrole)
Remove these roles from users not assigned the role in the sheet
(A comma separated list of discord role names or mentions)
`[-ra removeAll]` - [boolean](arguments#boolean)
Remove all roles mentioned in the sheet
`[-ln listMissing]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
List nations that are not assigned a role in the sheet
(A comma separated list of nations, alliances and filters)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role optOut
`This command is public`

Opt out of war room relays and ia channel logging

**Arguments:**

`[optOut=true]` - [boolean](arguments#boolean)

---

## /role removeAssignableRole
Remove a role from adding/removing specified roles
(having manage roles perm on discord overrides this)

**Arguments:**

`<requireRole>` - [Role](arguments#role)
A discord role name or mention
`<assignableRoles>` - [Set&lt;Role&gt;](arguments#setrole)
A comma separated list of discord role names or mentions

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role setAlias
Set the discord roles the bot uses for command permissions

**Arguments:**

`[locutusRole]` - [Roles](arguments#roles)
A discord role name, mention or id
`[discordRole]` - [Role](arguments#role)
A discord role name or mention
`[alliance]` - [DBAlliance](arguments#dballiance)
If the role mapping is only for a specific alliance (WIP)
(An alliance name id or url)
`[-r removeRole]` - [boolean](arguments#boolean)
Remove the existing mapping instead of setting it

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role unregister
Remove a discord role the bot uses for command permissions

**Arguments:**

`<locutusRole>` - [Roles](arguments#roles)
A discord role name, mention or id
`[alliance]` - [DBAlliance](arguments#dballiance)
Only remove a role mapping for this alliance
(An alliance name id or url)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /selection_alias add alliance
Add an alias for a selection of alliances

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add attacktype
Add an alias for a selection of attack types

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<attack_types>` - [Set&lt;AttackType&gt;](arguments#setattacktype)
A comma separated list of attack types

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add audittype
Add an alias for a selection of Audit Types

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<audit_types>` - [Set&lt;AuditType&gt;](arguments#setaudittype)
A comma separated list of audit types

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add ban
Add an alias for a selection of bans

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<bans>` - [Set&lt;DBBan&gt;](arguments#setdbban)
A game ban

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add bounty
Add an alias for a selection of bounties

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<bounties>` - [Set&lt;DBBounty&gt;](arguments#setdbbounty)
A bounty

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add building
Add an alias for a selection of Buildings

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<Buildings>` - [Set&lt;Building&gt;](arguments#setbuilding)
A comma separated list of building types

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add city
Add an alias for a selection of cities

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<cities>` - [Set&lt;DBCity&gt;](arguments#setdbcity)
A city

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add continent
Add an alias for a selection of continents

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<continents>` - [Set&lt;Continent&gt;](arguments#setcontinent)
A comma separated list of continents, or `*`

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add guild
Add an alias for a selection of guilds

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<guilds>` - [Set&lt;GuildDB&gt;](arguments#setguilddb)
A discord guild

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add guildsetting
Add an alias for a selection of guild settings

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<settings>` - [Set&lt;GuildSetting&gt;](arguments#setguildsetting)
A bot setting in a guild

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add iattack
Add an alias for a selection of attacks

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<attacks>` - [Set&lt;IAttack&gt;](arguments#setiattack)
An attack in a war

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add militaryunit
Add an alias for a selection of Military Units

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<military_units>` - [Set&lt;MilitaryUnit&gt;](arguments#setmilitaryunit)
A comma separated list of military units

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add nation
Add an alias for a selection of Nations

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add nationcolor
Add an alias for a selection of Nation Colors

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<colors>` - [Set&lt;NationColor&gt;](arguments#setnationcolor)
A nation color

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add nationlist
Add an alias for a selection of nationlists

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<nationlists>` - [Set&lt;NationList&gt;](arguments#setnationlist)
One or more groups of nations

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add nationoralliance
Add an alias for a selection of NationOrAlliances

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<nationoralliances>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add project
Add an alias for a selection of Projects

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<projects>` - [Set&lt;Project&gt;](arguments#setproject)
A comma separated list of nation projects

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add resourcetype
Add an alias for a selection of resources

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<resources>` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
A comma separated list of resource types

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add taxbracket
Add an alias for a selection of tax brackets

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<taxbrackets>` - [Set&lt;TaxBracket&gt;](arguments#settaxbracket)
A tax bracket

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add taxdeposit
Add an alias for a selection of tax records

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<taxes>` - [Set&lt;TaxDeposit&gt;](arguments#settaxdeposit)
A tax record

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add treasure
Add an alias for a selection of Treasures

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<treasures>` - [Set&lt;DBTreasure&gt;](arguments#setdbtreasure)
A treasure

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add treaty
Add an alias for a selection of treaties

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<treaties>` - [Set&lt;Treaty&gt;](arguments#settreaty)
A treaty between two alliances

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add treatytype
Add an alias for a selection of Treaty Types

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<treaty_types>` - [Set&lt;TreatyType&gt;](arguments#settreatytype)
A treaty type

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add user
Add an alias for a selection of users

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<users>` - [Set&lt;UserWrapper&gt;](arguments#setuserwrapper)
A discord user

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add war
Add an alias for a selection of wars

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<wars>` - [Set&lt;DBWar&gt;](arguments#setdbwar)
A war

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias list
`This command is public`

List selection aliases for this guild

**Arguments:**

`[type]` - [Class\[PlaceholderType\]](arguments#classplaceholdertype)
An entity type for a placeholder
Used for sheets or formatted messages

---

## /selection_alias remove
View a custom sheet

**Arguments:**

`<selection>` - [SelectionAlias](arguments#selectionalias)
A selection alias name that has been created in this guild
Used to reference a list of nations or other entities that can be used in commands and sheets
If the command supports it, you can specify a new selection alias inline e.g. `nation:*,#cities>10`

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias rename
Rename a selection alias

**Arguments:**

`<sheet>` - [SelectionAlias](arguments#selectionalias)
A selection alias name that has been created in this guild
Used to reference a list of nations or other entities that can be used in commands and sheets
If the command supports it, you can specify a new selection alias inline e.g. `nation:*,#cities>10`
`<name>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /self add
`This command is public`

Add discord role to a user
See: `/self list`

**Arguments:**

`<member>` - [Member](arguments#member)
A discord user mention, or if a nation name, id or url if they are registered
`<addRole>` - [Role](arguments#role)
A discord role name or mention

---

## /self create
Allow a role to add/remove roles from users

**Arguments:**

`<requireRole>` - [Role](arguments#role)
Require this role in order to use the specified self roles
(A discord role name or mention)
`<assignableRoles>` - [Set&lt;Role&gt;](arguments#setrole)
A comma separated list of discord role names or mentions

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /self list
`This command is public`

List the self roles that you can assign yourself via the bot

`This command has no arguments`


---

## /self remove
Remove a role to a user
See: `/self list`

**Arguments:**

`<member>` - [Member](arguments#member)
A discord user mention, or if a nation name, id or url if they are registered
`<addRole>` - [Role](arguments#role)
A discord role name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/INTERNAL_AFFAIRS/ECON_STAFF/ECON/MILCOM/MILCOM_NO_PINGS/FOREIGN_AFFAIRS/FOREIGN_AFFAIRS_STAFF, any)](permissions#role)

---

## /settings delete
Delete an alliance or guild setting

**Arguments:**

`<key>` - [GuildSetting](arguments#guildsetting)
Bot guild settings

**Permission:**
- [Role(ADMIN/INTERNAL_AFFAIRS/ECON/MILCOM/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /settings info
Configure any alliance or guild settings

**Arguments:**

`[key]` - [GuildSetting](arguments#guildsetting)
The setting to change or view
(Bot guild settings)
`[value]` - [String\[TextArea\]](arguments#stringtextarea)
The value to set the setting to
(A single line of text)
`[-a listAll]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN/INTERNAL_AFFAIRS/ECON/MILCOM/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /settings sheets
View set or delete alliance or guild google sheets

`This command has no arguments`


**Permission:**
- [Role(ADMIN/INTERNAL_AFFAIRS/ECON/MILCOM/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /settings_artificial_intelligence ENABLE_GITHUB_COPILOT
Enable GitHub Copilot for generating AI text responses
See: <https://github.com/features/copilot>
This is an alternative to an open ai key

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_artificial_intelligence GPT_USAGE_LIMITS
gpt user and guild usage limits, by turn and day
Used to limit costs incurred from excessive usageUsage is only tracked per session, and is reset each time the bot restarts

**Arguments:**

`<userTurnLimit>` - [int](arguments#int)
A whole number
`<userDayLimit>` - [int](arguments#int)
`<guildTurnLimit>` - [int](arguments#int)
`<guildDayLimit>` - [int](arguments#int)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_artificial_intelligence register_openai_key
OpenAI API key
Used for chat responses and completion
Get a key from: <https://platform.openai.com/account/api-keys>

**Arguments:**

`<apiKey>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit DISABLED_MEMBER_AUDITS
A comma separated list of audit types to ignore:
{ GRAY,HIGH_INFRA,UNPROFITABLE_FARMS,UNEVEN_INFRA,WIND_POWER,WAR_TYPE_NOT_RAID,WAR_POLICY,INACTIVE,WRONG_COLOR }

**Arguments:**

`<audits>` - [Set&lt;AutoAuditType&gt;](arguments#setautoaudittype)
A comma separated list of auto audit types

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit MAIL_DEMOTED_MEMBERS
If demoted applicants should be sent an ingame mail with instructions on how to re-join the discord

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit MEMBER_AUDIT_ALERTS
The #channel to ping members about audits

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit MEMBER_LEAVE_ALERT_CHANNEL
The channel to receive alerts when a member leaves

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit MEMBER_REBUY_INFRA_ALERT
The channel to receive alerts when a member buys infra

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit REQUIRED_MMR
Set the required MMR based on nation criteria
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
Accepts a list of filters to the required MMR.
In the form:
```
#cities<10:505X
#cities>=10:0250
```
Use `*` as the filter to match all nations.

**Arguments:**

`<mmrMap>` - [Map&lt;NationFilter,MMRMatcher&gt;](arguments#mapnationfiltermmrmatcher)
A map of nation filters to MMR
Use X for any military building
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit WARCHEST_PER_CITY
Amount of warchest to recommend per city in form `{steel=1234,aluminum=5678,gasoline=69,munitions=420}`

**Arguments:**

`<amount>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit addRequiredMMR
Set the required MMR based on nation criteria
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
Accepts a list of filters to the required MMR.
In the form:
```
#cities<10:505X
#cities>=10:0250
```
Use `*` as the filter to match all nations.

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)
`<mmr>` - [MMRMatcher](arguments#mmrmatcher)
An string matching for a nation's military buildings (MMR)
In the form `505X` where `X` is any military building

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access ADD_RSS_CONVERSION_RATE
Set the rate (as a percent of market value) each resource converts to cash
Conversion rates can be set for different nations or roles. Use `*` to apply to everyone
- note: If a discord role is set for RESOURCE_CONVERSION, they will still need that role
In the form: `*:{FOOD=75, COAL=90, OIL=90, URANIUM=90, LEAD=90, IRON=90, BAUXITE=90, GASOLINE=80, MUNITIONS=80, STEEL=80, ALUMINUM=80}`
See: <https://github.com/xdnw/locutus/wiki/Nation_placeholders>
A value of 75 = 75%
Set to 0 to disable conversion for that resource
If no value is set for a resource it will default to 100% of weekly market average
**It is recommended to set both a default `*` and a specific value for each resource**

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)
`<prices>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access ALLOW_NEGATIVE_RESOURCES
If members can withdraw resources they don't have, so long as the total value of their balance is positive.
This is done virtually in `/deposits check`Resources are converted using market average
Use `#cash` as the note when depositing or transferring funds to convert to #cash

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access ALLOW_UNVERIFIED_BANKING
Allow unregistered nations to withdraw via a web banking portal

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access BANKER_WITHDRAW_LIMIT
The daily withdraw limit (from the offshore) of non admins

**Arguments:**

`<amount>` - [long](arguments#long)
A whole number

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access BANKER_WITHDRAW_LIMIT_INTERVAL
The time period the withdraw limit applies to (defaults to 1 day)

**Arguments:**

`<timediff>` - [Long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access DEFAULT_OFFSHORE_ACCOUNT
The default account to offshore into via `/offshore send`

**Arguments:**

`<natOrAA>` - [GuildOrAlliance](arguments#guildoralliance)
A guild or alliance name, url or id. Prefix with `AA:` or `guild:` to avoid ambiguity if there exists both by the same name or id

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access FORCE_RSS_CONVERSION
If set, upon depositing, all allowed resources will be converted to cash at the rates set, regardless of #cash being present as a note
This is performed when deposits are checked, and only to new deposits
Requires resource conversion to be enabled for the nation
If no RESOURCE_CONVERSION role is set, then this applies to everyone
See also:`/deposits convert`

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access GRANT_LIMIT_DELAY
The timeframe the GRANT_TEMPLATE_LIMITS is for, which restricts max funds that a user can grant using templates over this timeframe.

**Arguments:**

`<timediff>` - [Long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access MEMBER_CAN_ESCROW
Whether members can use `/escrow withdraw` to withdraw their escrowed funds

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access MEMBER_CAN_OFFSHORE
Whether members can use `/offshore send` (true/false)

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access MEMBER_CAN_WITHDRAW
Whether members can use `/transfer resources` or !grant` to access their own funds (true/false)

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access MEMBER_CAN_WITHDRAW_WARTIME
Whether members can withdraw during wartime (true/false)

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access NON_AA_MEMBERS_CAN_BANK
Whether nations which are a member of the alliance in-game but lack the discord roles can access member withdrawals (if enabled)

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access OFFSHORE_KEEP_AMOUNT
Amount of warchest to retain in the alliance bank when running `/offshore send`

**Arguments:**

`<amount>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access PUBLIC_OFFSHORING
Public offshores allow other alliances to see and register to use this alliance as an offshore without approval

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access RESOURCE_CONVERSION
If members can convert resources to cash.
This is done virtually in `/deposits check`Resources are converted using market average
Use `#cash` as the note when depositing or transferring funds

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access ROUTE_ALLIANCE_BANK
If true, all transfers from the offshore will send via the alliance bank

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access WITHDRAW_IGNORES_EXPIRE
Whether members's withdraw limit ignores their expiring/decaying grants (true/false)

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access addGrantTemplateLimit
The global grant template send limits for each role, limiting how much each granter can send per interval.
This applies in addition to any limits set in the individual template.
The ECON role overrides grant template limits. See: `/role setalias`
The highest value for each resource will be usedFormat: `role_id:resource1,resource2,resource3`

**Arguments:**

`<role>` - [Role](arguments#role)
A discord role name or mention
`<marketValue>` - [Double](arguments#double)
A decimal number

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access addResourceChannel
Set the resource withdrawal channel to the current channel
Do not specify an alliance to set the default withdraw channel

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[alliance]` - [DBAlliance](arguments#dballiance)
An alliance name id or url

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access removeResourceChannel
The #channel for users to request resources in.
For multiple alliances, use the form:
```
#defaultChannel
alliance1:#channel
```


**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_access toggleGrants
The id of the member you want to add to the blacklist

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

**Permission:**
- [Role(ECON)](permissions#role)

---

## /settings_bank_info ADDBALANCE_ALERT_CHANNEL
The #channel to receive alerts when there is a large tranfer in the game or a nation VMs with resources

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info DEPOSIT_ALERT_CHANNEL
The #channel to receive alerts when a nation makes a deposit (this will no longer reliably alert)

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info DISPLAY_CONDENSED_DEPOSITS
Display deposits in a condensed format

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info DISPLAY_ITEMIZED_DEPOSITS
Whether members's deposits are displayed by default with a breakdown of each category (true/false)

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info GRANT_REQUEST_CHANNEL
The #channel for users to request grants in. No additional functionality is added, you can setup a ticket bot or an embed there

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info GRANT_REQUEST_DECAY
A #decay duration to apply to grant requests approved via the grant request channel

**Arguments:**

`<expire>` - [long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info GRANT_REQUEST_EXPIRE
An #expire duration to apply to grant requests approved via the grant request channel

**Arguments:**

`<expire>` - [long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info GRANT_REQUEST_NOTE
The default note to apply to approved grant requests, such as `#ignore`

**Arguments:**

`<bank_note>` - [DepositTypeInfo](arguments#deposittypeinfo)
A DepositType optionally with a value and a city tag
See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info GRANT_REQUEST_TAX_ACCOUNT
Use the tax account of the nation requesting a grant for grants requested via the grant request channel

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info LARGE_TRANSFERS_CHANNEL
The #channel to receive alerts e.g. for custom `!BankAlerts`

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info WITHDRAW_ALERT_CHANNEL
The #channel to receive alerts when a nation requests a transfer

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_beige_alerts BEIGE_ALERT_CHANNEL
The #channel to receive alerts when a raid target leaves beige.
`/role setalias locutusrole: BEIGE_ALERT` must also be set and have members in range

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_beige_alerts BEIGE_VIOLATION_MAIL
Whether to send a mail to the nation when a beige violation occurs
Default: False

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_beige_alerts ENEMY_ALERT_CHANNEL
The #channel to receive alerts when an enemy nation leaves beige
Requirements for receiving alerts:
- Must have the `BEIGE_ALERT` or `ENEMY_ALERT_OFFLINE` role
- Be in range (score)
- active in the past 24h- Have a free offensive war slot
- Have at least 70% of the target's military
- Are online, away, or DND on discord, or have the `ENEMY_ALERT_OFFLINE` role

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /settings_beige_alerts ENEMY_ALERT_CHANNEL_MODE
The mode for the enemy alert channel to determine what alerts are posted and who is pinged
Options:
- PING_USERS_IN_RANGE
- PING_ROLE_IN_RANGE
- PING_ROLE_ALL

**Arguments:**

`<mode>` - [EnemyAlertChannelMode](arguments#enemyalertchannelmode)
An alert mode for the ENEMY_ALERT_CHANNEL when enemies leave beige

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_beige_alerts ENEMY_ALERT_FILTER
A filter for enemies to alert on when they leave beige
Defaults to `#active_m<7200` (active in the past 5 days)

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_beige_alerts ENEMY_BEIGED_ALERT
The #channel to receive alerts when an enemy gets beiged

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_beige_alerts ENEMY_BEIGED_ALERT_VIOLATIONS
The #channel to receive alerts when an enemy gets beiged (without reason)

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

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

Also set: `/coalition create` with ENEMIES: `Enemies`

**Arguments:**

`<range>` - [CityRanges](arguments#cityranges)
A range of city counts (inclusive)
`<reasons>` - [Set&lt;BeigeReason&gt;](arguments#setbeigereason)
A comma separated list of beige reasons for defeating an enemy in war

**Permission:**
- [Role(ADMIN)](permissions#role)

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

Also set: `/coalition create` with ENEMIES: `Enemies`

**Arguments:**

`<range>` - [CityRanges](arguments#cityranges)
A range of city counts (inclusive)

**Permission:**
- [Role(ADMIN)](permissions#role)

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

Also set: `/coalition create` with ENEMIES: `Enemies`

**Arguments:**

`<reasons>` - [Map&lt;CityRanges,Set&lt;BeigeReason&gt;&gt;](arguments#mapcityrangessetbeigereason)
A map of city ranges to a list of beige reasons for defeating an enemy in war
Priority is first to last (so put defaults at the bottom)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bounty BOUNTY_ALERT_CHANNEL
The channel to receive alerts when a bounty is placed

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bounty TREASURE_ALERT_CHANNEL
The channel to receive alerts when a treasure moves to another nation or is about to reset

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_default DELEGATE_SERVER
The guild to delegate unset settings to

**Arguments:**

`<guild>` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_default HIDE_LEGACY_NOTICE
If the notice about legacy message commands is hidden in the server

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_default registerAlliance
Your alliance id

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_default registerApiKey
API key found at the bottom of: <https://politicsandwar.com/account/>
Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)
Needed for alliance functions and information access, such as calculating resource dispersal, sending mail
![Api Key Example](https://github.com/xdnw/locutus/blob/master/src/main/resources/img/api_key.png?raw=true)

**Arguments:**

`<apiKeys>` - [List&lt;String&gt;\[TextArea\]](arguments#liststringtextarea)
Multiple words or text separated by spaces
Use quotes for multi-word arguments

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_default unregisterAlliance
Your alliance id

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_foreign_affairs ALLIANCE_CREATE_ALERTS
The #channel to receive alerts for alliance creation

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_foreign_affairs DO_NOT_RAID_TOP_X
The number of top alliances to include in the Do Not Raid (DNR) list
Members are not permitted to declare on members of these alliances or their direct allies
Results in the DNR will be excluded from commands, and will alert Foreign Affairs if violated
Defaults to `0`

**Arguments:**

`<topAllianceScore>` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_foreign_affairs EMBASSY_CATEGORY
The name or id of the CATEGORY you would like embassy channels created in (for `/embassy`)

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_foreign_affairs FA_SERVER
The guild to defer coalitions to

**Arguments:**

`<guild>` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_foreign_affairs TREATY_ALERTS
The #channel to receive alerts for treaty changes

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_interview ARCHIVE_CATEGORY
The name or id of the CATEGORY you would like `/channel close current` to move channels to

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_interview INTERVIEW_CATEGORY
The name or id of the CATEGORY you would like to use for new interviews

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_interview INTERVIEW_INFO_SPAM
The channel to receive info spam about expired interview channels

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_interview INTERVIEW_PENDING_ALERTS
The channel to receive alerts when a member requests an interview

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts AA_GROUND_TOP_X
Only do alliance ground unit alerts for the top X alliances (by active member score)

**Arguments:**

`<topX>` - [int](arguments#int)
A whole number

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts AA_GROUND_UNIT_ALERTS
The channel to send alerts when alliance ground units increase by more than 2.5%
See also setting `AA_GROUND_TOP_X` and coalition: `GROUND_ALERTS` and role alias: `GROUND_MILITARIZE_ALERT`

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts ACTIVITY_ALERTS
The #channel to receive alerts for activity (e.g. pre blitz)

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts ALLIANCE_EXODUS_TOP_X
The rank threshold to post exodus alerts for

**Arguments:**

`<rank>` - [int](arguments#int)
A whole number

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts BAN_ALERT_CHANNEL
The channel to receive alerts when any nation in the game is banned)

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts DELETION_ALERT_CHANNEL
The channel to receive alerts when any nation in the game deletes

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts ESCALATION_ALERTS
The #channel to receive alerts for war escalation alerts in orbis

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts ORBIS_ALLIANCE_EXODUS_ALERTS
The #channel to receive alerts when multiple 5+ members leave an alliance
See also: `/settings_orbis_alerts alliance_exodus_top_x`

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts ORBIS_LEADER_CHANGE_ALERT
The #channel to receive alerts when a nation is promoted to leader in an alliance (top 80)

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts ORBIS_OFFICER_LEAVE_ALERTS
The #channel to receive alerts when officers leave an alliance  (top 50)

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts ORBIS_OFFICER_MMR_CHANGE_ALERTS
The #channel to receive alerts when gov members increase MMR (top 80)

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts REPORT_ALERT_CHANNEL
The channel to receive alerts when any nation or user is reported to the bot
See `/report add`

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts REROLL_ALERT_CHANNEL
The #channel to receive alerts for nation rerolls

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts VM_ALERT_CHANNEL
The #channel to receive alerts when a nation goes into VM

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_recruit MAIL_NEW_APPLICANTS
If new applicants are sent an ingame mail with instructions on how to join the discord

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_recruit MAIL_NEW_APPLICANTS_TEXT
The message to send to new applicants via in-game mail.
Supports nation placeholders, see: <https://github.com/xdnw/locutus/wiki/nation_placeholders>

**Arguments:**

`<message>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_recruit RECRUIT_MESSAGE_CONTENT
The recruit message body
Must also set `/settings_recruit recruit_message_output`
Note: Provide a discord attachment url with `.txt` extension for the value to set a message longer than 2000 characters
Note: In-game uses a sanitized subset of HTML for formatting

**Arguments:**

`<message>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_recruit RECRUIT_MESSAGE_DELAY
The amount of time to delay recruitment messages by

**Arguments:**

`<timediff>` - [Long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_recruit RECRUIT_MESSAGE_OUTPUT
The #channel to receive recruitment message output

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_recruit RECRUIT_MESSAGE_SUBJECT
The recruit message subject
Must also set `/settings_recruit recruit_message_content`

**Arguments:**

`<value>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_recruit add_timed_message
Add a timed message to be sent to new members after a delay
- CREATION
 - When a nation is created
 - Messages will not send to nations that are inactive, or created before the message was created
- MEMBER_DEPARTURE
 - When an applicant or member (but not officer) leaves an alliance
 - Messages will not send if another message has been sent recently, if the nation is inactive, or it was created recently
- GRAVEYARD_ACTIVE
 - When a nation not part of a functioning alliance becomes active
 - Nations must be inactive for at least the time specified to be sent the custom messageMessages will not send if another message has been sent recently

Note: If multiple messages qualify, only the last one will be sent. This task runs every 5 minutes

**Arguments:**

`<timeDelay>` - [long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date
`<subject>` - [String](arguments#string)
A single line of text
`<message>` - [String](arguments#string)
`[-t trigger=CREATION]` - [MessageTrigger](arguments#messagetrigger)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_recruit remove_timed_message
Remove a timed message with a specific time-delay for a trigger

**Arguments:**

`<trigger>` - [MessageTrigger](arguments#messagetrigger)
The type of message to remove
The default type is `CREATION`
`<timeDelay>` - [long\[Timediff\]](arguments#longtimediff)
The time delay of the message to remove
(A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_reward REWARD_MENTOR
The reward (resources) for mentoring a nation in the form `{food=1,money=3.2}`

**Arguments:**

`<amount>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_reward REWARD_REFERRAL
The reward (resources) for referring a nation in the form `{food=1,money=3.2}`

**Arguments:**

`<amount>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role ASSIGNABLE_ROLES
Map roles that can be assigned (or removed). See `/self create` `/role removeassignablerole` `/self add` `/self remove`

**Arguments:**

`<value>` - [Map&lt;Role,Set&lt;Role&gt;&gt;](arguments#maprolesetrole)
A map of a discord role to a set of roles (comma separated)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTONICK
Options: { FALSE,LEADER,NATION,DISCORD,NICKNAME }
See also: `/role clearnicks`

**Arguments:**

`<mode>` - [AutoNickOption](arguments#autonickoption)
Mode for automatically giving discord nicknames

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTOROLE_ALLIANCES
Options: { FALSE,ALL,ALLIES }
See also:
- `/coalition create coalitionname: MASKEDALLIANCES`
- `/role clearallianceroles`
- `/settings_role autorole_alliance_rank`
- `/settings_role autorole_member_apps`
- `/settings_role autorole_top_x`

**Arguments:**

`<mode>` - [AutoRoleOption](arguments#autoroleoption)
Mode for automatically giving discord roles

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTOROLE_ALLIANCE_RANK
The ingame rank required to get an alliance role.
Default: member
Options: { LEADER,HEIR,OFFICER,MEMBER,APPLICANT,REMOVE,BAN,UNBAN,INVITE,UNINVITE }

**Arguments:**

`<allianceRank>` - [Rank](arguments#rank)
One of the default in-game position levels

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTOROLE_ALLY_GOV
Whether to give gov/member roles to allies (this is intended for coalition servers), `true` or `false`

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTOROLE_ALLY_ROLES
List of roles to autorole from ally servers
(this is intended for coalition servers to give gov roles to allies)

**Arguments:**

`<roles>` - [Set&lt;Roles&gt;](arguments#setroles)
A comma separated list of bot Roles

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTOROLE_MEMBER_APPS
Whether member and applicant roles are automatically added or removed.
Note: Set `WAR_ALERT_FOR_OFFSHORES` to false to not give member roles to offshore nations
Cannot be used in conjuction with `AUTOROLE_ALLY_GOV`

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTOROLE_TOP_X
The number of top alliances to provide roles for, defaults to `0`
Alliances added to `MASKEDALLIANCES: `Additional alliances to mask with `/role autoassign` (if alliance masking is enabled)`` are still included outside this range

**Arguments:**

`<topScoreRank>` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role CONDITIONAL_ROLES
Auto assign roles based on conditions
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
Accepts a list of filters to a role.
In the form:
```
#cities<10:@someRole
#cities>=10:@otherRole
```
Use `*` as the filter to match all nations.
Only alliance members can be given roles
Use `/role autoassign` to auto assign

**Arguments:**

`<roleMap>` - [Map&lt;NationFilter,Role&gt;](arguments#mapnationfilterrole)
Auto assign roles based on conditions
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
Accepts a list of filters to a role.
In the form:
```
#cities<10:@someRole
#cities>=10:@otherRole
```
Use `*` as the filter to match all nations.
Only alliance members can be given role

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role addAssignableRole
Map roles that can be assigned (or removed). See `/self create` `/role removeassignablerole` `/self add` `/self remove`

**Arguments:**

`<role>` - [Role](arguments#role)
A discord role name or mention
`<roles>` - [Set&lt;Role&gt;](arguments#setrole)
A comma separated list of discord role names or mentions

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role addConditionalRole
Auto assign roles based on conditions
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
Accepts a list of filters to a role.
In the form:
```
#cities<10:@someRole
#cities>=10:@otherRole
```
Use `*` as the filter to match all nations.
Only alliance members can be given roles
Use `/role autoassign` to auto assign

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)
`<role>` - [Role](arguments#role)
A discord role name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_sheet list
List the sheet keys in use

`This command has no arguments`


**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_sheet set
Set the url used for a sheet key

**Arguments:**

`<key>` - [SheetKey](arguments#sheetkey)
The name of a premade sheet
Premade sheet commands assign a google sheet to a key, so subsequent commands use the same sheet
`<sheetId>` - [String](arguments#string)
A single line of text
`[tab]` - [String](arguments#string)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_tax ALLOWED_TAX_BRACKETS
The tax bracket ids allowed to be set by members, if enabled 

**Arguments:**

`<brackets>` - [Set&lt;TaxBracket&gt;](arguments#settaxbracket)
A tax bracket

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_tax MEMBER_CAN_SET_BRACKET
Whether members can use `/nation set taxbracket`

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_tax REQUIRED_INTERNAL_TAXRATE
This setting maps nation filters to internal tax rate for bulk automation.
To list nations current rates: `/tax listbracketauto`
To bulk move nations: `/nation set taxinternalauto`
Tax rate is in the form: `money/rss`
In the form: 
```
#cities<10:100/100
#cities>=10:25/25
```
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

**Arguments:**

`<value>` - [Map&lt;NationFilter,TaxRate&gt;](arguments#mapnationfiltertaxrate)
A map of nation filters to tax rates
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_tax REQUIRED_TAX_BRACKET
This setting maps nation filters to tax bracket for bulk automation.
To list nations current rates: `/tax listbracketauto`
To bulk move nations: `/nation set taxbracketauto`
In the form: 
```
#cities<10:1234
#cities>=10:2345
```
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

**Arguments:**

`<brackets>` - [Map&lt;NationFilter,Integer&gt;](arguments#mapnationfilterinteger)
A map of nation filters to tax ids
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_tax TAX_BASE
The internal tax amount ($/rss) in the format e.g. `25/25` to be excluded in deposits.
Defaults to `100/100` (i.e. no taxes are included in depos).
Setting is retroactive. See also: `/nation set taxinternal`

**Arguments:**

`<taxRate>` - [TaxRate](arguments#taxrate)
A tax rate in the form of `money/rss`

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_tax addRequiredBracket
This setting maps nation filters to tax bracket for bulk automation.
To list nations current rates: `/tax listbracketauto`
To bulk move nations: `/nation set taxbracketauto`
In the form: 
```
#cities<10:1234
#cities>=10:2345
```
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)
`<bracket>` - [TaxBracket](arguments#taxbracket)
A tax id or url

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_tax addRequiredInternalTaxrate
This setting maps nation filters to internal tax rate for bulk automation.
To list nations current rates: `/tax listbracketauto`
To bulk move nations: `/nation set taxinternalauto`
Tax rate is in the form: `money/rss`
In the form: 
```
#cities<10:100/100
#cities>=10:25/25
```
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)
`<bracket>` - [TaxRate](arguments#taxrate)
A tax rate in the form of `money/rss`

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_trade TRADE_ALERT_CHANNEL
The #channel to receive alerts for trades

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts BLOCKADED_ALERTS
The #channel to receive alerts for blockades

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts DEFENSE_WAR_CHANNEL
The #channel to receive alerts for defensive wars
Members and `MILCOM` are pinged for defensive wars
To set the `MILCOM` role, see: `/role setalias locutusrole: MILCOM discordrole: `

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts ENEMY_MMR_CHANGE_ALERTS
The #channel to receive alerts when a member in `enemies` coalitions changes MMR

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts ESPIONAGE_ALERT_CHANNEL
The channel to get alerts when a member has their units spied successfully

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts HIDE_APPLICANT_WARS
Whether to hide war alerts for applicants

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts LOST_WAR_CHANNEL
The #channel to post wars when our side loses a war

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts MENTION_MILCOM_COUNTERS
If the MILCOM role is pinged for defensive wars that are counters

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts MENTION_MILCOM_FILTER
A nation filter to apply to limit what wars milcom gets pinged for. 

**Arguments:**

`<value>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts OFFENSIVE_WAR_CHANNEL
The #channel to receive alerts for offensive wars
Members and `FOREIGN_AFFAIRS` role are pinged for Do Not Raid (DNR) violations
To set the `FOREIGN_AFFAIRS` role, see: `/role setalias locutusrole: FOREIGN_AFFAIRS discordrole: `
Wars against inactive nones do not create alerts

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts SHOW_ALLY_DEFENSIVE_WARS
Whether to show defensive war alerts for allies (true/false)

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts SHOW_ALLY_OFFENSIVE_WARS
Whether to show offensive war alerts for allies (true/false)

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts UNBLOCKADED_ALERTS
The #channel to receive alerts for unblockades

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts UNBLOCKADE_REQUESTS
The #channel to receive alerts for unblockade requests

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts WAR_ALERT_FOR_OFFSHORES
Whether to do war alerts for offshore alliances

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts WAR_PEACE_ALERTS
The #channel to receive alerts for changes to any war peace offers

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts WAR_ROOM_FILTER
A an additional filter to limit which nations are allowed for a war room.
War rooms are only created and maintained when attacker and defender match this filter


**Arguments:**

`<value>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts WON_WAR_CHANNEL
The #channel to post wars when our side wins a war (only includes actives)

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_room ENABLE_WAR_ROOMS
If war rooms should be enabled (i.e. auto generate a channel for wars against active nations)
Note: Defensive war channels must be enabled to have auto war room creation

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_room WAR_ROOM_LOG
The #channel to post creation and deletion of war rooms in

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_room WAR_SERVER
The guild to defer war rooms to

**Arguments:**

`<guild>` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /sheet_custom add_tab
Add a tab to a custom sheet
Tabs are named and are comprised of a selection alias (rows) and a sheet template (columns)
You must create a selection alias and sheet template first
Sheets must be generated/updated with the update command

**Arguments:**

`<sheet>` - [CustomSheet](arguments#customsheet)
A custom sheet name that has been created in this guild
Custom sheets have named tabs comprised of template-selection pairs
`<tabName>` - [String](arguments#string)
A single line of text
`<select>` - [SelectionAlias](arguments#selectionalias)
A selection alias name that has been created in this guild
Used to reference a list of nations or other entities that can be used in commands and sheets
If the command supports it, you can specify a new selection alias inline e.g. `nation:*,#cities>10`
`<columns>` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_custom auto
Generate or update a spreadsheet from a url
Each tab must be a valid selection, prefixed by the type e.g. `nation:*`
The first row must have placeholders in each column, such as `{nation}` `{cities}` `{score}`

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-s saveSheet]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/INTERNAL_AFFAIRS/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_custom auto_tab
`This command is public`

Update a spreadsheet's tab from a url
The tab specified by the URL (`#guid`) must be named a valid selection, prefixed by the type e.g. `nation:*`
The first row must have placeholders in each column, such as `{nation}` `{cities}` `{score}`

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-s saveSheet]` - [boolean](arguments#boolean)

---

## /sheet_custom from_file
`This command is public`

Reads a CSV file from a discord message attachment and updates the provided Google Sheet
The sheet must be in a valid TSV or CSV format, with the header row as the first row
Specify the index of the attachment if there are multiple attachments

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-i index]` - [Integer](arguments#integer)
A whole number

---

## /sheet_custom import_json
Import a JSON object with columns into a spreadsheet
The JSON must be in the format:
{
    "tab1": ["{column1}", "{column2}"],
    "tab2": ["{column3}", "{column4}"]
}
The keys will be the tab names, and the values will be the column names

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`<json>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/INTERNAL_AFFAIRS/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_custom list
List custom sheets for this guild

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_custom remove_tab
Unregister a tab from a custom sheet
The tab wont be deleted from the google sheet, but it will no longer be updated. You may manually delete it from the google sheet

**Arguments:**

`<sheet>` - [CustomSheet](arguments#customsheet)
A custom sheet name that has been created in this guild
Custom sheets have named tabs comprised of template-selection pairs
`<tabName>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_custom update
Update the tabs in a custom sheet and return the url
A sheet update may produce errors if a selection is no longer valid
Tabs in the google sheet which aren't registered will be ignored

**Arguments:**

`<sheet>` - [CustomSheet](arguments#customsheet)
A custom sheet name that has been created in this guild
Custom sheets have named tabs comprised of template-selection pairs

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_custom view
Get the google sheet url and view the tabs for a custom sheet, and their respective selection alias (rows) and sheet template (columns)

**Arguments:**

`<sheet>` - [CustomSheet](arguments#customsheet)
A custom sheet name that has been created in this guild
Custom sheets have named tabs comprised of template-selection pairs

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add alliance
Add columns to a Alliance sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
<https://github.com/xdnw/locutus/wiki/alliance_placeholders>
`[b]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[c]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[d]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[e]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[f]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[g]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[h]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[i]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[j]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[k]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[l]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[m]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[n]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[o]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[p]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[q]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[r]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[s]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[t]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[u]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[v]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[w]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)
`[x]` - [TypedFunction&lt;DBAlliance,String&gt;](arguments#typedfunctiondballiancestring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add attacktype
Add columns to a AttackType sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
A war attack type
`[b]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[c]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[d]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[e]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[f]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[g]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[h]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[i]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[j]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[k]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[l]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[m]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[n]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[o]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[p]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[q]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[r]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[s]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[t]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[u]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[v]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[w]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)
`[x]` - [TypedFunction&lt;AttackType,String&gt;](arguments#typedfunctionattacktypestring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add audittype
Add columns to a Audit Type sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
A bot audit type for a nation
`[b]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[c]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[d]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[e]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[f]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[g]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[h]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[i]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[j]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[k]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[l]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[m]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[n]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[o]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[p]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[q]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[r]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[s]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[t]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[u]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[v]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[w]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)
`[x]` - [TypedFunction&lt;AuditType,String&gt;](arguments#typedfunctionaudittypestring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add ban
Add columns to a Ban sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
A game ban
`[b]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[c]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[d]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[e]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[f]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[g]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[h]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[i]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[j]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[k]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[l]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[m]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[n]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[o]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[p]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[q]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[r]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[s]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[t]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[u]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[v]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[w]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)
`[x]` - [TypedFunction&lt;DBBan,String&gt;](arguments#typedfunctiondbbanstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add bounty
Add columns to a bounty sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
A bounty
`[b]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[c]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[d]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[e]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[f]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[g]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[h]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[i]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[j]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[k]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[l]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[m]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[n]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[o]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[p]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[q]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[r]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[s]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[t]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[u]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[v]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[w]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)
`[x]` - [TypedFunction&lt;DBBounty,String&gt;](arguments#typedfunctiondbbountystring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add building
Add columns to a Building sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
A city building type
`[b]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[c]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[d]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[e]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[f]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[g]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[h]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[i]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[j]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[k]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[l]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[m]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[n]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[o]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[p]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[q]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[r]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[s]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[t]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[u]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[v]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[w]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)
`[x]` - [TypedFunction&lt;Building,String&gt;](arguments#typedfunctionbuildingstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add city
Add columns to a City sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
A city
`[b]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[c]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[d]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[e]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[f]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[g]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[h]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[i]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[j]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[k]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[l]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[m]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[n]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[o]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[p]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[q]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[r]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[s]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[t]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[u]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[v]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[w]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)
`[x]` - [TypedFunction&lt;DBCity,String&gt;](arguments#typedfunctiondbcitystring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add continent
Add columns to a Continent sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
One of the game continents
`[b]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[c]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[d]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[e]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[f]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[g]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[h]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[i]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[j]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[k]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[l]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[m]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[n]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[o]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[p]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[q]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[r]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[s]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[t]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[u]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[v]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[w]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)
`[x]` - [TypedFunction&lt;Continent,String&gt;](arguments#typedfunctioncontinentstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add guild
Add columns to a Guild sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
A discord guild
`[b]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[c]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[d]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[e]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[f]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[g]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[h]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[i]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[j]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[k]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[l]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[m]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[n]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[o]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[p]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[q]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[r]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[s]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[t]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[u]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[v]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[w]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)
`[x]` - [TypedFunction&lt;GuildDB,String&gt;](arguments#typedfunctionguilddbstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add guildsetting
Add columns to a Guild Setting sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
A bot setting in a guild
`[b]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[c]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[d]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[e]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[f]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[g]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[h]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[i]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[j]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[k]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[l]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[m]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[n]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[o]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[p]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[q]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[r]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[s]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[t]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[u]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[v]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[w]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)
`[x]` - [TypedFunction&lt;GuildSetting,String&gt;](arguments#typedfunctionguildsettingstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add iattack
Add columns to an Attack sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
An attack in a war
`[b]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[c]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[d]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[e]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[f]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[g]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[h]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[i]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[j]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[k]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[l]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[m]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[n]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[o]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[p]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[q]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[r]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[s]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[t]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[u]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[v]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[w]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)
`[x]` - [TypedFunction&lt;IAttack,String&gt;](arguments#typedfunctioniattackstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add militaryunit
Add columns to a Military Unit sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
A military unit type
`[b]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[c]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[d]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[e]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[f]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[g]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[h]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[i]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[j]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[k]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[l]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[m]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[n]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[o]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[p]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[q]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[r]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[s]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[t]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[u]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[v]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[w]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)
`[x]` - [TypedFunction&lt;MilitaryUnit,String&gt;](arguments#typedfunctionmilitaryunitstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add nation
Add columns to a Nation sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`/help find_nation_placeholder`
`[b]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[c]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[d]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[e]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[f]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[g]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[h]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[i]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[j]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[k]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[l]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[m]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[n]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[o]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[p]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[q]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[r]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[s]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[t]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[u]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[v]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[w]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)
`[x]` - [TypedFunction&lt;DBNation,String&gt;](arguments#typedfunctiondbnationstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add nationcolor
Add columns to a Nation Color sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
A nation color
`[b]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[c]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[d]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[e]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[f]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[g]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[h]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[i]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[j]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[k]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[l]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[m]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[n]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[o]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[p]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[q]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[r]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[s]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[t]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[u]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[v]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[w]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)
`[x]` - [TypedFunction&lt;NationColor,String&gt;](arguments#typedfunctionnationcolorstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add nationlist
Add columns to a NationList sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
One or more groups of nations
`[b]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[c]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[d]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[e]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[f]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[g]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[h]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[i]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[j]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[k]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[l]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[m]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[n]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[o]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[p]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[q]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[r]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[s]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[t]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[u]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[v]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[w]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)
`[x]` - [TypedFunction&lt;NationList,String&gt;](arguments#typedfunctionnationliststring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add nationoralliance
Add columns to a NationOrAlliance sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
A nation or alliance
`[b]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[c]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[d]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[e]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[f]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[g]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[h]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[i]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[j]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[k]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[l]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[m]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[n]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[o]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[p]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[q]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[r]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[s]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[t]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[u]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[v]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[w]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)
`[x]` - [TypedFunction&lt;NationOrAlliance,String&gt;](arguments#typedfunctionnationoralliancestring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add project
Add columns to a Project sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
A project
`[b]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[c]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[d]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[e]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[f]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[g]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[h]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[i]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[j]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[k]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[l]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[m]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[n]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[o]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[p]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[q]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[r]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[s]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[t]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[u]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[v]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[w]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)
`[x]` - [TypedFunction&lt;Project,String&gt;](arguments#typedfunctionprojectstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add resourcetype
Add columns to a Resource sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
A game resource
`[b]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[c]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[d]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[e]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[f]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[g]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[h]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[i]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[j]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[k]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[l]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[m]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[n]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[o]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[p]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[q]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[r]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[s]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[t]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[u]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[v]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[w]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)
`[x]` - [TypedFunction&lt;ResourceType,String&gt;](arguments#typedfunctionresourcetypestring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add taxbracket
Add columns to a TaxBracket sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
A tax bracket
`[b]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[c]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[d]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[e]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[f]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[g]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[h]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[i]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[j]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[k]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[l]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[m]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[n]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[o]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[p]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[q]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[r]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[s]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[t]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[u]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[v]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[w]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)
`[x]` - [TypedFunction&lt;TaxBracket,String&gt;](arguments#typedfunctiontaxbracketstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add taxdeposit
Add columns to a Bank TaxDeposit sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
A tax record
`[b]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[c]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[d]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[e]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[f]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[g]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[h]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[i]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[j]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[k]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[l]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[m]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[n]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[o]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[p]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[q]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[r]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[s]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[t]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[u]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[v]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[w]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)
`[x]` - [TypedFunction&lt;TaxDeposit,String&gt;](arguments#typedfunctiontaxdepositstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add treasure
Add columns to a treasure sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
A treasure
`[b]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[c]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[d]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[e]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[f]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[g]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[h]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[i]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[j]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[k]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[l]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[m]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[n]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[o]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[p]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[q]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[r]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[s]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[t]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[u]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[v]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[w]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)
`[x]` - [TypedFunction&lt;DBTreasure,String&gt;](arguments#typedfunctiondbtreasurestring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add treaty
Add columns to a Treaty sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
A treaty between two alliances
`[b]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[c]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[d]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[e]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[f]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[g]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[h]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[i]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[j]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[k]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[l]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[m]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[n]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[o]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[p]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[q]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[r]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[s]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[t]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[u]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[v]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[w]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)
`[x]` - [TypedFunction&lt;Treaty,String&gt;](arguments#typedfunctiontreatystring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add treatytype
Add columns to a TreatyType sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
A treaty type
`[b]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[c]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[d]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[e]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[f]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[g]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[h]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[i]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[j]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[k]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[l]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[m]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[n]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[o]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[p]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[q]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[r]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[s]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[t]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[u]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[v]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[w]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)
`[x]` - [TypedFunction&lt;TreatyType,String&gt;](arguments#typedfunctiontreatytypestring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add user
Add columns to a User sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
A discord user
`[b]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[c]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[d]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[e]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[f]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[g]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[h]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[i]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[j]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[k]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[l]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[m]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[n]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[o]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[p]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[q]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[r]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[s]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[t]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[u]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[v]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[w]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)
`[x]` - [TypedFunction&lt;UserWrapper,String&gt;](arguments#typedfunctionuserwrapperstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add war
Add columns to a War sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
A war
`[b]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[c]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[d]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[e]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[f]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[g]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[h]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[i]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[j]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[k]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[l]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[m]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[n]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[o]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[p]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[q]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[r]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[s]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[t]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[u]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[v]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[w]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)
`[x]` - [TypedFunction&lt;DBWar,String&gt;](arguments#typedfunctiondbwarstring)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template list
List sheet templates for this guild

**Arguments:**

`[type]` - [Class\[PlaceholderType\]](arguments#classplaceholdertype)
An entity type for a placeholder
Used for sheets or formatted messages

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template remove
Delete a sheet template

**Arguments:**

`<sheet>` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template remove_column
Remove columns in a sheet template

**Arguments:**

`<sheet>` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`<columns>` - [List&lt;Integer&gt;](arguments#listinteger)
A list of whole numbers (comma separated)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template rename
Rename a sheet template

**Arguments:**

`<sheet>` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`<name>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template view
View a sheet template

**Arguments:**

`<sheet>` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheets_econ IngameNationTransfersByReceiver
Get a sheet of ingame transfers for nations, filtered by the receiver

**Arguments:**

`<receivers>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances
__Optional: Specify timeframe:__
> `[startTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
> Only list transfers after this time
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
> `[endTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
> Only list transfers before this time
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_econ IngameNationTransfersBySender
Get a sheet of ingame transfers for nations, filtered by the sender

**Arguments:**

`<senders>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances
`[timeframe=%epoch%]` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_econ ProjectSheet
Sheet of projects each nation has

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-t snapshotTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_econ getIngameNationTransfers
Get a sheet of in-game transfers for nations

**Arguments:**

`<senders>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances
`<receivers>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`[start_time=%epoch%]` - [long\[Timestamp\]](arguments#longtimestamp)
Only transfers after timeframe
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-e end_time]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_econ getIngameTransactions
Get a sheet of transfers

**Arguments:**

`[sender]` - [NationOrAlliance](arguments#nationoralliance)
A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id
`[receiver]` - [NationOrAlliance](arguments#nationoralliance)
`[banker]` - [NationOrAlliance](arguments#nationoralliance)
`[timeframe=%epoch%]` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_econ getNationsInternalTransfers
Get a sheet of internal transfers for nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
__Optional: Specify timeframe:__
> `[startTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
> Only list transfers after this time
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
> `[endTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
> Only list transfers before this time
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(ECON)](permissions#role)

---

## /sheets_econ projectCostCsv
`This command is public`

Generate csv file of project costs

`This command has no arguments`


---

## /sheets_econ stockpileSheet
List all nations in the alliance and their in-game resource stockpile

**Arguments:**

__Optional: Specify Nations:__
> `[nationFilter]` - [NationList](arguments#nationlist)
> Only include stockpiles from these nations
> (A comma separated list of nations, alliances and filters)
__Display Options:__
> `[-n normalize]` - [boolean](arguments#boolean)
> Divide stockpiles by city count
> `[-e onlyShowExcess]` - [boolean](arguments#boolean)
> Only show the resources well above warchest and city operation requirements

`[-f forceUpdate]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON_STAFF/ECON/INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF/MILCOM, any)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /sheets_econ taxRevenue
Generate a google sheet of tax revenue for a list of nations

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-f forceUpdate]` - [boolean](arguments#boolean)
`[-u includeUntaxable]` - [boolean](arguments#boolean)
Include the potential revenue of untaxable nations
Assumes 100/100)

**Permission:**
- [Role(ECON_STAFF/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /sheets_ia ActivitySheet
Generate a sheet of nation login activity from a nation id over a timeframe
The columns are the 7 days of the week and then turns of the day (12)
Days represent the % of that day a nation logs in (UTC)
Numbers represent the % of that turn a nation logs in

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[startTime=2w]` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-e endTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_ia ActivitySheetFromId
Generate a sheet of nation login activity from a nation id over a timeframe
The columns are the 7 days of the week and then turns of the day (12)
Note: use the other activity sheet need info of a deleted nation
Days represent the % of that day a nation logs in (UTC)
Numbers represent the % of that turn a nation logs in

**Arguments:**

`<nationId>` - [int](arguments#int)
A whole number
`[startTime=2w]` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-e endTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_ia AllianceSheet
Create a sheet of alliances with customized columns
See <https://github.com/xdnw/locutus/wiki/nation_placeholders> for a list of placeholders

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The nations to include in each alliance
(A comma separated list of nations, alliances and filters)
`<columns>` - [List&lt;String&gt;\[TextArea\]](arguments#liststringtextarea)
The columns to use in the sheet
(Multiple words or text separated by spaces
Use quotes for multi-word arguments)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_ia NationSheet
A sheet of nations stats with customizable columns
See <https://github.com/xdnw/locutus/wiki/nation_placeholders> for a list of placeholders

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<columns>` - [List&lt;String&gt;\[TextArea\]](arguments#liststringtextarea)
A space separated list of columns to use in the sheet
Can include NationAttribute as placeholders in columns
All NationAttribute placeholders must be surrounded by {} e.g. {nation}
(Multiple words or text separated by spaces
Use quotes for multi-word arguments)
`[-t snapshotTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-e updateSpies]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_ia activity_date
Generate a sheet of nation login activity from a nation id over a timeframe
The sheet columns are the dates with the values being either 1 or 0 for logging in or not

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<start_time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`<end_time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-t by_turn]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_ia daychange
Generate a sheet of nations and their day change
Nations not in an alliance registered to this guild can only show the public day change estimate based on unit purchases

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_ia declares_date
Generate a sheet of per nation war declare activity over a timeframe
The columns represent the time unit (either turns or days) when wars are declared for each nation

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<off>` - [boolean](arguments#boolean)
`<def>` - [boolean](arguments#boolean)
`<start_time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`<end_time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-d split_off_def]` - [boolean](arguments#boolean)
`[-t by_turn]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_ia deposits_date
Generate a sheet of per nation bank deposit/withdraw activity over a timeframe
The columns represent the time unit (either turns or days) when bank transfers occur for each nation
A positive value represents a deposit, a negative value represents a withdrawal
When both are specified, the net deposit/withdrawal is shown

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<deposit>` - [boolean](arguments#boolean)
`<withdraw>` - [boolean](arguments#boolean)
`<start_time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`<end_time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-d split_deposit_withdraw]` - [boolean](arguments#boolean)
`[-t by_turn]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_milcom DeserterSheet
`This command is public`

Generate a sheet of nations who have left the provided alliances over a timeframe

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<cuttOff>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[filter]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Only check these nations
(A comma separated list of nations, alliances and filters)
`[-a ignoreInactive]` - [boolean](arguments#boolean)
Ignore inactive nations
`[-v ignoreVM]` - [boolean](arguments#boolean)
Ignore vacation mode nations
`[-n ignoreMembers]` - [boolean](arguments#boolean)
Ignore nations that are member in an alliance

---

## /sheets_milcom IntelOpSheet
Generate a list of raidable targets to gather intel on
`<time>`- filters out nations we have loot intel on in that period
`<attackers>`- The nations to assign to do the ops (i.e. your alliance link)
`<ignore-topX>`- filter out top X alliances (e.g. due to DNR), in addition to the set `dnr` coalition

Add `-l` to remove targets with loot history
Add `-d` to list targets currently on the dnr

e.g. `/sheets_milcom intelopsheet time:10d attacker:Rose dnrtopx:25`

**Arguments:**

`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<attackers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[dnrTopX]` - [Integer](arguments#integer)
Exclude nations in the top X alliances (or direct allies)
(A whole number)
`[-l ignoreWithLootHistory]` - [boolean](arguments#boolean)
If nations with loot history are ignored
`[-d ignoreDNR]` - [boolean](arguments#boolean)
If the alliance Do Not Raid settings are checked
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /sheets_milcom MMRSheet
Generate a sheet of alliance/nation/city military unit and building counts (MMR)

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-f forceUpdate]` - [boolean](arguments#boolean)
`[-c showCities]` - [boolean](arguments#boolean)
List the military building count of each city instead of each nation
`[-t snapshotTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_milcom SpySheet
Generate a spy blitz sheet with the defender on the left and attackers on the right

**Arguments:**

`<attackers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<defenders>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
__Operation Settings:__
> `[allowedTypes=nuke,missile,ships,aircraft,tanks,spies]` - [Set&lt;Operation&gt;](arguments#setoperation)
> Allowed spy operations
> (A comma separated list of spy operation types)
> `[-e checkEspionageSlots]` - [boolean](arguments#boolean)
> Check the defensive spy slots
> `[-k prioritizeKills]` - [boolean](arguments#boolean)
> Prioritize unit kills instead of damage
> `[-d maxDef=3]` - [Integer](arguments#integer)
> Max Attackers to assign per defender
> (A whole number)
> `[-o doubleOps]` - [boolean](arguments#boolean)
> Double the offensive spy ops, e.g. two sets of ops at day change
> Note: You should also set maxDef to e.g. `6`
__Sheet Settings:__
> `[-r removeSheets]` - [Set&lt;SpreadSheet&gt;](arguments#setspreadsheet)
> Remove the available spy ops in another spreadsheet
> (A comma separated list of spreadsheets)

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
__Weighting Settings:__
> `[-p prioritizeAlliances]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
> Prioritize defenders in these alliances
> (A comma separated list of alliances)
> `[-aw attackerWeighting]` - [NationAttributeDouble](arguments#nationattributedouble)
> Fine grained control over attacker priority
> e.g. `(#warpolicy=ARCANE?1.2:1)*(#active_m<1440?1.2:1)*(#hasProject(SS)?1.2:1)`
> (A completed nation attribute that accepts no arguments and returns a number
> To get the attribute for an attribute with arguments, you must provide a value in brackets
> See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>)
> `[-dw defenderWeighting]` - [NationAttributeDouble](arguments#nationattributedouble)
> Fine grained control over defender priority
> (A completed nation attribute that accepts no arguments and returns a number
> To get the attribute for an attribute with arguments, you must provide a value in brackets
> See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>)
`[-f forceUpdate]` - [boolean](arguments#boolean)
Force an update of all participant spy count

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_milcom WarCostByAllianceSheet
`This command is public`

War cost (for each alliance) broken down
Damage columns:
- net damage (unit, infrastructure, loot, consumption, total)
- losses (unit, infrastructure, consumption, total)
- damage inflicted (unit, infrastructure, consumption, total)
- net resources (money, gasoline, munitions, aluminum, steel)

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-i includeInactives]` - [boolean](arguments#boolean)
`[-a includeApplicants]` - [boolean](arguments#boolean)

---

## /sheets_milcom WarCostByResourceSheet
Transfer sheet of war cost (for each nation) broken down by resource type
Useful to see costs incurred by fighting for each nation, to plan for future wars, or to help with reimbursement

**Arguments:**

`<attackers>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances
`<defenders>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-c excludeConsumption]` - [boolean](arguments#boolean)
`[-i excludeInfra]` - [boolean](arguments#boolean)
`[-l excludeLoot]` - [boolean](arguments#boolean)
`[-u excludeUnitCost]` - [boolean](arguments#boolean)
`[-g includeGray]` - [boolean](arguments#boolean)
Include nations on the gray color bloc
`[-d includeDefensives]` - [boolean](arguments#boolean)
Include defensive wars
`[-n normalizePerCity]` - [boolean](arguments#boolean)
Use the average cost per city
`[-w normalizePerWar]` - [boolean](arguments#boolean)
Use the average cost per war
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_milcom WarCostSheet
War cost (for each nation) broken down by war type
The sheet is divided into groups for:
- Raids: Attacking nations which do not fight back
- Defenses: Attacked by a nation and fighting back
- Offenses: Attacking a nation which fights back
- Wars: Combination of defensive and offensive wars (not raids)

**Arguments:**

`<attackers>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances
`<defenders>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[endTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-c excludeConsumption]` - [boolean](arguments#boolean)
`[-i excludeInfra]` - [boolean](arguments#boolean)
`[-l excludeLoot]` - [boolean](arguments#boolean)
`[-u excludeUnitCost]` - [boolean](arguments#boolean)
`[-n normalizePerCity]` - [boolean](arguments#boolean)
Average the cost by the nation's city count
`[-leader useLeader]` - [boolean](arguments#boolean)
`[-t total]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_milcom combatantSheet
`This command is public`

Generate a sheet of nations and their military units relative to the nations they are fighting

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-i includeInactive]` - [boolean](arguments#boolean)
Include inactive nations (2 days)
`[-a includeApplicants]` - [boolean](arguments#boolean)

---

## /sheets_milcom convertHidudeSpySheet
Convert hidude's spy sheet format to the bot's format

**Arguments:**

`<input>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-s output]` - [SpreadSheet](arguments#spreadsheet)
`[-a groupByAttacker]` - [boolean](arguments#boolean)
If results (left column) are grouped by the attacker instead of the defender
`[-f forceUpdate]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_milcom convertTKRSpySheet
Convert TKR's spy sheet format to the bot's format

**Arguments:**

`<input>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-s output]` - [SpreadSheet](arguments#spreadsheet)
`[-a groupByAttacker]` - [boolean](arguments#boolean)
If results (left column) are grouped by the attacker instead of the defender
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_milcom convertdtcspysheet
Convert dtc's spy sheet format to the bot's format

**Arguments:**

`<input>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-s output]` - [SpreadSheet](arguments#spreadsheet)
`[-a groupByAttacker]` - [boolean](arguments#boolean)
If results (left column) are grouped by the attacker instead of the defender
`[-f forceUpdate]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_milcom listSpyTargets
Generate a subset of a spy sheet for only certain attackers or defenders

**Arguments:**

`<spySheet>` - [SpreadSheet](arguments#spreadsheet)
The current spy sheet
(A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use)
`<attackers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Which attackers to include
(A comma separated list of nations, alliances and filters)
`[defenders=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Which defenders to include
Default: All
(A comma separated list of nations, alliances and filters)
`[-h headerRow]` - [Integer](arguments#integer)
The row the header is on
Default: 1st row
(A whole number)
`[-s output]` - [SpreadSheet](arguments#spreadsheet)
Sheet to put the subset in
(A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use)
`[-a groupByAttacker]` - [boolean](arguments#boolean)
Group the spy operations (left column) by attacker

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_milcom lootValueSheet
Generate a list of nations and their expected raid loot
e.g. `/sheets_milcom lootvaluesheet #cities<10,#position>1,#active_m<2880,someAlliance`

**Arguments:**

`<attackers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_milcom validateSpyBlitzSheet
Run checks on a spy blitz sheet.
Checks that all nations are in range of their spy blitz targets and that they have no more than the provided number of offensive operations.
Add `true` for the day-change argument to double the offensive op limit

**Arguments:**

`[sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[dayChange=false]` - [boolean](arguments#boolean)
If the sheet is for attacks at day change
`[filter=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Only allow attacking these nations
(A comma separated list of nations, alliances and filters)
`[-l useLeader]` - [boolean](arguments#boolean)
Parse nation leader instead of nation name

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /sheets_milcom warSheet
Generate a sheet of active wars between two coalitions (allies, enemies)
Add `-i` to list concluded wars

**Arguments:**

`<allies>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<enemies>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
__Additional War Options:__
> `[startTime=5d]` - [long\[Timestamp\]](arguments#longtimestamp)
> Cutoff date for wars (default 5 days ago)
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-e endTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
__Additional War Options:__
> `[-i includeConcludedWars]` - [boolean](arguments#boolean)
> If concluded wars within the timeframe should be included

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /sheets_milcom warchestSheet
Get a sheet of members and their saved up warchest (can include deposits and potential revenue)

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-c perCityWarchest]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
The required warchest per city. Else uses the guild default
(A comma separated list of resources and their amounts)
`[-g includeGrants]` - [boolean](arguments#boolean)
Count current grants against warchest totals
`[-n doNotNormalizeDeposits]` - [boolean](arguments#boolean)
If negative deposits are NOT normalized (to ignore negatives)
`[-d ignoreDeposits]` - [boolean](arguments#boolean)
If deposits are NOT included in warchest totals
`[-e ignoreStockpileInExcess]` - [boolean](arguments#boolean)
Do not count resources above the required amount toward total warchest value
`[-r includeRevenueDays]` - [Integer](arguments#integer)
Include days of potential revenue toward warchest resources
(A whole number)
`[-f forceUpdate]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON_STAFF/ECON/MILCOM/MILCOM_NO_PINGS)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /simulate air
`This command is public`

Simulate an airstrike with the given attacker and defender aircraft

**Arguments:**

`<attAircraft>` - [int](arguments#int)
A whole number
`<defAircraft>` - [int](arguments#int)

---

## /simulate casualties
`This command is public`

Simulate an attack between two nations and return the odds and casualties
Configure fortification, air control, projects and infrastructure overrides.

**Arguments:**

__Main Parameters:__
> `<attack>` - [AttackType](arguments#attacktype)
> The type of attack to perform
> (An attack type)
> `<warType>` - [WarType](arguments#wartype)
> War declaration type
> (A war declaration type)
> `<enemy>` - [DBNation](arguments#dbnation)
> Enemy nation to attack
> (nation id, name or url)
> `[me=%user%]` - [DBNation](arguments#dbnation)
> Primary nation (defaults to your nation)
> (nation id, name or url)
> `[-s selfIsDefender]` - [boolean](arguments#boolean)
> Swap roles: you become defender
__Military Units:__
> `[attackerMilitary]` - [Map&lt;MilitaryUnit,Long&gt;](arguments#mapmilitaryunitlong)
> Override attacker military units
> (A comma separated list of units and their amounts)
> `[defenderMilitary]` - [Map&lt;MilitaryUnit,Long&gt;](arguments#mapmilitaryunitlong)
> Override defender military units
> (A comma separated list of units and their amounts)
> `[-ua unequipAttackerSoldiers]` - [boolean](arguments#boolean)
> No munitions for attacker soldiers
> `[-ud unequipDefenderSoldiers]` - [boolean](arguments#boolean)
> No munitions for defender soldiers
__War Policy:__
> `[-att_policy attackerPolicy]` - [WarPolicy](arguments#warpolicy)
> Attacker war policy
> (A war policy)
> `[-def_policy defenderPolicy]` - [WarPolicy](arguments#warpolicy)
> Defender war policy
> (A war policy)
__War Control:__
> `[-f defFortified]` - [boolean](arguments#boolean)
> Defender is fortified
> `[-ac attAirControl]` - [boolean](arguments#boolean)
> Attacker has air control
> `[-dac defAirControl]` - [boolean](arguments#boolean)
> Defender has air control
> `[-agc att_ground_control]` - [boolean](arguments#boolean)
> Attacker has ground control
__Projects:__
> `[-ap attackerProjects]` - [Set&lt;Project&gt;](arguments#setproject)
> Attacker projects
> (A comma separated list of nation projects)
> `[-dp defenderProjects]` - [Set&lt;Project&gt;](arguments#setproject)
> Defender projects
> (A comma separated list of nation projects)
__Infrastructure:__
> `[-ai attacker_infra]` - [Integer](arguments#integer)
> Override attacker infrastructure level
> (A whole number)
> `[-di defender_infra]` - [Integer](arguments#integer)
> Override defender infrastructure level
> (A whole number)

---

## /simulate fastBeige
`This command is public`

Return quickest attacks to beige an enemy at a resistance level

**Arguments:**

`<resistance>` - [int](arguments#int)
A whole number
`[-g noGround]` - [boolean](arguments#boolean)
Don't allow ground attacks
`[-s noShip]` - [boolean](arguments#boolean)
Don't allow naval attacks
`[-a noAir]` - [boolean](arguments#boolean)
Don't allow aircraft attacks
`[-m noMissile]` - [boolean](arguments#boolean)
Don't allow missile attacks
`[-n noNuke]` - [boolean](arguments#boolean)
Don't allow nuclear attacks

---

## /simulate ground
`This command is public`

Simulate a ground attack with the given attacker and defender troops
Halve the tank number if the opponent has air control
Note: Use math via: `50/2`

**Arguments:**

`<attSoldiersUnarmed>` - [int](arguments#int)
A whole number
`<attSoldiers>` - [int](arguments#int)
`<attTanks>` - [int](arguments#int)
`<defSoldiersUnarmed>` - [int](arguments#int)
`<defSoldiers>` - [int](arguments#int)
`<defTanks>` - [int](arguments#int)

---

## /simulate naval
`This command is public`

Simulate a naval battle with the given attacker and defender ships

**Arguments:**

`<attShips>` - [int](arguments#int)
A whole number
`<defShips>` - [int](arguments#int)

---

## /spy counter
Find nations to do a spy op against the specified enemy
Op types: (INTEL,NUKE,MISSILE,SHIPS,AIRCRAFT,TANKS,SPIES,SOLDIER) or `*` (for all op types)
The alliance argument is optional
Use `success>80` to specify a cutoff for spyop success

**Arguments:**

`<enemy>` - [DBNation](arguments#dbnation)
The enemy to spy
(nation id, name or url)
`<operations>` - [Set&lt;Operation&gt;](arguments#setoperation)
The allowed spy operations
(A comma separated list of spy operation types)
`[counterWith]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The nations doing the spy ops on the enemy
Defaults to nations in the alliance
(A comma separated list of nations, alliances and filters)
`[-s minSuccess]` - [Integer](arguments#integer)
Required success rate for the spy op
(A whole number)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /spy find intel
Find nations to gather intel on (sorted by infra * days since last intel)

**Arguments:**

`[dnrTopX]` - [Integer](arguments#integer)
Exclude nations in the top X alliances (or direct allies)
(A whole number)
`[-d ignoreDNR]` - [boolean](arguments#boolean)
If the alliance Do Not Raid settings are ignore
`[-n attacker]` - [DBNation](arguments#dbnation)
The nation gathering intel
(nation id, name or url)
`[-s score]` - [Double](arguments#double)
The score range of the nation gathering intel
(A decimal number)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /spy find target
List enemies and spy operation by the highest damage:
Use `*` for the alliance to target enemies with active wars against allies
Use `*` for op type to automatically find the best op type
Use e.g. `80` as the `requiredSuccess` to only list operations above 80% success

e.g. `/spy find target targets:enemies operations:spies`

**Arguments:**

`<targets>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The allowed targets
(A comma separated list of nations, alliances and filters)
`<operations>` - [Set&lt;Operation&gt;](arguments#setoperation)
The allowed operations
(A comma separated list of spy operation types)
`[requiredSuccess=40]` - [int](arguments#int)
The required chance of success for an operation
(A whole number)
`[-d directMesssage]` - [boolean](arguments#boolean)
Return results as a discord direct message
`[-k prioritizeKills]` - [boolean](arguments#boolean)
Prioritize by unit kills (including spies) instead of net damage
`[-n attacker]` - [DBNation](arguments#dbnation)
The nation doing the spy operation
Defaults to your nation
(nation id, name or url)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /spy sheet free_ops
Generate a sheet of guild member nations that have free espionage spy operations
Useful for finding who can participate in a spy blitz

**Arguments:**

`[nations]` - [NationList](arguments#nationlist)
Nations to list in the sheet
Defaults to the guild alliance
(A comma separated list of nations, alliances and filters)
`[addColumns]` - [List&lt;String&gt;\[TextArea\]](arguments#liststringtextarea)
A space separated list of columns to add to the sheet
Can include NationAttribute as placeholders in columns
All NationAttribute placeholders must be surrounded by {} e.g. {nation}
(Multiple words or text separated by spaces
Use quotes for multi-word arguments)
`[-r requireXFreeOps]` - [Integer](arguments#integer)
Number of free espionage ops required
(A whole number)
`[-s requireSpies]` - [Integer](arguments#integer)
Number of spies required
(A whole number)
`[-sheet sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [IsAlliance](permissions#isalliance)
- [HasApi](permissions#hasapi)
- [Role(INTERNAL_AFFAIRS_STAFF/ECON_STAFF/MILCOM, any)](permissions#role)

---

## /spy tierGraph
`This command is public`

Generate a graph of spy counts by city count between two coalitions
Nations which are applicants, in vacation mode or inactive (2 days) are excluded

**Arguments:**

`<coalition1>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<coalition2>` - [NationList](arguments#nationlist)
`[-i includeInactives]` - [boolean](arguments#boolean)
`[-a includeApplicants]` - [boolean](arguments#boolean)
`[-t total]` - [boolean](arguments#boolean)
Graph the total spies instead of average per nation
`[-b barGraph]` - [boolean](arguments#boolean)
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /stats other aa_metrics_by_turn
`This command is public`

Graph multiple metrics for a coalition of alliances over a period of time

**Arguments:**

`<metrics>` - [Set&lt;AllianceMetric&gt;](arguments#setalliancemetric)
A comma separated list of alliance metrics
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<end>` - [long\[Timestamp\]](arguments#longtimestamp)
`<coalition>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`[-j attach_json]` - [boolean](arguments#boolean)
`[-c attach_csv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /stats other coalition_metric_by_turn
`This command is public`

Compare a stat of up to 10 alliances/coalitions on a single time graph

**Arguments:**

`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<end>` - [long\[Timestamp\]](arguments#longtimestamp)
`<coalition1>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<coalition2>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`[coalition3]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`[coalition4]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`[coalition5]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`[coalition6]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`[coalition7]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`[coalition8]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`[coalition9]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`[coalition10]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`[-j attach_json]` - [boolean](arguments#boolean)
`[-c attach_csv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /stats tier tier_by_coalition
`This command is public`

Compare the tier stats of up to 10 alliances/nations on a single graph

**Arguments:**

`<metric>` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
`<groupBy>` - [NationAttributeDouble](arguments#nationattributedouble)
`<coalition1>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[coalition2]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[coalition3]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[coalition4]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[coalition5]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[coalition6]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[coalition7]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[coalition8]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[coalition9]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[coalition10]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[-t total]` - [boolean](arguments#boolean)
`[-a includeApps]` - [boolean](arguments#boolean)
`[-v includeVm]` - [boolean](arguments#boolean)
`[-i includeInactive]` - [boolean](arguments#boolean)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-j attach_json]` - [boolean](arguments#boolean)
`[-c attach_csv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /stats_other allianceMetricAB
`This command is public`

Graph an alliance metric over time for two coalitions

**Arguments:**

`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`<coalition1>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<coalition2>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-s attach_sheet]` - [boolean](arguments#boolean)

---

## /stats_other allianceNationsSheet
Create a google sheet of nations, grouped by alliance, with the specified columns
Prefix a column with `avg:` to force an average
Prefix a column with `total:` to force a total

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<columns>` - [List&lt;String&gt;\[TextArea\]](arguments#liststringtextarea)
The columns to have. See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
(Multiple words or text separated by spaces
Use quotes for multi-word arguments)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-t useTotal]` - [boolean](arguments#boolean)
Use the sum of each nation's attributes instead of the average
`[-i includeInactives]` - [boolean](arguments#boolean)
`[-a includeApplicants]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /stats_other data_csv AlliancesDataByDay
`This command is public`

Get alliance attributes by day
If your metric does not relate to cities, set `skipCityData` to true to speed up the process.

**Arguments:**

`<metric>` - [TypedFunction&lt;DBNation,Double&gt;](arguments#typedfunctiondbnationdouble)
`/help find_nation_placeholder`
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<end>` - [long\[Timestamp\]](arguments#longtimestamp)
`<mode>` - [AllianceMetricMode](arguments#alliancemetricmode)
`[alliances]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
The alliances to include. Defaults to top 15
(A comma separated list of alliances)
`[filter]` - [Predicate&lt;DBNation&gt;](arguments#predicatedbnation)
`[-g graph]` - [boolean](arguments#boolean)
`[-a includeApps]` - [boolean](arguments#boolean)
`[-s attach_sheet]` - [boolean](arguments#boolean)

---

## /stats_other global_metrics by_time
`This command is public`

Generate a graph for a global game statistic by day

**Arguments:**

`<metrics>` - [Set&lt;OrbisMetric&gt;](arguments#setorbismetric)
A comma separated list of beige reasons for defeating an enemy in war
`[start]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /stats_other inflows
`This command is public`

List the public resource imports or exports of a nation or alliance to other nations or alliances over a period of time

**Arguments:**

`<nationOrAlliances>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances
`<cutoffMs>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-i hideInflows]` - [boolean](arguments#boolean)
Do not show inflows
`[-o hideOutflows]` - [boolean](arguments#boolean)
Do not show outflows

---

## /stats_other metric_compare_by_turn
`This command is public`

Compare the metric over time between multiple alliances

**Arguments:**

`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-s attach_sheet]` - [boolean](arguments#boolean)

---

## /stats_other nationRanking
`This command is public`

Rank nations by an attribute

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<attribute>` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
`[-a groupByAlliance]` - [boolean](arguments#boolean)
`[-r reverseOrder]` - [boolean](arguments#boolean)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-t total]` - [boolean](arguments#boolean)
Total value instead of average per nation

---

## /stats_other radiationByTurn
`This command is public`

Graph global and per continent radiation by turn over a specified time period

**Arguments:**

`<continents>` - [Set&lt;Continent&gt;](arguments#setcontinent)
A comma separated list of continents, or `*`
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-s attach_sheet]` - [boolean](arguments#boolean)

---

## /stats_tier attributeTierGraph
`This command is public`

Graph the attributes of the nations of two coalitions by city count
e.g. How many nations, soldiers etc. are at each city

**Arguments:**

`<metric>` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
`<coalition1>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<coalition2>` - [NationList](arguments#nationlist)
`[-i includeInactives]` - [boolean](arguments#boolean)
`[-a includeApplicants]` - [boolean](arguments#boolean)
`[-t total]` - [boolean](arguments#boolean)
Compare the sum of each nation's attribute in the coalition instead of average
`[-j attachJson]` - [boolean](arguments#boolean)
`[-v attachCsv]` - [boolean](arguments#boolean)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-g groupBy]` - [NationAttributeDouble](arguments#nationattributedouble)

---

## /stats_tier cityTierGraph
`This command is public`

Generate a bar char comparing the nation at each city count (tiering) between two coalitions

**Arguments:**

`<coalition1>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<coalition2>` - [NationList](arguments#nationlist)
`[-i includeInactives]` - [boolean](arguments#boolean)
`[-b barGraph]` - [boolean](arguments#boolean)
`[-a includeApplicants]` - [boolean](arguments#boolean)
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## /stats_tier metric_by_group
`This command is public`

Graph a set of nation metrics for the specified nations over a period of time based on daily nation and city snapshots

**Arguments:**

`<metrics>` - [Set&lt;NationAttributeDouble&gt;](arguments#setnationattributedouble)
A comma separated list of numeric nation attributes
`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[groupBy=getCities]` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
`[-i includeInactives]` - [boolean](arguments#boolean)
`[-a includeApplicants]` - [boolean](arguments#boolean)
`[-t total]` - [boolean](arguments#boolean)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /stats_tier mmrTierGraph
Generate a graph of nation military levels by city count between two coalitions

**Arguments:**

`<coalition1>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<coalition2>` - [NationList](arguments#nationlist)
`[-i includeInactives]` - [boolean](arguments#boolean)
`[-a includeApplicants]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-b buildings]` - [boolean](arguments#boolean)
Graph the average military buildings instead of units
`[-t snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /stats_tier nth_loot_by_score
`This command is public`

Get nth loot beige graph by score range

**Arguments:**

`[nations]` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[n=5]` - [int](arguments#int)
A whole number
`[snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-j attachJson]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /stats_tier scoreTierGraph
`This command is public`

Generate a graph of nation counts by score between two coalitions

**Arguments:**

`<coalition1>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<coalition2>` - [NationList](arguments#nationlist)
`[-i includeInactives]` - [boolean](arguments#boolean)
`[-a includeApplicants]` - [boolean](arguments#boolean)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /stats_tier strengthTierGraph
`This command is public`

Generate a graph of nation military strength by score between two coalitions
1 tank = 1/32 aircraft for strength calculations
Effective score range is limited to 1.75x with a linear reduction of strength up to 40% to account for up-declares

**Arguments:**

`<coalition1>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<coalition2>` - [NationList](arguments#nationlist)
`[-i includeInactives]` - [boolean](arguments#boolean)
`[-n includeApplicants]` - [boolean](arguments#boolean)
`[-a col1MMR]` - [MMRDouble](arguments#mmrdouble)
Use the score/strength of coalition 1 nations at specific military unit levels
(4 decimal numbers representing barracks, factory, hangar, drydock)
`[-b col2MMR]` - [MMRDouble](arguments#mmrdouble)
Use the score/strength of coalition 2 nations at specific military unit levels
(4 decimal numbers representing barracks, factory, hangar, drydock)
`[-c col1Infra]` - [Double](arguments#double)
Use the score of coalition 1 nations at specific average infrastructure levels
(A decimal number)
`[-d col2Infra]` - [Double](arguments#double)
Use the score of coalition 2 nations at specific average infrastructure levels
(A decimal number)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-j attachJson]` - [boolean](arguments#boolean)
`[-v attachCsv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /stats_war attack_breakdown sheet
Create a google sheet of nations and the number of bad attacks they did over a timeframe

**Arguments:**

`<attackers>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances
`<defenders>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`<start>` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-a checkActivity]` - [boolean](arguments#boolean)
Also checks defender activity, to provide more fine grained attack information, but takes longer

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /stats_war attack_breakdown versus
`This command is public`

Display a breakdown of attacks nations performed over a timeframe, including bad attacks

**Arguments:**

__The Sides Fighting:__
> `<coalition1>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
> Nations required to be in the conflict against `coalition2`
> (A comma separated list of nations and alliances)
> `<coalition2>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
> Nations required to be in the conflicts against `coalition1`
> (A comma separated list of nations and alliances)
__Time period:__
> `<timeStart>` - [long\[Timestamp\]](arguments#longtimestamp)
> Start time of the period to include
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
> `[timeEnd]` - [Long\[Timestamp\]](arguments#longtimestamp)
> End time of the period to rank
> Defaults to now
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
__War and attack type filters:__
> `[-w allowedWarTypes]` - [Set&lt;WarType&gt;](arguments#setwartype)
> Filter the war types included
> (A comma separated list of war declaration types)
> `[-s allowedWarStatus]` - [Set&lt;WarStatus&gt;](arguments#setwarstatus)
> Filter the war statuses included
> (A comma separated list of war statuses)
> `[-a allowedAttackTypes]` - [Set&lt;AttackType&gt;](arguments#setattacktype)
> Filter the attack types included
> (A comma separated list of attack types)
> `[-v allowedVictoryTypes]` - [Set&lt;SuccessType&gt;](arguments#setsuccesstype)
> Filter the success types included
> (A comma separated list of attack success types)
> `[-o onlyOffensiveWars]` - [boolean](arguments#boolean)
> Only include wars declared by coalition1
> `[-d onlyDefensiveWars]` - [boolean](arguments#boolean)
> Only include wars declared by coalition2
> `[-oa onlyOffensiveAttacks]` - [boolean](arguments#boolean)
> Only include attacks done by coalition1
> `[-da onlyDefensiveAttacks]` - [boolean](arguments#boolean)
> Only include attacks done by coalition2

---

## /stats_war attack_ranking
`This command is public`

Rank the alliances by the % (or total) attacks by type.

**Arguments:**

`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<type>` - [AttackType](arguments#attacktype)
An attack type
`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`[-x only_top_x]` - [Integer](arguments#integer)
A whole number
`[-p percent]` - [boolean](arguments#boolean)
`[-o only_off_wars]` - [boolean](arguments#boolean)
`[-d only_def_wars]` - [boolean](arguments#boolean)

---

## /stats_war by_day warcost_global
`This command is public`

Graph of cost by day of each coalitions wars vs everyone

**Arguments:**

`<type>` - [WarCostByDayMode](arguments#warcostbydaymode)
`<mode>` - [WarCostMode](arguments#warcostmode)
The mode for calculating war costs
`<time_start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[time_end]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-c1 coalition1]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances
`[-c2 coalition2]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`[-c3 coalition3]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`[-c4 coalition4]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`[-c5 coalition5]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`[-c6 coalition6]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`[-c7 coalition7]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`[-c8 coalition8]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`[-c9 coalition9]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`[-c10 coalition10]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`[-o running_total]` - [boolean](arguments#boolean)
`[-s allowedWarStatus]` - [Set&lt;WarStatus&gt;](arguments#setwarstatus)
A comma separated list of war statuses
`[-w allowedWarTypes]` - [Set&lt;WarType&gt;](arguments#setwartype)
A comma separated list of war declaration types
`[-a allowedAttackTypes]` - [Set&lt;AttackType&gt;](arguments#setattacktype)
A comma separated list of attack types
`[-v allowedVictoryTypes]` - [Set&lt;SuccessType&gt;](arguments#setsuccesstype)
A comma separated list of attack success types
`[-j attach_json]` - [boolean](arguments#boolean)
`[-c attach_csv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /stats_war by_day warcost_versus
`This command is public`

Get a line graph by day of the war stats between two coalitions

**Arguments:**

`<coalition1>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances
`<coalition2>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`<type>` - [WarCostByDayMode](arguments#warcostbydaymode)
`<time_start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[time_end]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-o running_total]` - [boolean](arguments#boolean)
`[-s allowedWarStatus]` - [Set&lt;WarStatus&gt;](arguments#setwarstatus)
A comma separated list of war statuses
`[-w allowedWarTypes]` - [Set&lt;WarType&gt;](arguments#setwartype)
A comma separated list of war declaration types
`[-a allowedAttackTypes]` - [Set&lt;AttackType&gt;](arguments#setattacktype)
A comma separated list of attack types
`[-v allowedVictoryTypes]` - [Set&lt;SuccessType&gt;](arguments#setsuccesstype)
A comma separated list of attack success types
`[-j attach_json]` - [boolean](arguments#boolean)
`[-c attach_csv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /stats_war counterStats
`This command is public`

View the percent times an alliance counters in-game wars

**Arguments:**

`<alliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url

---

## /stats_war myloot
`This command is public`

War costs stats between you and the nation specified

**Arguments:**

__Coalition Details:__
> `<coalition2>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
> Nations required to be in the conflicts against you
> Defaults to all nations
> (A comma separated list of nations and alliances)
__Time Period:__
> `<timeStart>` - [long\[Timestamp\]](arguments#longtimestamp)
> Start time of the period to include
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
> `[timeEnd]` - [Long\[Timestamp\]](arguments#longtimestamp)
> End time of the period to include
> Defaults to now
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
__Cost Exclusions:__
> `[-u ignoreUnits]` - [boolean](arguments#boolean)
> Exclude unit costs
> `[-i ignoreInfra]` - [boolean](arguments#boolean)
> Exclude infrastructure costs
> `[-c ignoreConsumption]` - [boolean](arguments#boolean)
> Exclude consumption costs
> `[-l ignoreLoot]` - [boolean](arguments#boolean)
> Exclude loot costs
> `[-b ignoreBuildings]` - [boolean](arguments#boolean)
> Exclude building costs
__Display Options:__
> `[-id listWarIds]` - [boolean](arguments#boolean)
> Return a list of war IDs
> `[-t showWarTypes]` - [boolean](arguments#boolean)
> Return a tally of war types
__War and Attack Filters:__
> `[-w allowedWarTypes]` - [Set&lt;WarType&gt;](arguments#setwartype)
> Filter the war types included
> (A comma separated list of war declaration types)
> `[-s allowedWarStatus]` - [Set&lt;WarStatus&gt;](arguments#setwarstatus)
> Filter the war statuses included
> (A comma separated list of war statuses)
> `[-a allowedAttackTypes]` - [Set&lt;AttackType&gt;](arguments#setattacktype)
> Filter the attack types included
> (A comma separated list of attack types)
> `[-v allowedVictoryTypes]` - [Set&lt;SuccessType&gt;](arguments#setsuccesstype)
> Filter the attack success types included
> (A comma separated list of attack success types)

---

## /stats_war warCost
`This command is public`

War costs of a single war
(use warsCost for multiple wars)

**Arguments:**

`<war>` - [DBWar](arguments#dbwar)
A war id or url
`[-u ignoreUnits]` - [boolean](arguments#boolean)
`[-i ignoreInfra]` - [boolean](arguments#boolean)
`[-c ignoreConsumption]` - [boolean](arguments#boolean)
`[-l ignoreLoot]` - [boolean](arguments#boolean)
`[-b ignoreBuildings]` - [boolean](arguments#boolean)

---

## /stats_war warCostRanking
`This command is public`

Rank war costs between two parties

**Arguments:**

__Time period:__
> `The time period to rank the wars`
> `[timeStart=7d]` - [long\[Timestamp\]](arguments#longtimestamp)
> Start time of the period to rank
> Defaults to 7d
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
> `[timeEnd]` - [Long\[Timestamp\]](arguments#longtimestamp)
> End time of the period to rank
> Defaults to now
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
__Nations:__
> `The nations/alliances to include`
> `[coalition1=*]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
> Nations required to be in the conflicts
> Defaults to all existing nations
> (A comma separated list of nations and alliances)
> `[coalition2]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
> Nations required to be in the conflicts against `coalition1`
> Defaults to all nations
> (A comma separated list of nations and alliances)
> `[-a onlyRankCoalition1]` - [boolean](arguments#boolean)
> Only rank the nations in `coalition1`
> Defaults to false
__Ranking Statistic:__
> `The statistic and mode to rank by`
> `[-t type]` - [WarCostMode](arguments#warcostmode)
> Cost Type
> (The mode for calculating war costs)
> `[-s stat]` - [WarCostStat](arguments#warcoststat)
> Rank a specific stat, such as soldiers
> Defaults to `DAMAGE`
> (A war attack statistic)
__Cost Exclusions:__
> `Exclude certain kinds of costs from the ranking`
> `[-i excludeInfra]` - [boolean](arguments#boolean)
> Exclude infrastructure
> `[-c excludeConsumption]` - [boolean](arguments#boolean)
> Exclude consumption
> `[-l excludeLoot]` - [boolean](arguments#boolean)
> Exclude loot
> `[-b excludeBuildings]` - [boolean](arguments#boolean)
> Exclude building losses
> `[-u excludeUnits]` - [boolean](arguments#boolean)
> Exclude unit losses
__Grouping/Scaling:__
> `City, war scaling, and enable ranking by alliance (instead of nation)`
> `[-g groupByAlliance]` - [boolean](arguments#boolean)
> Rank alliances
> `[-w scalePerWar]` - [boolean](arguments#boolean)
> Scale rankings per war
> `[-p scalePerCity]` - [boolean](arguments#boolean)
> Scale rankings by city count
__War Filtering:__
> `Specify the kind of wars to include`
> `[-wartype allowedWarTypes]` - [Set&lt;WarType&gt;](arguments#setwartype)
> Filter the war types included
> (A comma separated list of war declaration types)
> `[-status allowedWarStatuses]` - [Set&lt;WarStatus&gt;](arguments#setwarstatus)
> Filter the war statuses included
> (A comma separated list of war statuses)
> `[-attacks allowedAttacks]` - [Set&lt;AttackType&gt;](arguments#setattacktype)
> Filter the attack types included
> (A comma separated list of attack types)
> `[-off onlyOffensiveWars]` - [boolean](arguments#boolean)
> Only include wars declared by coalition1
> `[-def onlyDefensiveWars]` - [boolean](arguments#boolean)
> Only include wars declared by coalition2

`[-f uploadFile]` - [boolean](arguments#boolean)
`[-n num_results]` - [Integer](arguments#integer)
A whole number
`[-h highlight]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

---

## /stats_war warRanking
`This command is public`

Rank the number of wars between two coalitions by nation or alliance
Defaults to alliance ranking

**Arguments:**

`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<attackers>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances
`<defenders>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`[-o onlyOffensives]` - [boolean](arguments#boolean)
Only include offensive wars in the ranking
`[-d onlyDefensives]` - [boolean](arguments#boolean)
Only include defensive wars in the ranking
`[-n normalizePerMember]` - [boolean](arguments#boolean)
Rank the average wars per alliance member
`[-i ignore2dInactives]` - [boolean](arguments#boolean)
Ignore inactive nations when determining alliance member counts
`[-a rankByNation]` - [boolean](arguments#boolean)
Rank by nation instead of alliance
`[-t warType]` - [WarType](arguments#wartype)
Only rank these war types
(A war declaration type)
`[-s statuses]` - [Set&lt;WarStatus&gt;](arguments#setwarstatus)
Only rank wars with these statuses
(A comma separated list of war statuses)

---

## /stats_war warStatusRankingByAA
`This command is public`

Generate ranking of war status by Alliance

**Arguments:**

`<attackers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<defenders>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

---

## /stats_war warStatusRankingByNation
`This command is public`

Generate ranking of war status by Nation

**Arguments:**

`<attackers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<defenders>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

---

## /stats_war warattacksbyday
`This command is public`

Display a graph of the number of attacks by the specified nations per day over a time period

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[cutoff]` - [Long\[Timestamp\]](arguments#longtimestamp)
Period of time to graph
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[allowedTypes]` - [Set&lt;AttackType&gt;](arguments#setattacktype)
Restrict to a list of attack types
(A comma separated list of attack types)

---

## /stats_war warsCost
`This command is public`

War costs between two coalitions over a time period

**Arguments:**

__The Sides Fighting:__
> `<coalition1>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
> Nations required to be in the conflict against `coalition2`
> (A comma separated list of nations and alliances)
> `<coalition2>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
> Nations required to be in the conflicts against `coalition1`
> (A comma separated list of nations and alliances)
__Time period:__
> `<timeStart>` - [long\[Timestamp\]](arguments#longtimestamp)
> Start time of the period to include
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
> `[timeEnd]` - [Long\[Timestamp\]](arguments#longtimestamp)
> End time of the period to rank
> Defaults to now
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
__Cost Exclusions:__
> `[-u ignoreUnits]` - [boolean](arguments#boolean)
> Exclude unit costs
> `[-i ignoreInfra]` - [boolean](arguments#boolean)
> Exclude infrastructure costs
> `[-c ignoreConsumption]` - [boolean](arguments#boolean)
> Exclude consumption costs
> `[-l ignoreLoot]` - [boolean](arguments#boolean)
> Exclude loot costs
> `[-b ignoreBuildings]` - [boolean](arguments#boolean)
> Exclude building costs
__Display Options:__
> `[-id listWarIds]` - [boolean](arguments#boolean)
> Attach a list of war ids
> `[-t showWarTypes]` - [boolean](arguments#boolean)
> Attach a tally of war types
__War and attack type filters:__
> `[-w allowedWarTypes]` - [Set&lt;WarType&gt;](arguments#setwartype)
> Filter the war types included
> (A comma separated list of war declaration types)
> `[-s allowedWarStatus]` - [Set&lt;WarStatus&gt;](arguments#setwarstatus)
> Filter the war statuses included
> (A comma separated list of war statuses)
> `[-a allowedAttackTypes]` - [Set&lt;AttackType&gt;](arguments#setattacktype)
> Filter the attack types included
> (A comma separated list of attack types)
> `[-v allowedVictoryTypes]` - [Set&lt;SuccessType&gt;](arguments#setsuccesstype)
> Filter the success types included
> (A comma separated list of attack success types)
> `[-o onlyOffensiveWars]` - [boolean](arguments#boolean)
> Only include wars declared by coalition1
> `[-d onlyDefensiveWars]` - [boolean](arguments#boolean)
> Only include wars declared by coalition2
> `[-oa onlyOffensiveAttacks]` - [boolean](arguments#boolean)
> Only include attacks done by coalition1
> `[-da onlyDefensiveAttacks]` - [boolean](arguments#boolean)
> Only include attacks done by coalition2

---

## /tax bracketsheet
Generate a sheet of member tax brackets and internal tax rates
`note: internal tax rate is the TAX_BASE and determines what % of their taxes is excluded from deposits`

**Arguments:**

`[-f force]` - [boolean](arguments#boolean)
`[-a includeApplicants]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON/ECON_STAFF, any)](permissions#role)

---

## /tax deposits
Get a sheet of a nation tax deposits over a period
If a tax base is set for the nation or alliance then only the portion within member holdings are included by default

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[baseTaxRate]` - [TaxRate](arguments#taxrate)
Set to 0/0 to include all taxes
(A tax rate in the form of `money/rss`)
`[startDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[endDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(ECON)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /tax info
View a nation's taxability, in-game tax rate, and internal tax-rate

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

**Permission:**
- [IsAlliance](permissions#isalliance)

---

## /tax listBracketAuto
List the assigned taxrate if REQUIRED_TAX_BRACKET or REQUIRED_INTERNAL_TAXRATE are set
Note: this command does set nations brackets. See: `/tax setNationBracketAuto` and `/nation set taxinternalAuto` 

**Arguments:**

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [IsAlliance](permissions#isalliance)
- [Role(ECON_STAFF)](permissions#role)

---

## /tax records
Get a sheet of a nation's in-game tax records and full resource amounts over a period

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`[startDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[endDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(ECON)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /tax setNationBracketAuto
Bulk set nation tax brackets as configured in the guild setting: `REQUIRED_TAX_BRACKET`

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The nations to set tax brackets for
If not specified, all nations in the alliance will be used
(A comma separated list of nations, alliances and filters)
`[-p ping]` - [boolean](arguments#boolean)
Ping users if their brackets are modified

**Permission:**
- [IsAlliance](permissions#isalliance)
- [Role(ECON_STAFF)](permissions#role)

---

## /tax set_from_sheet
Set a nation's tax bracket from a sheet
Expects columns, `nation` (or `leader` or `user`) and `bracket` or `internal` (for internal taxrates)

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /test dummy
`This command is public`

Dummy command. No output

`This command has no arguments`


---

## /trade accept
Deposit your pending trades into your nation's holdings for this guild
The receiver must be authenticated with the bot and have bank access in an alliance
Only resources sold for $0 or food bought for cash are accepted

**Arguments:**

`<receiver>` - [DBNation](arguments#dbnation)
nation id, name or url
`[amount]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts
`[-a useLogin]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /trade average
`This command is public`

Get the average trade price of resources over a period of time

**Arguments:**

`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
Time to average over (from today)
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

---

## /trade compareStockpileValueByDay
`This command is public`

Generate a graph comparing market values of two resource amounts by day

**Arguments:**

`<stockpile1>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts
`<stockpile2>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
`<numDays>` - [int](arguments#int)
A whole number
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /trade findProducer
`This command is public`

Get a ranking of alliances or nations by their net resource production

**Arguments:**

`<resources>` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
The resources to rank production of
Use `*` to rank all resources
(A comma separated list of resource types)
`[nationList]` - [NationList](arguments#nationlist)
Nations to include in the ranking
(A comma separated list of nations, alliances and filters)
__Production Filters:__
> `[-m ignoreMilitaryUpkeep]` - [boolean](arguments#boolean)
> Exclude military unit upkeep
> `[-t ignoreTradeBonus]` - [boolean](arguments#boolean)
> Exclude color trade bloc bonus
> `[-b ignoreNationBonus]` - [boolean](arguments#boolean)
> Exclude the new nation bonus
> `[-n includeNegative]` - [boolean](arguments#boolean)
> Include negative resource revenue
> `[-i includeInactive]` - [boolean](arguments#boolean)
> Include inactive nations (2 days)
__Ranking Options:__
> `[-a listByNation]` - [boolean](arguments#boolean)
> Rank by nation instead of alliances
> `[-s listAverage]` - [boolean](arguments#boolean)
> Rank by average per nation instead of total
__Snapshot Settings:__
> `[-d snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
> The date to use for the snapshot
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
__Output Options:__
> `[-u uploadFile]` - [boolean](arguments#boolean)
> Upload the results as a file
> `[-r num_results]` - [Integer](arguments#integer)
> The number of results to show
> (A whole number)
> `[-h highlight]` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
> Highlight specific entries in the result
> (A comma separated list of nations and alliances)

---

## /trade findTrader
`This command is public`

List nations who have bought and sold the most of a resource over a period
Amounts are net transfers

**Arguments:**

`<type>` - [ResourceType](arguments#resourcetype)
The name of a resource
`<cutoff>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`<buyOrSell>` - [String](arguments#string)
A single line of text
`[-a groupByAlliance]` - [boolean](arguments#boolean)
Group rankings by each nation's current alliance
`[-p includeMoneyTrades]` - [boolean](arguments#boolean)
Include trades done outside of standard market prices
`[-n nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## /trade margin
`This command is public`

Get the margin between buy and sell for each resource

**Arguments:**

`[-p usePercent]` - [boolean](arguments#boolean)
Display the margin percent instead of absolute difference

---

## /trade marginByDay
`This command is public`

Generate a graph of average trade buy and sell margin by day

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[percent=true]` - [boolean](arguments#boolean)
Use the margin percent instead of absolute difference
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /trade moneyTrades
`This command is public`

View an accumulation of all the net money trades a nation made, grouped by nation
Money trades are selling resources for close to $0 or buying for very large money amounts

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-f forceUpdate]` - [boolean](arguments#boolean)
`[-a addBalance]` - [boolean](arguments#boolean)
Return a deposits add command for each grouping

---

## /trade offer buy
Create a bot trade offer on discord for buying a resource

**Arguments:**

`<resource>` - [ResourceType](arguments#resourcetype)
The name of a resource
`<quantity>` - [Long](arguments#long)
The quantity of the resource you are receiving
(A whole number)
`[-minPPU minPPU]` - [Integer](arguments#integer)
The minimum price per unit you are exchanging for
(A whole number)
`[-maxPPU maxPPU]` - [Integer](arguments#integer)
The maximum price per unit you are exchanging for
(A whole number)
`[-n negotiable]` - [Boolean](arguments#boolean)
If prices are negotiable
`[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
When the offer is no longer available
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-x exchangeFor]` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
The resources you will exchange for
(A comma separated list of resource types)
`[-p exchangePPU]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
The equivalent price per unit you will accept for each resource
(A comma separated list of resources and their amounts)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER, guild: 672217848311054346)](permissions#role)
- [HasOffshore()](permissions#hasoffshore)

---

## /trade offer buy_list
List the bot offers nations have on discord for you buying a given resource

**Arguments:**

`<youBuy>` - [ResourceType](arguments#resourcetype)
The name of a resource
`[youProvide=MONEY]` - [ResourceType](arguments#resourcetype)
`[allowedTraders]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-l sortByLowestMinPrice]` - [boolean](arguments#boolean)
Sort the offers by the lowest minimum offer price
Comparison prices for resources are converted to weekly average cash equivalent
`[-h sortByLowestMaxPrice]` - [boolean](arguments#boolean)
Sort the offers by the lowest maximum offer price
Comparison prices for resources are converted to weekly average cash equivalent

**Permission:**
- [Role(MEMBER, guild: 672217848311054346)](permissions#role)

---

## /trade offer delete
Delete one of your bot trade offers on discord

**Arguments:**

`[deleteResource]` - [ResourceType](arguments#resourcetype)
The resource you want to remove all your offers of
(The name of a resource)
`[buyOrSell]` - [String](arguments#string)
Remove BUYING or SELLING of that resource
(A single line of text)
`[-i deleteId]` - [Integer](arguments#integer)
The offer id you want to delete
(A whole number)

**Permission:**
- [Role(MEMBER, guild: 672217848311054346)](permissions#role)

---

## /trade offer info
View the details of a bot trade offer on discord

**Arguments:**

`<offerId>` - [int](arguments#int)
The id of a trade offer
(A whole number)

**Permission:**
- [Role(MEMBER, guild: 672217848311054346)](permissions#role)

---

## /trade offer my_offers
List the bot trade offers you have on discord

`This command has no arguments`


**Permission:**
- [Role(MEMBER, guild: 672217848311054346)](permissions#role)

---

## /trade offer sell
Create a bot trade offer on discord for selling a resource

**Arguments:**

`<resource>` - [ResourceType](arguments#resourcetype)
The name of a resource
`<quantity>` - [Long](arguments#long)
The quantity of the resource you are sending
(A whole number)
`[-minPPU minPPU]` - [Integer](arguments#integer)
The minimum price per unit you are exchanging for
(A whole number)
`[-maxPPU maxPPU]` - [Integer](arguments#integer)
The maximum price per unit you are exchanging for
(A whole number)
`[-n negotiable]` - [Boolean](arguments#boolean)
If prices are negotiable
`[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
When the offer is no longer available
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-x exchangeFor]` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
The resources you will exchange for
(A comma separated list of resource types)
`[-p exchangePPU]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
The equivalent price per unit you will accept for each resource
(A comma separated list of resources and their amounts)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER, guild: 672217848311054346)](permissions#role)
- [HasOffshore()](permissions#hasoffshore)

---

## /trade offer sell_list
List the bot offers nations have on discord for you selling a given resource

**Arguments:**

`<youSell>` - [ResourceType](arguments#resourcetype)
The name of a resource
`[youReceive=MONEY]` - [ResourceType](arguments#resourcetype)
`[allowedTraders]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-l sortByLowestMinPrice]` - [boolean](arguments#boolean)
Sort the offers by the lowest minimum offer price
Comparison prices for resources are converted to weekly average cash equivalent
`[-h sortByLowestMaxPrice]` - [boolean](arguments#boolean)
Sort the offers by the lowest maximum offer price
Comparison prices for resources are converted to weekly average cash equivalent

**Permission:**
- [Role(MEMBER, guild: 672217848311054346)](permissions#role)

---

## /trade offer update
Update one of your bot trade offers on discord

**Arguments:**

`<offerId>` - [int](arguments#int)
The id of your trade offer
(A whole number)
`<quantity>` - [Long](arguments#long)
The quantity of the resource you are exchanging
(A whole number)
`[-minPPU minPPU]` - [Integer](arguments#integer)
The minimum price per unit you are exchanging for
(A whole number)
`[-maxPPU maxPPU]` - [Integer](arguments#integer)
The maximum price per unit you are exchanging for
(A whole number)
`[-n negotiable]` - [Boolean](arguments#boolean)
If prices are negotiable
`[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
When the offer is no longer available
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-x exchangeFor]` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
The resources you will accept in return
(A comma separated list of resource types)
`[-p exchangePPU]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
The equivalent price per unit you will accept for each resource
(A comma separated list of resources and their amounts)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER, guild: 672217848311054346)](permissions#role)
- [HasOffshore()](permissions#hasoffshore)

---

## /trade price
`This command is public`

Get the current top buy and sell price of each resource

`This command has no arguments`


---

## /trade priceByDay
`This command is public`

Generate a graph of average buy and sell trade price by day

**Arguments:**

`<resources>` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
A comma separated list of resource types
`<numDays>` - [int](arguments#int)
A whole number
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)

---

## /trade profit
`This command is public`

View an accumulation of all the net trades nations have made over a time period

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-o include_outliers]` - [boolean](arguments#boolean)

---

## /trade ranking
`This command is public`

View an accumulation of all the net trades a nation made, grouped by nation.

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-a groupByAlliance]` - [boolean](arguments#boolean)
Group by alliance instead of nation
`[-u uploadFile]` - [boolean](arguments#boolean)

---

## /trade totalByDay
`This command is public`

Generate a graph of average trade buy and sell total by day

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)
`[-r resources]` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
A comma separated list of resource types

---

## /trade trending
Generate a google sheet of the amount traded of each resource at each price point over a period of time
Credits are grouped by 10,000, food by 10, everything else is actual price

**Arguments:**

`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /trade value
`This command is public`

Show the total market value of resource amounts

**Arguments:**

`<resources>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts
`[-n normalize]` - [boolean](arguments#boolean)
Remove negative amounts and return the scaled resource amounts of equivalent value
`[-b useBuyPrice]` - [boolean](arguments#boolean)
Use the average buying price
`[-s useSellPrice]` - [boolean](arguments#boolean)
Use the average selling price
`[-t convertType]` - [ResourceType](arguments#resourcetype)
Show total value in a resource instead of money
(The name of a resource)

---

## /trade volume
`This command is public`

Get the change in trade volume of each resource over a period of time

`This command has no arguments`


---

## /trade volumebyday
`This command is public`

Generate a graph of average trade buy and sell volume by day

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)
`[-ss attach_sheet]` - [boolean](arguments#boolean)
`[-r resources]` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
A comma separated list of resource types

---

## /transfer bulk
Send multiple transfers to nations/alliances according to a sheet
The transfer sheet columns must be `nations` (which has the nations or alliance name/id/url)
and then there must be a column named for each resource type you wish to transfer
OR use a column called `resources` which has a resource list (e.g. a json object of the resources)

**Arguments:**

__Transfer Details:__
> `[-s sheet]` - [TransferSheet](arguments#transfersheet)
> The transfer sheet to use
> Expects a `nation` or `leader` column and either columns for each resource name or `resources`
> (A google spreadsheet id or url. Must have a `nation` or `leader` column as well as the names of each resource)
> `[-bn bank_note]` - [DepositTypeInfo](arguments#deposittypeinfo)
> The deposit type to use for the transfer
> Defaults to `#deposit`
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
__Account Options:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Transfer Note/Behavior:__
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-m deduct_as_cash]` - [boolean](arguments#boolean)
> Transfer valued at cash equivalent in nation holdings
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)

`[-b bypass_checks]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)
`[-k key]` - [UUID](arguments#uuid)
Universally Unique IDentifier

**Permission:**
- [Role(ECON_WITHDRAW_SELF/ECON, any, alliance)](permissions#role)

---

## /transfer internal from_nation_account
Send from your nation's deposits) to another account (internal transfer

**Arguments:**

__Amount to send:__
> `<amount>` - [Map&lt;ResourceType,Double&gt;\[AllianceDepositLimit\]](arguments#mapresourcetypedoublealliancedepositlimit)
> The amount to send
> (A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance)
__Required: Send To:__
> `Pick a receiver account, nation, or both`
> `[receiver_account]` - [GuildOrAlliance](arguments#guildoralliance)
> The offshore alliance or guild account to send to
> Defaults to this guild
> (A guild or alliance name, url or id. Prefix with `AA:` or `guild:` to avoid ambiguity if there exists both by the same name or id)
> `[receiver_nation]` - [DBNation](arguments#dbnation)
> The alliance or guild nation account to send to
> Defaults to None
> (nation id, name or url)
__Optional: Send From:__
> `If there are multiple alliances registered to this guild`
> `[sender_alliance]` - [DBAlliance](arguments#dballiance)
> The offshore alliance account to send from
> Defaults to your alliance (if valid)
> (An alliance name id or url)

`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON_WITHDRAW_SELF/ECON)](permissions#role)

---

## /transfer internal from_offshore_account
Send from your alliance offshore account to another account (internal transfer)

**Arguments:**

__Amount to send:__
> `<amount>` - [Map&lt;ResourceType,Double&gt;\[AllianceDepositLimit\]](arguments#mapresourcetypedoublealliancedepositlimit)
> The amount to send
> (A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance)
__Required: Send To:__
> `Pick a receiver account, nation, or both`
> `[receiver_account]` - [GuildOrAlliance](arguments#guildoralliance)
> The offshore alliance or guild account to send to
> Defaults to this guild
> (A guild or alliance name, url or id. Prefix with `AA:` or `guild:` to avoid ambiguity if there exists both by the same name or id)
> `[receiver_nation]` - [DBNation](arguments#dbnation)
> The alliance or guild nation account to send to
> Defaults to None
> (nation id, name or url)
__Optional: Send From:__
> `If using a different account to send from`
> `[sender_account]` - [GuildOrAlliance](arguments#guildoralliance)
> The offshore alliance account to send from
> Defaults to your alliance (if valid)
> (A guild or alliance name, url or id. Prefix with `AA:` or `guild:` to avoid ambiguity if there exists both by the same name or id)
> `[sender_nation]` - [DBNation](arguments#dbnation)
> The nation to send from
> Defaults to your nation
> (nation id, name or url)

`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /transfer offshore
Send the funds in the alliance bank to an alliance added to the `offshore` coalition in the bot
Optionally specify warchest and offshoring account

**Arguments:**

__Account Settings:__
> `[to]` - [DBAlliance](arguments#dballiance)
> Specify an alternative Offshore alliance to send funds in-game to
> Defaults to the currently set offshore coalition
> (An alliance name id or url)
> `[account]` - [NationOrAllianceOrGuild](arguments#nationorallianceorguild)
> Specify an alternative account to offshore with
> Defaults to the sender alliance
> (A nation or alliance name, url or id, or a guild id)
__Resource Amounts:__
> `[keepAmount]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
> The amount of resources to keep in the bank
> Defaults to the `OFFSHORE_KEEP_AMOUNT` setting, else nothing
> (A comma separated list of resources and their amounts)
> `[sendAmount]` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
> Specify specific resource amounts to offshore
> Defaults to all resources
> The send amount is auto capped by the resources available and `keepAmount`
> (A comma separated list of resources and their amounts)

**Permission:**
- [Role(MEMBER/ECON/ECON_STAFF, any, alliance)](permissions#role)
- [HasOffshore()](permissions#hasoffshore)
- [IsAlliance](permissions#isalliance)

---

## /transfer raws
Disburse raw resources needed to operate cities

**Arguments:**

`<nationList>` - [NationList](arguments#nationlist)
The nations to send to
(A comma separated list of nations, alliances and filters)
__Amount Options:__
> `<days>` - [double](arguments#double)
> Days of operation to send
> (A decimal number)
> `[-dc no_daily_cash]` - [boolean](arguments#boolean)
> Do not send money below the daily login bonus
> `[-c no_cash]` - [boolean](arguments#boolean)
> Do not send ANY money
__Optional: Bank Note:__
> `[bank_note=#tax]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Transfer note
> Use `#IGNORE` to not deduct from deposits
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly from balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-m deduct_as_cash]` - [boolean](arguments#boolean)
> Have the transfer valued as cash in nation holdings
__Optional: Nation Account:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The guild's nation account to deduct from
> Defaults to None if bulk disburse, else the receivers account
> (nation id, name or url)
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> How to handle the transfer if the receiver is blockaded
> Defaults to never escrow
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)
__Optional: Specify Offshore/Bank:__
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The in-game alliance bank to send from
> Defaults to the offshore set
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The account with the offshore to use
> The alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
__Optional: Tax Bracket Account (pick either or none):__
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
`[-b bypass_checks]` - [boolean](arguments#boolean)
Skip checking receiver activity, blockade, VM etc.

`[-p ping_when_sent]` - [boolean](arguments#boolean)
`[-pr ping_role]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON_WITHDRAW_SELF/ECON/MEMBER, any, alliance)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /transfer resources
Transfer the resources specified to a desired nation or alliance

**Arguments:**

__Transfer Details:__
> `<receiver>` - [NationOrAlliance](arguments#nationoralliance)
> The nation or alliance to receive the transfer
> (A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id)
> `<transfer>` - [Map&lt;ResourceType,Double&gt;\[AllianceDepositLimit\]](arguments#mapresourcetypedoublealliancedepositlimit)
> The resources to transfer
> (A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance)
> `<bank_note>` - [DepositTypeInfo](arguments#deposittypeinfo)
> The note to categorize the transfer
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
__Account Options:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Transfer Note/Behavior:__
> `[-m onlyMissingFunds]` - [boolean](arguments#boolean)
> Only send funds the receiver is lacking from the amount
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly to zero for balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-c deduct_as_cash]` - [boolean](arguments#boolean)
> Transfer valued at cash equivalent in nation holdings
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)

`[-b bypass_checks]` - [boolean](arguments#boolean)
`[-p ping_when_sent]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)
`[-cmd calling_command]` - [JSONObject](arguments#jsonobject)

**Permission:**
- [Role(ECON/ECON_WITHDRAW_SELF/MEMBER, any)](permissions#role)

---

## /transfer self
Withdraw from the alliance bank (nation balance)

**Arguments:**

__Amount Options:__
> `<amount>` - [Map&lt;ResourceType,Double&gt;\[NationDepositLimit\]](arguments#mapresourcetypedoublenationdepositlimit)
> Amount to send
> (A comma separated list of resources and their amounts, which will be restricted by an nations's account balance)
`[-m only_send_missing]` - [boolean](arguments#boolean)
Only send funds the receiver is lacking from the amount
__Optional: Bank Note:__
> `[bank_note=#deposit]` - [DepositTypeInfo](arguments#deposittypeinfo)
> Transfer note
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decrease linearly from balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-c deduct_as_cash]` - [boolean](arguments#boolean)
> Transfer valued at cash equivalent in nation balance
__Specify Offshore/Bank:__
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The in-game alliance bank to send from
> Defaults to the offshore set
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The account with the offshore to use
> The alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
__Optional: Nation Account:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The guild's nation account to use
> Defaults to your nation
> (nation id, name or url)
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> How to handle the transfer if the receiver is blockaded
> Defaults to never escrow
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)
__Optional: Tax Bracket Account (pick either or none):__
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The guild's tax account to deduct from
> Defaults to None
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> OR deduct from the receiver's tax bracket account
> Defaults to false
`[-b bypass_checks]` - [boolean](arguments#boolean)
Skip checking receiver activity, blockade, VM etc.

`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON_WITHDRAW_SELF/ECON/MEMBER, any)](permissions#role)

---

## /transfer warchest
Transfer the missing resource amounts per city to a list of nations

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
__Resource Details:__
> `<resourcesPerCity>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
> The resources each nation needs for each city
> Only resources they are missing is sent
> (A comma separated list of resources and their amounts)
> `[bank_note]` - [DepositTypeInfo](arguments#deposittypeinfo)
> The transfer note to use
> Defaults to `#WARCHEST`
> (A DepositType optionally with a value and a city tag
> See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>)
__Transfer Options:__
> `[-s skipStockpile]` - [boolean](arguments#boolean)
> Do not check nation stockpile
> Sends the full amount of resources to each nation
__Source Accounts:__
> `[-n nation_account]` - [DBNation](arguments#dbnation)
> The nation account to deduct from
> (nation id, name or url)
> `[-a ingame_bank]` - [DBAlliance](arguments#dballiance)
> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)
> `[-o offshore_account]` - [DBAlliance](arguments#dballiance)
> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)
> `[-t tax_account]` - [TaxBracket](arguments#taxbracket)
> The tax account to deduct from
> (A tax id or url)
> `[-ta use_receiver_tax_account]` - [boolean](arguments#boolean)
> Deduct from the receiver's tax bracket account
__Transfer Options:__
> `[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-d decay]` - [Long\[Timediff\]](arguments#longtimediff)
> Have the transfer decay linearly in balances over a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-m deduct_as_cash]` - [boolean](arguments#boolean)
> Have the transfer valued as cash in nation holdings
> `[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)
__Miscellaneous:__
> `[-p ping_when_sent]` - [boolean](arguments#boolean)
> Ping the user when the transfer is sent
> `[-b bypass_checks]` - [boolean](arguments#boolean)
> Bypass validation checks
> `[-f force]` - [boolean](arguments#boolean)
> Force the transfer even if conditions are not met

**Permission:**
- [Role(ECON/ECON_WITHDRAW_SELF/MEMBER, any)](permissions#role)
- [HasOffshore()](permissions#hasoffshore)
- [IsAlliance](permissions#isalliance)

---

## /treaty approve
Approve a pending treaty from an alliance

**Arguments:**

`<senders>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
Alliance that sent the treaty
(A comma separated list of alliances)

**Permission:**
- [IsAlliance](permissions#isalliance)
- [Role(FOREIGN_AFFAIRS, alliance)](permissions#role)

---

## /treaty cancel
Cancel a treaty in-game

**Arguments:**

`<senders>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
The other alliance the treaty is with
(A comma separated list of alliances)

**Permission:**
- [IsAlliance](permissions#isalliance)
- [Role(FOREIGN_AFFAIRS)](permissions#role)

---

## /treaty gw_nap
`This command is public`

Get a list a recent global war Non Aggression Pacts

**Arguments:**

`[listExpired=false]` - [boolean](arguments#boolean)

---

## /treaty list
`This command is public`

List the treaties of the provided alliances
Note: If you have the FORIEGN_AFFAIRS role you can view the pending treaties of your own alliance from its guild

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`[treatyFilter]` - [Predicate&lt;Treaty&gt;](arguments#predicatetreaty)
A treaty between two alliances

---

## /treaty send
Send a treaty to an alliance

**Arguments:**

`<receiver>` - [DBAlliance](arguments#dballiance)
Alliance to send treaty to
(An alliance name id or url)
`<type>` - [TreatyType](arguments#treatytype)
An in-game treaty type
`<days>` - [int](arguments#int)
A whole number
`[message]` - [String](arguments#string)
A single line of text

**Permission:**
- [IsAlliance](permissions#isalliance)
- [Role(FOREIGN_AFFAIRS, alliance)](permissions#role)

---

## /unit buy_sheet
Generate a sheet of guild member nations and their unit buys today

**Arguments:**

`[nations]` - [NationList](arguments#nationlist)
Nations to list in the sheet
Defaults to the guild alliance
(A comma separated list of nations, alliances and filters)
`[addColumns]` - [List&lt;String&gt;\[TextArea\]](arguments#liststringtextarea)
A space separated list of columns to add to the sheet
Can include NationAttribute as placeholders in columns
All NationAttribute placeholders must be surrounded by {} e.g. {nation}
(Multiple words or text separated by spaces
Use quotes for multi-word arguments)
`[-sheet sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [IsAlliance](permissions#isalliance)
- [HasApi](permissions#hasapi)
- [Role(INTERNAL_AFFAIRS_STAFF/ECON_STAFF/MILCOM, any)](permissions#role)

---

## /unit cost
`This command is public`

Get the cost of military units and their upkeep

**Arguments:**

`<units>` - [Map&lt;MilitaryUnit,Long&gt;](arguments#mapmilitaryunitlong)
A comma separated list of units and their amounts
`[wartime]` - [Boolean](arguments#boolean)
Show the upkeep during war time
`[-n nation]` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /unit history
`This command is public`

Get the military unit count history (dates/times) for a nation

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name
`[-p page]` - [Integer](arguments#integer)
A whole number

---

## /unregister
`This command is public`

Unregister a nation to a discord user

**Arguments:**

`[nation=%user%]` - [DBNation](arguments#dbnation)
nation id, name or url
`[-f force]` - [boolean](arguments#boolean)

---

## /war blockade cancelRequest
Cancel your requests to have your blockades broken

`This command has no arguments`


**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /war blockade request
Request your blockade be broken within a specific timeframe
e.g. `/war blockade request diff:4day note:i am low on warchest`

**Arguments:**

`<diff>` - [long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date
`<note>` - [String\[TextArea\]](arguments#stringtextarea)
A single line of text
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /war card
`This command is public`

Show a war card embed on discord for a war by id

**Arguments:**

`<warId>` - [int](arguments#int)
A whole number

---

## /war counter auto
Auto generate counters
Add `-p` to ping users that are added
Add `-a` to skip adding users
Add `-m` to send standard counter messages

**Arguments:**

`<enemy>` - [DBNation](arguments#dbnation)
nation id, name or url
`[attackers]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Nations to counter with
Default: This guild's alliance nations
(A comma separated list of nations, alliances and filters)
`[max=3]` - [int](arguments#int)
Max number of nations to counter with
(A whole number)
`[-p pingMembers]` - [boolean](arguments#boolean)
Ping the countering nations on discord
`[-a skipAddMembers]` - [boolean](arguments#boolean)
Do not add countering nations to a war room for the enemy
`[-m sendMail]` - [boolean](arguments#boolean)
Send counter message ingame to the nations countering

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war counter nation
Get a list of nations to counter an enemy

**Arguments:**

`<target>` - [DBNation](arguments#dbnation)
nation id, name or url
__Counter Options:__
> `By default active alliance members with free war slots will be used`
> `[counterWith]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
> Nations to counter with
> Default: This guild's alliance nations
> (A comma separated list of nations, alliances and filters)
`[-o allowMaxOffensives]` - [boolean](arguments#boolean)
Show counters from nations at max offensive wars
i.e. They can counter when they finish a war
> `[-w filterWeak]` - [boolean](arguments#boolean)
> Remove countering nations weaker than the enemy
> `[-a onlyOnline]` - [boolean](arguments#boolean)
> Remove countering nations that are inactive (2 days)
> `[-d requireDiscord]` - [boolean](arguments#boolean)
> Remove countering nations NOT registered with Locutus
> `[-s allowSameAlliance]` - [boolean](arguments#boolean)
> Don't filter out counters from the same alliance as the defender

`[-i includeInactive]` - [boolean](arguments#boolean)
`[-m includeNonMembers]` - [boolean](arguments#boolean)
__Display Info:__
> `[-p ping]` - [boolean](arguments#boolean)
> Include the discord mention of countering nations

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war counter sheet
Generate a sheet with a list of nations attacking `allies`
(Defaults to those attacking allies)
Please still check the war history in case it is not valid to counter (and add a note to the note column indicating such)
Add `-a` to filter out applicants
Add `-i` to filter out inactive members
Add `-e` to include enemies not attacking

**Arguments:**

`[enemyFilter]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Only include these attackers
(A comma separated list of nations, alliances and filters)
`[allies]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
Show attackers against these alliances
(A comma separated list of alliances)
`[-a excludeApplicants]` - [boolean](arguments#boolean)
Exclude applicants
`[-i excludeInactives]` - [boolean](arguments#boolean)
Exclude inactive nations (3.4 days)
`[-e includeAllEnemies]` - [boolean](arguments#boolean)
Include enemies not attacking
`[-s sheetUrl]` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war counter url
Get a list of nations to counter a war
Add `-o` to ignore nations with 5 offensive slots
Add `-w` to filter out weak attackers
Add `-a` to only list active nations (past hour)

**Arguments:**

`<war>` - [DBWar](arguments#dbwar)
A war id or url
`[counterWith]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Nations to counter with
Default: This guild's alliance nations
(A comma separated list of nations, alliances and filters)
`[-o allowAttackersWithMaxOffensives]` - [boolean](arguments#boolean)
Show counters from nations at max offensive wars
i.e. They can counter when they finish a war
`[-w filterWeak]` - [boolean](arguments#boolean)
Remove countering nations weaker than the enemy
`[-a onlyActive]` - [boolean](arguments#boolean)
Remove countering nations that are inactive (2 days)
`[-d requireDiscord]` - [boolean](arguments#boolean)
Remove countering nations NOT registered with Locutus
`[-s allowSameAlliance]` - [boolean](arguments#boolean)
Include counters from the same alliance as the defender
`[-i includeInactive]` - [boolean](arguments#boolean)
`[-m includeNonMembers]` - [boolean](arguments#boolean)
`[-p ping]` - [boolean](arguments#boolean)
Include the discord mention of countering nations

**Permission:**
- [Role(MEMBER/MILCOM, any)](permissions#role)

---

## /war dnr
`This command is public`

Check if declaring war on a nation is allowed by the guild's Do Not Raid (DNR) settings

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /war find blitztargets
Generate a list of possible alliance blitz targets (for practice)
Target alliances are sorted by free war slots

**Arguments:**

`<topX>` - [int](arguments#int)
Exclude the top X alliances (by active nation score)
(A whole number)
`[-p page]` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war find bounty
Find nations with high bounties within your war range

**Arguments:**

`[-r onlyWeaker]` - [boolean](arguments#boolean)
Only list enemies with less ground than you
`[-d ignoreDNR]` - [boolean](arguments#boolean)
Ignore the do not raid settings for this server
`[-b bountyTypes]` - [Set&lt;WarType&gt;](arguments#setwartype)
A comma separated list of war declaration types
`[-n numResults=5]` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /war find damage
Find a high infrastructure target
optional alliance and sorting (default: active nations, sorted by damage stimate).
To see a list of coalitions, use `/coalition list`.
Damage estimate is based on attacks you can perform (i.e. if you are stronger or have the project for missiles/nukes), and chance of success

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
__Filter Options:__
> `[-a includeApps]` - [boolean](arguments#boolean)
> Include nations that are applicants (#position<=1)
> `[-i includeInactives]` - [boolean](arguments#boolean)
> Include nations that have been inactive
> Default (2d for below city 11, 5d for above)
> `[-w filterWeak]` - [boolean](arguments#boolean)
> Exclude nations with stronger ground strength than you
> `[-n noNavy]` - [boolean](arguments#boolean)
> Only include nations with no naval forces
> `[-m targetMeanInfra]` - [boolean](arguments#boolean)
> Sort results by average infrastructure per city instead of damage estimate
> `[-c targetCityMax]` - [boolean](arguments#boolean)
> Sort results by maximum single-city infrastructure instead of damage estimate
> `[-b includeBeige]` - [boolean](arguments#boolean)
> Include nations currently on beige status
> `[-r relativeNavalStrength]` - [Double](arguments#double)
> Exclude targets whose naval strength exceeds this multiple of yours (e.g., `1.0` = ≤ your ships)
> (A decimal number)
__Range Options:__
> `[-s warRange]` - [Double](arguments#double)
> Score range window for war targets relative to your score
> (A decimal number)
__Display Options:__
> `[-d resultsInDm]` - [boolean](arguments#boolean)
> Send results via direct message instead of channel

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /war find enemy
Find a war target that you can hit
Defaults to `enemies` coalition

**Arguments:**

`[targets=~enemies]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
__Output Options:__
> `[numResults=8]` - [int](arguments#int)
> Number of results to return
> Defaults to 8
> (A whole number)
> `[-d resultsInDm]` - [boolean](arguments#boolean)
> Return results in direct message
__Attacker Options:__
> `[-r attackerScore]` - [Double](arguments#double)
> Score to search for targets within war range of
> Defaults to your score
> (A decimal number)
__Filter Options:__
> `[-i includeInactives]` - [boolean](arguments#boolean)
> Include inactive nations in the search
> Defaults to false
> `[-a includeApplicants]` - [boolean](arguments#boolean)
> Include applicants in the search
> Defaults to false
> `[-p onlyPriority]` - [boolean](arguments#boolean)
> Only list targets with offensive wars they are winning
> `[-w onlyWeak]` - [boolean](arguments#boolean)
> Only list targets weaker than you
> `[-e onlyEasy]` - [boolean](arguments#boolean)
> Sort by easiest targets
> `[-c onlyLessCities]` - [boolean](arguments#boolean)
> Only list targets with less cities than you
> `[-s includeStrong]` - [boolean](arguments#boolean)
> Include nations much stronger than you in the search
> Defaults to false

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /war find raid
Find targets to raid
Sorted by best nation loot
Defaults to 7d inactive

**Arguments:**

`[targets]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
__Result Options:__
> `[-r numResults=5]` - [Integer](arguments#integer)
> Number of top targets to return
> (A whole number)
> `[-n nationScore]` - [Double](arguments#double)
> Specify the score range for results
> (A decimal number)
__Filter Options:__
> `[-a activeTimeCutoff]` - [Long\[Timediff\]](arguments#longtimediff)
> Exclude recently active nations (default: 7d)
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)
> `[-w weakground]` - [boolean](arguments#boolean)
> Only include nations with weakther ground than you
> `[-b beigeTurns]` - [Integer](arguments#integer)
> Include nations with a number of beige turns or less
> Also includes nations without beige
> (A whole number)
> `[-v vmTurns]` - [Integer](arguments#integer)
> Include nations with a number of vacation mode turns or less
> Also includes nations without VM
> (A whole number)
> `[-s defensiveSlots]` - [Integer](arguments#integer)
> Only show enemies with a specified number of free defensive slots
> (A whole number)
> `[-d ignoreDNR]` - [boolean](arguments#boolean)
> Bypass do-not-raid settings
> `[-l ignoreBankLoot]` - [boolean](arguments#boolean)
> Do not include potential alliance bank in loot and thus result rankings
> `[-c ignoreCityRevenue]` - [boolean](arguments#boolean)
> Do not include potential city revenue in loot and thus result rankings

**Permission:**
- [Role(MEMBER/APPLICANT, any)](permissions#role)

---

## /war find treasure
Find nations in war range that have a treasure

**Arguments:**

`[-r onlyWeaker]` - [boolean](arguments#boolean)
Only list enemies with less ground than you
`[-d ignoreDNR]` - [boolean](arguments#boolean)
Ignore the do not raid settings for this server
`[-n numResults=5]` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /war find unblockade
Find nations blockading your allies
Allies with requests to have their blockade lifted are prioritized

**Arguments:**

`[allies]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The nations to check for blockades
(A comma separated list of nations, alliances and filters)
`[targets=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The list of enemies to check blockading
Defaults to all nations
(A comma separated list of nations, alliances and filters)
`[-s myShips]` - [Integer](arguments#integer)
The number of ships used to break the blockade
Defaults to your current number of ships
(A whole number)
`[-r numResults=5]` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /war find unprotected
Find nations who aren't protected, or are in an alliance unable to provide suitable counters
Not suitable if you have no military

**Arguments:**

`<targets>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-r numResults=10]` - [Integer](arguments#integer)
A whole number
`[-d ignoreDNR]` - [boolean](arguments#boolean)
Ignore the configured Do Not Raid list
`[-a includeAllies]` - [boolean](arguments#boolean)
Include allies for finding suitable counters
`[-n nationsToBlitzWith]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The nations attacking
Defaults to your nation
(A comma separated list of nations, alliances and filters)
`[-s maxRelativeTargetStrength=1.2]` - [Double](arguments#double)
The maximum allowed military strength of the target nation relative to you
(A decimal number)
`[-c maxRelativeCounterStrength=1.2]` - [Double](arguments#double)
The maximum allowed military strength of counters relative to you
(A decimal number)
`[-w withinAllAttackersRange]` - [boolean](arguments#boolean)
Only list targets within range of ALL attackers
`[-o ignoreODP]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /war range
`This command is public`

Get the war and spy range for a nation score

**Arguments:**

`<score>` - [double](arguments#double)
A decimal number

---

## /war room create
Create a war room
Add `-p` to ping users that are added
Add `-a` to skip adding users
Add `-f` to force create channels (if checks fail)
Add `-m` to send standard counter messages

**Arguments:**

`<enemy>` - [DBNation](arguments#dbnation)
nation id, name or url
`<attackers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Nations to counter with
Default: This guild's alliance nations
(A comma separated list of nations, alliances and filters)
`[max=3]` - [int](arguments#int)
Max number of nations to counter with
(A whole number)
`[-f force]` - [boolean](arguments#boolean)
`[-w excludeWeakAttackers]` - [boolean](arguments#boolean)
Remove countering nations weaker than the enemy
`[-d requireDiscord]` - [boolean](arguments#boolean)
Remove countering nations NOT registered with Locutus
`[-o allowAttackersWithMaxOffensives]` - [boolean](arguments#boolean)
Show counters from nations at max offensive wars
i.e. They can counter when they finish a war
`[-p pingMembers]` - [boolean](arguments#boolean)
Ping the countering nations on discord
`[-a skipAddMembers]` - [boolean](arguments#boolean)
Do not add countering nations to a war room for the enemy
`[-m sendMail]` - [boolean](arguments#boolean)
Send counter message ingame to the nations countering

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war room delete_for_enemies
Delete war rooms against the enemies specified

**Arguments:**

`<enemy_rooms>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war room delete_planning
Delete planning war rooms with no participants

`This command has no arguments`


**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war room from_sheet
Create war rooms from a blitz sheet

**Arguments:**

`<blitzSheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[customMessage]` - [String](arguments#string)
Custom message to send in each created war room
(A single line of text)
`[-c addCounterMessage]` - [boolean](arguments#boolean)
If the default counter message should be sent
`[-p ping]` - [boolean](arguments#boolean)
If the added member should be pinged in the channel
`[-m addMember]` - [boolean](arguments#boolean)
If the member should be added to the war room
`[-a allowedNations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The nations from the blitz sheet to create war rooms for
Defaults to everyone
(A comma separated list of nations, alliances and filters)
`[-h headerRow]` - [Integer](arguments#integer)
The row the blitz sheet header is one
Defaults to first row
(A whole number)
`[-l useLeader]` - [boolean](arguments#boolean)
Parse nation leader instead of nation name
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war room list
`This command is public`

List war rooms for an ally or enemy

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /war room pin
Update the pin in the current war room channel

`This command has no arguments`


**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /war room purge
Force a fetch and update of war rooms for each guild

**Arguments:**

`[-c channel]` - [MessageChannel](arguments#messagechannel)
Only delete a single channel
(A discord channel name or mention)

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war room setCategory
Run this command in a war room to assign it to a category
`/war room setcategory category:raid`

**Arguments:**

`<category>` - [Category](arguments#category)
The category to move this channel to
(A discord category name or mention)

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war room sort
Sorts the war rooms into the correct discord category
e.g. `warcat-c1-10`

`This command has no arguments`


**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war sheet ReimburseByNation
`This command is public`

Generate csv of war cost by nation between alliances (for reimbursement)
Filters out wars where nations did not perform actions

**Arguments:**

`<allies>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
The alliances with nations you want to reimburse
(A comma separated list of alliances)
`<enemies>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
The enemies during the conflict
(A comma separated list of alliances)
`<cutoff>` - [long\[Timestamp\]](arguments#longtimestamp)
Starting time of the conflict
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`<removeWarsWithNoDefenderActions>` - [boolean](arguments#boolean)
If wars with no actions by the defender should NOT be reimbursed

---

## /war sheet blitzSheet
Generates a a blitz sheet
A blitz sheet contains a list of defenders (left column) and auto assigns attackers (right columns)
Note: If the blitz sheet generated has a lot of city updeclares or unslotted enemies it is recommended to go through and remove low priority defenders
- Low priority could be enemies without a recent offensive war, inactive, low military, or poor activity
- Example defNations: `~enemies,#position>1,#active_m<4880,#dayssincelastoffensive>200,#dayssince3consecutivelogins>120,#aircraftpct<0.8,#tankpct<=0.6`Note: To avoid updeclares enable `onlyEasyTargets`

**Arguments:**

__Attacker Nations:__
> `<attNations>` - [NationList](arguments#nationlist)
> Nations that should be used for the attackers
> It is recommended to use a google sheet of the attackers available
> (A comma separated list of nations, alliances and filters)
> `<defNations>` - [NationList](arguments#nationlist)
> Nations that should be used for the defenders
> It is recommended to use a google sheet of the priority defenders (unless you are sure you can hit every nation)
> (A comma separated list of nations, alliances and filters)
__Defender Nations:__
> `[maxOff=3]` - [int](arguments#int)
> How many offensive slots a nation can have (defaults to 3)
> (A whole number)
> `[sameAAPriority=0]` - [double](arguments#double)
> Value between 0 and 1 to prioritize assigning a target to nations in the same alliance
> Default: 0
> (A decimal number)
> `[sameActivityPriority=0]` - [double](arguments#double)
> Value between 0 and 1 to prioritize assigning targets to nations with similar activity patterns
> Recommended not to use if you know who is attacking
> (A decimal number)
> `[turn=-1]` - [int](arguments#int)
> The turn in the day (between 0 and 11) when you expect the blitz to happen
> (A whole number)
__Offensive Slot Settings:__
> `[attActivity=0]` - [double](arguments#double)
> A value between 0 and 1 to filter out attackers below this level of daily activity (default: 0, which is 0%)
> Recommend using if you did not provide a sheet of attackers
> (A decimal number)
> `[defActivity=0]` - [double](arguments#double)
> A value between 0 and 1 to filter out defenders below this level of activity (default: 0)
> Recommend using if you did not provide a sheet of defenders
> (A decimal number)
__Activity Filters:__
> `[-w processActiveWars=true]` - [boolean](arguments#boolean)
> Factor in existing wars of attackers and defenders
> i.e. To determine slots available and nation strength
> `[-e onlyEasyTargets]` - [boolean](arguments#boolean)
> Only assign down declares
__Target Ratios:__
> `[-c maxCityRatio]` - [Double](arguments#double)
> Maximum ratio of defender cities to attacker
> e.g. A value of 1.5 means defenders can have 1.5x more cities than the attacker
> (A decimal number)
> `[-g maxGroundRatio]` - [Double](arguments#double)
> Maximum ratio of defender ground strength to attacker
> e.g. A value of 1.5 means defenders can have 1.5x more ground strength than the attacker
> (A decimal number)
> `[-a maxAirRatio]` - [Double](arguments#double)
> Maximum ratio of defender aircraft to attacker
> e.g. A value of 1.5 means defenders can have 1.5x more aircraft than the attacker
> (A decimal number)
__Spreadsheet Options:__
> `[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
> The spreadsheet to use for the blitz sheet
> (A google spreadsheet id or url
> For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use)

**Permission:**
- [Role(MEMBER, onlyInGuildAlliance)](permissions#role)

---

## /war sheet raid
Generate a sheet of raid targets

**Arguments:**

`<attackers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<targets>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[-i includeInactiveAttackers]` - [boolean](arguments#boolean)
`[-a includeApplicantAttackers]` - [boolean](arguments#boolean)
`[-b includeBeigeAttackers]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war sheet validate
Run checks on nations in a blitz sheet
- In range of their blitz targets- Still in the alliance- Have no more than the provided number of offensive wars
Sheet columns: `nation`, `att1`, `att1`, `att3`

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[maxWars=3]` - [int](arguments#int)
Max wars per attacker
(A whole number)
`[nationsFilter=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Only allow attacking these nations
(A comma separated list of nations, alliances and filters)
`[attackerFilter]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-l useLeader]` - [boolean](arguments#boolean)
Parse nation leader instead of nation name
`[-h headerRow]` - [Integer](arguments#integer)
Which row of the sheet has the header
Default: 1st row
(A whole number)

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /web
`This command is public`

Get the login code for the web interface

`This command has no arguments`


---

## /who
`This command is public`

Get detailed information about a nation
Nation argument can be nation name, id, link, or discord tag
e.g. `/who @borg`

**Arguments:**

`<nationOrAlliances>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
The nations to get info about
(A comma separated list of nations and alliances)
`[sortBy]` - [NationAttributeDouble](arguments#nationattributedouble)
Sort any listed nations by this attribute
(A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>)
`[-l list]` - [boolean](arguments#boolean)
List the nations instead of just providing a summary
`[-a listAlliances]` - [boolean](arguments#boolean)
List the alliances of the provided nation
`[-r listRawUserIds]` - [boolean](arguments#boolean)
List the discord user ids of each nation
`[-m listMentions]` - [boolean](arguments#boolean)
List the discord user mentions of each nation
`[-i listInfo]` - [boolean](arguments#boolean)
List paginated info of each nation
`[-c listChannels]` - [boolean](arguments#boolean)
List all interview channels of each nation
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-p page]` - [Integer](arguments#integer)
A whole number

---