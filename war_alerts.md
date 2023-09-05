Create and configure alerts for:
- War declarations
- War status updates
- Espionage
- Target availability
- Militarization
- Activity

# Prerequisites

Register your alliance

`/settings_default registeralliance alliances: `

# War Declarations

## Defensive Wars

> [!NOTE]
>The #channel to receive alerts for defensive wars
> Members and `MILCOM are pinged for defensive wars
> To set the `MILCOM` role, see: `/role setalias locutusrole: MILCOM discordrole: `

<details><summary><bold><kbd>/settings_war_alerts defense_war_channel</kbd><br></bold></summary>The #channel to receive alerts for defensive wars
Members and `MILCOM are pinged for defensive wars
To set the `MILCOM` role, see: `/role setalias locutusrole: MILCOM discordrole: `

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

### Configure defensive wars

Set the milcom role to ping

`/role setalias locutusrole: MILCOM discordrole: @milcom`


---


> [!NOTE]
>A nation filter to apply to limit what wars milcom gets pinged for. 

<details><summary><bold><kbd>/settings_war_alerts mention_milcom_filter</kbd><br></bold></summary>A nation filter to apply to limit what wars milcom gets pinged for. 

**Arguments:**

`<value>` - [NationFilter](https://t.ly/maKT#nationfilter)

> A comma separated list of filters (can include nations and alliances)

</details>

> [!NOTE]
>Whether to show defensive war alerts for allies (true/false)

<details><summary><bold><kbd>/settings_war_alerts show_ally_defensive_wars</kbd><br></bold></summary>Whether to show defensive war alerts for allies (true/false)

**Arguments:**

`<enabled>` - [boolean](https://t.ly/maKT#boolean)

</details>

> [!NOTE]
>Whether to do war alerts for offshore alliances

<details><summary><bold><kbd>/settings_war_alerts war_alert_for_offshores</kbd><br></bold></summary>Whether to do war alerts for offshore alliances

**Arguments:**

`<enabled>` - [boolean](https://t.ly/maKT#boolean)

</details>

> [!NOTE]
>Whether to hide war alerts for applicants

<details><summary><bold><kbd>/settings_war_alerts hide_applicant_wars</kbd><br></bold></summary>Whether to hide war alerts for applicants

**Arguments:**

`<value>` - [boolean](https://t.ly/maKT#boolean)

</details>

## Offensive wars

> [!NOTE]
>The #channel to receive alerts for offensive wars
> Members and `FOREIGN_AFFAIRS` role are pinged for Do Not Raid (DNR) violations
> To set the `FOREIGN_AFFAIRS` role, see: `/role setalias locutusrole: FOREIGN_AFFAIRS discordrole: `
> Wars against inactive nones do not create alerts

<details><summary><bold><kbd>/settings_war_alerts offensive_war_channel</kbd><br></bold></summary>The #channel to receive alerts for offensive wars
Members and `FOREIGN_AFFAIRS` role are pinged for Do Not Raid (DNR) violations
To set the `FOREIGN_AFFAIRS` role, see: `/role setalias locutusrole: FOREIGN_AFFAIRS discordrole: `
Wars against inactive nones do not create alerts

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

### Configure offensive wars

Ping the foreign affairs role when there is a [Locutus/Wiki/do_not_raid](../wiki/do_not_raid) violation

`/role setalias locutusrole: FOREIGN_AFFAIRS discordrole: @foreign_affairs`


---


> [!NOTE]
>Whether to show offensive war alerts for allies (true/false)

<details><summary><bold><kbd>/settings_war_alerts show_ally_offensive_wars</kbd><br></bold></summary>Whether to show offensive war alerts for allies (true/false)

**Arguments:**

`<enabled>` - [boolean](https://t.ly/maKT#boolean)

</details>

# War Status Updates

## Peace

> [!NOTE]
>The #channel to receive alerts for changes to any war peace offers

<details><summary><bold><kbd>/settings_war_alerts war_peace_alerts</kbd><br></bold></summary>The #channel to receive alerts for changes to any war peace offers

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

## Win/Lose

> [!NOTE]
>The #channel to post wars when our side loses a war

<details><summary><bold><kbd>/settings_war_alerts lost_war_channel</kbd><br></bold></summary>The #channel to post wars when our side loses a war

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

> [!NOTE]
>The #channel to post wars when our side wins a war (only includes actives)

<details><summary><bold><kbd>/settings_war_alerts won_war_channel</kbd><br></bold></summary>The #channel to post wars when our side wins a war (only includes actives)

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

## Blockade

See: [Locutus/Wiki/blockade_tools](../wiki/blockade_tools)

# Espionage

> [!NOTE]
>API key found at the bottom of: <https://politicsandwar.com/account/>
> Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)
> Needed for alliance functions and information access, such as calculating resource dispersal, sending mail
> ![Api Key Example](https://cdn.discordapp.com/attachments/672310912090243092/1143703860481904691/AAAetVInX_AQsRH_PbhSwx7dANRzZ31ykmtLfBdS0-paNiZN1xt36VWmClVeuhc4FwlpP7gaeNGk_jrfV24mgYUyz3AxTPY6ljLZZKGn1YkE_6vbRztKs512.png)

<details><summary><bold><kbd>/settings_default registerapikey</kbd><br></bold></summary>API key found at the bottom of: <https://politicsandwar.com/account/>
Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)
Needed for alliance functions and information access, such as calculating resource dispersal, sending mail
![Api Key Example](https://cdn.discordapp.com/attachments/672310912090243092/1143703860481904691/AAAetVInX_AQsRH_PbhSwx7dANRzZ31ykmtLfBdS0-paNiZN1xt36VWmClVeuhc4FwlpP7gaeNGk_jrfV24mgYUyz3AxTPY6ljLZZKGn1YkE_6vbRztKs512.png)

**Arguments:**

`<apiKeys>` - [List<String>[TextArea]](https://t.ly/maKT#liststringtextarea)

> Multiple words or text separated by spaces
> Use quotes for multi-word arguments

</details>

> [!NOTE]
>The channel to get alerts when a member has their units spied successfully

<details><summary><bold><kbd>/settings_war_alerts espionage_alert_channel</kbd><br></bold></summary>The channel to get alerts when a member has their units spied successfully

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

# Target alerts

## Enemy Leaving Beige Alerts

> [!NOTE]
>The #channel to receive alerts when an enemy nation leaves beige

<details><summary><bold><kbd>/settings_beige_alerts enemy_alert_channel</kbd><br></bold></summary>The #channel to receive alerts when an enemy nation leaves beige

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

> [!NOTE]
>The mode for the enemy alert channel to determine what alerts are posted and who is pinged
> Options:
> - PING_USERS_IN_RANGE
> - PING_ROLE_IN_RANGE
> - PING_ROLE_ALL

<details><summary><bold><kbd>/settings_beige_alerts enemy_alert_channel_mode</kbd><br></bold></summary>The mode for the enemy alert channel to determine what alerts are posted and who is pinged
Options:
- PING_USERS_IN_RANGE
- PING_ROLE_IN_RANGE
- PING_ROLE_ALL

**Arguments:**

`<mode>` - [EnemyAlertChannelMode](https://t.ly/maKT#enemyalertchannelmode)

> An alert mode for the ENEMY_ALERT_CHANNEL when enemies leave beige

</details>

> [!NOTE]
>A filter for enemies to alert on when they leave beige
> Defaults to `#active_m<7200` (active in the past 5 days)

<details><summary><bold><kbd>/settings_beige_alerts enemy_alert_filter</kbd><br></bold></summary>A filter for enemies to alert on when they leave beige
Defaults to `#active_m<7200` (active in the past 5 days)

**Arguments:**

`<filter>` - [NationFilter](https://t.ly/maKT#nationfilter)

> A comma separated list of filters (can include nations and alliances)

</details>

To opt out of enemy alerts:

`/alerts enemy optout`

## Raiding Beige Alerts (raid targets)

`/role setalias locutusrole: BEIGE_ALERT discordrole: @member`

> [!NOTE]
>The #channel to receive alerts when a raid target leaves beige.
> `/role setalias locutusrole: BEIGE_ALERT` must also be set and have members in range

<details><summary><bold><kbd>/settings_beige_alerts beige_alert_channel</kbd><br></bold></summary>The #channel to receive alerts when a raid target leaves beige.
`/role setalias locutusrole: BEIGE_ALERT` must also be set and have members in range

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

> [!NOTE]
>Opt out of beige alerts

<details><summary><bold><kbd>/alerts beige beigealertoptout</kbd><br></bold></summary>Opt out of beige alerts

`This command has no arguments`

</details>

> [!NOTE]
>Set the types of nations to receive automatic beige alerts for

<details><summary><bold><kbd>/alerts beige beigealertmode</kbd><br></bold></summary>Set the types of nations to receive automatic beige alerts for

**Arguments:**

`<mode>` - [BeigeAlertMode](https://t.ly/maKT#beigealertmode)

> A mode for receiving alerts when a nation leaves beige

</details>

> [!NOTE]
>Set a reminder for when a nation leaves beige or VM

<details><summary><bold><kbd>/alerts beige beigealert</kbd><br></bold></summary>Set a reminder for when a nation leaves beige or VM

**Arguments:**

`<targets>` - [Set<DBNation>](https://t.ly/maKT#setdbnation)

> A comma separated list of nations, alliances and filters

`[requiredLoot]` - [Double](https://t.ly/maKT#double)

> Require targets to have at least this much loot
> Resources are valued at weekly market average prices
> (A decimal number)

`[-s allowOutOfScore]` - [boolean](https://t.ly/maKT#boolean)

> Allow targets this much ns below your score range

</details>

> [!NOTE]
>Set the required amount of loot for automatic beige alerts
> Defaults to $15m

<details><summary><bold><kbd>/alerts beige beigealertrequiredloot</kbd><br></bold></summary>Set the required amount of loot for automatic beige alerts
Defaults to $15m

**Arguments:**

`<requiredLoot>` - [double](https://t.ly/maKT#double)

> Require the target to have at least this much estimated loot
> Resources are valued at weekly market average prices
> (A decimal number)

</details>

> [!NOTE]
>Only get the automatic beige alerts if you have the online status on discord
> Note: You will still receive alerts for targets you have subscribed to via `/alerts beige beigereminders`

<details><summary><bold><kbd>/alerts beige beigealertrequiredstatus</kbd><br></bold></summary>Only get the automatic beige alerts if you have the online status on discord
Note: You will still receive alerts for targets you have subscribed to via `/alerts beige beigereminders`

**Arguments:**

`<status>` - [BeigeAlertRequiredStatus](https://t.ly/maKT#beigealertrequiredstatus)

> A discord status for receiving alerts when a nation leaves beige

</details>

> [!NOTE]
>List your current beige reminders

<details><summary><bold><kbd>/alerts beige beigereminders</kbd><br></bold></summary>List your current beige reminders

`This command has no arguments`

</details>

> [!NOTE]
>Remove your beige reminders

<details><summary><bold><kbd>/alerts beige removebeigereminder</kbd><br></bold></summary>Remove your beige reminders

**Arguments:**

`<nationsToRemove>` - [Set<DBNation>](https://t.ly/maKT#setdbnation)

> A comma separated list of nations, alliances and filters

</details>

> [!NOTE]
>Allow receiving automatic beige alerts a certain nation score below your current war range

<details><summary><bold><kbd>/alerts beige setbeigealertscoreleeway</kbd><br></bold></summary>Allow receiving automatic beige alerts a certain nation score below your current war range

**Arguments:**

`<scoreLeeway>` - [double](https://t.ly/maKT#double)

> A decimal number

</details>

### Treasure  alerts

# Militarization

> [!NOTE]
>The #channel to receive alerts for activity (e.g. pre blitz)

<details><summary><bold><kbd>/settings_orbis_alerts activity_alerts</kbd><br></bold></summary>The #channel to receive alerts for activity (e.g. pre blitz)

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

> [!NOTE]
>The #channel to receive alerts when gov members increase MMR (top 80)

<details><summary><bold><kbd>/settings_orbis_alerts orbis_officer_mmr_change_alerts</kbd><br></bold></summary>The #channel to receive alerts when gov members increase MMR (top 80)

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

> [!NOTE]
>The channel to send alerts when alliance ground units increase by 10% or more.
> See also setting `AA_GROUND_TOP_X` and coalition: `GROUND_ALERTS` and role alias: `GROUND_MILITARIZE_ALERT`

<details><summary><bold><kbd>/settings_orbis_alerts aa_ground_unit_alerts</kbd><br></bold></summary>The channel to send alerts when alliance ground units increase by 10% or more.
See also setting `AA_GROUND_TOP_X` and coalition: `GROUND_ALERTS` and role alias: `GROUND_MILITARIZE_ALERT`

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

> [!NOTE]
>Only do alliance ground unit alerts for the top X alliances (by active member score)

<details><summary><bold><kbd>/settings_orbis_alerts aa_ground_top_x</kbd><br></bold></summary>Only do alliance ground unit alerts for the top X alliances (by active member score)

**Arguments:**

`<topX>` - [int](https://t.ly/maKT#int)

> A whole number

</details>

> [!NOTE]
>The #channel to receive alerts when a member in `enemies` coalitions changes MMR

<details><summary><bold><kbd>/settings_war_alerts enemy_mmr_change_alerts</kbd><br></bold></summary>The #channel to receive alerts when a member in `enemies` coalitions changes MMR

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

> [!NOTE]
>The #channel to receive alerts for activity (e.g. pre blitz)

<details><summary><bold><kbd>/settings_orbis_alerts activity_alerts</kbd><br></bold></summary>The #channel to receive alerts for activity (e.g. pre blitz)

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

# Login Alerts

> [!NOTE]
>Get an alert on discord when a target logs in within the next 5 days
> Useful if you want to know when they might defeat you in war or perform an attack

<details><summary><bold><kbd>/alerts login</kbd><br></bold></summary>Get an alert on discord when a target logs in within the next 5 days
Useful if you want to know when they might defeat you in war or perform an attack

**Arguments:**

`<target>` - [DBNation](https://t.ly/maKT#dbnation)

> nation id, name or url

`[-w doNotRequireWar]` - [boolean](https://t.ly/maKT#boolean)

</details>