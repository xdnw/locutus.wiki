# Reporting overview

The goal of the report system is for alliances and player corps to report and access accurate information about problematic behavior of a user/nation.


# What can be reported

If someone is breaking game rules, create a report on the P&W discord, or forums
- <https://discord.gg/H9XnGxc>
- <https://forum.politicsandwar.com/index.php?/forum/133-game-reports/>

If there is a violation of discord terms of service, report to discord:
- <https://discord.com/safety/360044103651-reporting-abusive-behavior-to-discord>

You can additionally report the above to the bot, however reports are solely informational, and will not result in administrative action.
Please refrain from reporting normal game politics and declarations of war, as these are not reportable offenses.

The following are reportable offenses:

- `MULTI`: Suspected or confirmed multi boxing, where a user controls or accesses multiple nations simultaneously
- `REROLL`: Has created a new nation after their previous one has been reset, deleted, banned or forgotten
- `FRAUD`: Deceptive actions such as not paying for an agreed trade or service, investment frauds such as ponzi schemes, embezzlement of funds, selling worthless services, fake lotteries, auctions, charity appeals
- `BANK_DEFAULT`: When a player defaults on their financial commitments or obligations such as loans or trade agreements
- `COUPING`: A player attempting to overthrow or seize control of an alliance or bank
- `THREATS_COERCION`: Threatening action which violates the sovereignty of a nation or alliance unless demands are met. This can include alliance disbandment, subjugation, forced merges, permanent war. Reparations and peace negotiations for a war are not considered notable threats or coercion.
- `LEAKING`: when a player is suspected of sharing sensitive or confidential in-game information with unauthorized individuals or groups. This can include revealing military plans, alliance strategies, or private announcements.
- `DEFAMATION`: When a player engages in false or damaging statements about another player or alliance with the intent to harm their reputation
- `SPAMMING`: when a player excessively and repeatedly posts the same or similar content in game or on a discord server. 
- `IMPERSONATING`: When a player is pretending to be someone else, either by adopting their identity or by falsely claiming to represent another user, alliance or group.
- `PHISHING`: When a player attempts to deceive others by creating fake pages, messages, or communications that appear legitimate but are designed to access sensitive information.
- `BEHAVIOR_OOC`: This report is for out-of-character (OOC) actions such as racism, harassment, doxxing, and other behaviors that are not related to in-game actions but instead involve real-world misconduct.

# Creating and editing a report

| :books:  Report a nation or user's game behavior to the bot for things such as fraud... |
|-|

<details><summary><bold><kbd>/report add</kbd><br></bold></summary>Report a nation or user's game behavior to the bot for things such as fraud
Note: Submitting spam or maliciously false reports may result in being locked out of reporting commands

**Arguments:**

