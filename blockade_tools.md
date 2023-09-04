Post a card to a channel, and optionally ping members or gov when a member is blockaded or unblockaded

# Set the blockade alert channels

### `/settings_war_alerts blockaded_alerts`
The #channel to receive alerts for blockades

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention



---



### `/settings_war_alerts unblockaded_alerts`
The #channel to receive alerts for unblockades

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention



---



# Blockade Roles

Link the blockade alert roles to a discord role (e.g. your member role)

Gets a ping when you are unblockaded: `/role setalias locutusrole: UNBLOCKADED_ALERT discordrole: `

Gets a ping when you are blockaded: `/role setalias locutusrole: BLOCKADED_ALERT discordrole: `

Pings this role when any member is fully unblockaded: `/role setalias locutusrole: UNBLOCKADED_GOV_ROLE_ALERT discordrole: `

Pings this role when any member is fully unblockaded and has an escrow balance: `/role setalias locutusrole: ESCROW_GOV_ALERT discordrole: `

# Member unblockade requests

### `/settings_war_alerts unblockade_requests`
The #channel to receive alerts for unblockade requests

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention



---



### `/war blockade request`
Request your blockade be broken within a specific timeframe
e.g. `/war blockade request diff:4day note:i am low on warchest`

**Arguments:**

`<diff>` - [long[Timediff]](https://t.ly/maKT#longtimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`<note>` - [String[TextArea]](https://t.ly/maKT#stringtextarea)

> A single line of text

`[-f force]` - [boolean](https://t.ly/maKT#boolean)



---



### `/war blockade cancelrequest`
Cancel your requests to have your blockades broken

`This command has no arguments`



---



### `/embed template unblockade_requests`
Blockader Target & Requests discord embed template

**Arguments:**

`[outputChannel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention



---



# Target finder enemies blockading allies

### `/war find unblockade`
Find nations blockading your allies
Allies with requests to have their blockade lifted are prioritized

**Arguments:**

`[allies]` - [Set<DBNation>](https://t.ly/maKT#setdbnation)

> The nations to check for blockades
> (A comma separated list of nations, alliances and filters)

`[targets=*]` - [Set<DBNation>](https://t.ly/maKT#setdbnation)

> The list of enemies to check blockading
> Defaults to all nations
> (A comma separated list of nations, alliances and filters)

`[-s myShips]` - [Integer](https://t.ly/maKT#integer)

> The number of ships used to break the blockade
> Defaults to your current number of ships
> (A whole number)

`[-r numResults=5]` - [Integer](https://t.ly/maKT#integer)

> A whole number



---



# See also

[Locutus/Wiki/Escrow](../wiki/escrow)