`<type>` - [ReportType](https://t.ly/maKT#reporttype)

`<message>` - [String[TextArea]](https://t.ly/maKT#stringtextarea)

> Description of report
> (A single line of text)

`[nation]` - [DBNation](https://t.ly/maKT#dbnation)

> Nation to report
> (nation id, name or url)

`[discord_user_id]` - [Long](https://t.ly/maKT#long)

> Discord user to report
> (A whole number)

`[-i imageEvidenceUrl]` - [String](https://t.ly/maKT#string)

> Image evidence of report
> (A single line of text)

`[-p forum_post]` - [String](https://t.ly/maKT#string)

> Link to relevant forum post
> (A single line of text)

`[-m news_post]` - [String](https://t.ly/maKT#string)

> Link to relevant news post
> (A single line of text)

`[-u updateReport]` - [Report](https://t.ly/maKT#report)

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Remove a report of a nation or user |
|-|

<details><summary><bold><kbd>/report remove</kbd><br></bold></summary>Remove a report of a nation or user

**Arguments:**

`<report>` - [Report[ReportPerms]](https://t.ly/maKT#reportreportperms)

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Add a short comment to a report |
|-|

<details><summary><bold><kbd>/report comment add</kbd><br></bold></summary>Add a short comment to a report

**Arguments:**

`<report>` - [Report](https://t.ly/maKT#report)

`<comment>` - [String](https://t.ly/maKT#string)

> A single line of text

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Remove a comment on a report |
|-|

<details><summary><bold><kbd>/report comment delete</kbd><br></bold></summary>Remove a comment on a report

**Arguments:**

`<report>` - [Report[ReportPerms]](https://t.ly/maKT#reportreportperms)

`[nationCommenting]` - [DBNation](https://t.ly/maKT#dbnation)

> nation id, name or url

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>



# Viewing reports

| :books:  Show an analysis of a nation's risk factors including: Reports, loans, discord & game bans, money trades and proximity with blacklisted nations, multi info, user account age, inactivity predictors |
|-|

<details><summary><bold><kbd>/report analyze</kbd><br></bold></summary>Show an analysis of a nation's risk factors including: Reports, loans, discord & game bans, money trades and proximity with blacklisted nations, multi info, user account age, inactivity predictors

**Arguments:**

`<nation>` - [DBNation](https://t.ly/maKT#dbnation)

> nation id, name or url

</details>

| :books:  List all reports about or submitted by a nation or user |
|-|

<details><summary><bold><kbd>/report search</kbd><br></bold></summary>List all reports about or submitted by a nation or user

**Arguments:**

`[-n nationIdReported]` - [Integer](https://t.ly/maKT#integer)

> A whole number

`[-d userIdReported]` - [Long](https://t.ly/maKT#long)

`[-i reportingNation]` - [Integer](https://t.ly/maKT#integer)

`[-u reportingUser]` - [Long](https://t.ly/maKT#long)

</details>

| :books:  View a report and its comments |
|-|

<details><summary><bold><kbd>/report show</kbd><br></bold></summary>View a report and its comments

**Arguments:**

`<report>` - [Report](https://t.ly/maKT#report)

</details>

| :books:  View the list of bans for a nation id |
|-|

<details><summary><bold><kbd>/nation list bans</kbd><br></bold></summary>View the list of bans for a nation id

**Arguments:**

`<nationId>` - [int](https://t.ly/maKT#int)

> A whole number

</details>

| :books:  Generate a sheet of all the community reports for players |
|-|

<details><summary><bold><kbd>/report sheet generate</kbd><br></bold></summary>Generate a sheet of all the community reports for players

**Arguments:**

`[-s sheet]` - [SpreadSheet](https://t.ly/maKT#spreadsheet)

> A google spreadsheet id or url

</details>

| :books:  The channel to receive alerts when any nation or user is reported to the bot... |
|-|

<details><summary><bold><kbd>/settings_orbis_alerts report_alert_channel</kbd><br></bold></summary>The channel to receive alerts when any nation or user is reported to the bot
See </report add:1141362798606176256>

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

# A report of me is false or no longer valid

You can add a comment to your report, which may result in a review

| :books:  Add a short comment to a report |
|-|

<details><summary><bold><kbd>/report comment add</kbd><br></bold></summary>Add a short comment to a report

**Arguments:**

`<report>` - [Report](https://t.ly/maKT#report)

`<comment>` - [String](https://t.ly/maKT#string)

> A single line of text

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

Alternatively, you can join the Locutus server and create a ticket

- <https://discord.gg/cUuskPDrB7>

# I've been banned from creating reports

This is likely due to reporting false information or misusing the report system.
Create a ticket in the Locutus server to appeal the ban
- <https://discord.gg/cUuskPDrB7>

# I would like to help verify reports

Join the Locutus server and create a ticket to request the IA role
- <https://discord.gg/cUuskPDrB7>


# Administrating reports (Locutus server only)

| :books:  Approv a report for a nation or user |
|-|

<details><summary><bold><kbd>/report approve</kbd><br></bold></summary>Approv a report for a nation or user

**Arguments:**

`<report>` - [Report[ReportPerms]](https://t.ly/maKT#reportreportperms)

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Mass delete reports about or submitted by a user or nation |
|-|

<details><summary><bold><kbd>/report purge</kbd><br></bold></summary>Mass delete reports about or submitted by a user or nation

**Arguments:**

`[-n nationIdReported]` - [Integer](https://t.ly/maKT#integer)

> A whole number

`[-d userIdReported]` - [Long](https://t.ly/maKT#long)

`[-i reportingNation]` - [Integer](https://t.ly/maKT#integer)

`[-u reportingUser]` - [Long](https://t.ly/maKT#long)

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Ban a nation from submitting new reports... |
|-|

<details><summary><bold><kbd>/report ban</kbd><br></bold></summary>Ban a nation from submitting new reports
Reports they have already submitted will remain
Use the purge command to delete existing reports

**Arguments:**

`<nation>` - [DBNation](https://t.ly/maKT#dbnation)

> nation id, name or url

`<timestamp>` - [long[Timestamp]](https://t.ly/maKT#longtimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`<reason>` - [String](https://t.ly/maKT#string)

> A single line of text

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Remove a ban on a nation submitting new reports |
|-|

<details><summary><bold><kbd>/report unban</kbd><br></bold></summary>Remove a ban on a nation submitting new reports

**Arguments:**

`<nation>` - [DBNation](https://t.ly/maKT#dbnation)

> nation id, name or url

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Import the legacy sheet of reports from a google sheet... |
|-|

<details><summary><bold><kbd>/report upload legacy_reports</kbd><br></bold></summary>Import the legacy sheet of reports from a google sheet
Expects the columns: `Discord ID`, `Nation ID`, `Reason`, `Reporting Entity`

**Arguments:**

`<sheet>` - [SpreadSheet](https://t.ly/maKT#spreadsheet)

> A google spreadsheet id or url

</details>

| :books:  Generate a sheet of all the community reports for players |
|-|

<details><summary><bold><kbd>/report sheet generate</kbd><br></bold></summary>Generate a sheet of all the community reports for players

**Arguments:**

`[-s sheet]` - [SpreadSheet](https://t.ly/maKT#spreadsheet)

> A google spreadsheet id or url

</details>