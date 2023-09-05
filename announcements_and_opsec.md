This bot has tools for bulk communication, and for tracking leaks.
- Bulk mail players using placeholders for names and other nation attributes
- Create announcements, in-game mail, discord embeds, direct messages and invites that are unique to each user
- Use Optical Character Recognition (OCR) to parse screenshots,
- Search for matching or similar messages or invites

# Prerequisite settings

Set your alliance and api key

| :books:  Your alliance id |
|-|

<details><summary><bold><kbd>/settings_default registeralliance</kbd><br></bold></summary>Your alliance id

**Arguments:**

`<alliances>` - [Set<DBAlliance>](https://t.ly/maKT#setdballiance)

> A comma separated list of alliances

</details>

| :books:  API key found at the bottom of: <https://politicsandwar.com/account/>... |
|-|

<details><summary><bold><kbd>/settings_default registerapikey</kbd><br></bold></summary>API key found at the bottom of: <https://politicsandwar.com/account/>
Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)
Needed for alliance functions and information access, such as calculating resource dispersal, sending mail
![Api Key Example](https://cdn.discordapp.com/attachments/672310912090243092/1143703860481904691/AAAetVInX_AQsRH_PbhSwx7dANRzZ31ykmtLfBdS0-paNiZN1xt36VWmClVeuhc4FwlpP7gaeNGk_jrfV24mgYUyz3AxTPY6ljLZZKGn1YkE_6vbRztKs512.png)

**Arguments:**

`<apiKeys>` - [List<String>[TextArea]](https://t.ly/maKT#liststringtextarea)

> Multiple words or text separated by spaces
> Use quotes for multi-word arguments

</details>

Set a role for who can use the mail commands

`/role setalias locutusrole: MAIL discordrole: @discordRole`

# Bulk mail

| :books:  Send in-game mail to a list of nations... |
|-|

<details><summary><bold><kbd>/mail send</kbd><br></bold></summary>Send in-game mail to a list of nations
Supports subject and body nation placeholders
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
Append the channel id to the subject to direct responses there:
`Hello Nation/12345678910`
(Note: DM Borg to setup mail responses)

**Arguments:**

`<nations>` - [Set<DBNation>](https://t.ly/maKT#setdbnation)

> A comma separated list of nations, alliances and filters

`<subject>` - [String](https://t.ly/maKT#string)

> A single line of text

`<message>` - [String[TextArea]](https://t.ly/maKT#stringtextarea)

`[-f confirm]` - [boolean](https://t.ly/maKT#boolean)

`[-l sendFromGuildAccount]` - [boolean](https://t.ly/maKT#boolean)

> Send from the api key registered to the guild

`[-a apiKey]` - [String](https://t.ly/maKT#string)

> The api key to use to send the mail
> (A single line of text)

</details>

# Reply to messages

| :books:  Reply to an in-game mail message... |
|-|

<details><summary><bold><kbd>/mail reply</kbd><br></bold></summary>Reply to an in-game mail message
Supports subject and body nation placeholders
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>

**Arguments:**

`<receiver>` - [DBNation](https://t.ly/maKT#dbnation)

> The nation you are replying to
> (nation id, name or url)

`<url>` - [String](https://t.ly/maKT#string)

> The url of the mail
> (A single line of text)

`<message>` - [String](https://t.ly/maKT#string)

> A single line of text

`[-s sender]` - [DBNation](https://t.ly/maKT#dbnation)

> The account to reply with
> Must be the same account that received the mail
> (nation id, name or url)

</details>

# Mail command results

| :books:  Bulk send the result of a bot command to a list of nations in your alliance... |
|-|

<details><summary><bold><kbd>/mail command</kbd><br></bold></summary>Bulk send the result of a bot command to a list of nations in your alliance
The command will run as each user
Nations which are not registered or lack permission to use a command will result in an error
It is recommended to review the output sheet before confirming and sending the results

**Arguments:**

`<nations>` - [Set<DBNation>](https://t.ly/maKT#setdbnation)

> Nations to mail command results to
> (A comma separated list of nations, alliances and filters)

`<subject>` - [String](https://t.ly/maKT#string)

> A single line of text

`<command>` - [String](https://t.ly/maKT#string)

> The locutus command to run
> (A single line of text)

`<body>` - [String[TextArea]](https://t.ly/maKT#stringtextarea)

> Message to send along with the command result
> (A single line of text)

`[-s sheet]` - [SpreadSheet](https://t.ly/maKT#spreadsheet)

> A google spreadsheet id or url

</details>

# Mail a google spreadsheet

| :books:  Bulk send in-game mail from a google sheet... |
|-|

<details><summary><bold><kbd>/mail sheet</kbd><br></bold></summary>Bulk send in-game mail from a google sheet
Columns: `nation`, `subject`, `body`
Other bulk mail commands forward to this command

**Arguments:**

`<sheet>` - [SpreadSheet](https://t.ly/maKT#spreadsheet)

> A google spreadsheet id or url

`[-f confirm]` - [boolean](https://t.ly/maKT#boolean)

</details>

# Sending unique announcements

Supports sending dms, mail and clickable discord embeds

| :books:  Send an announcement to multiple nations, with random variations for each receiver |
|-|

<details><summary><bold><kbd>/announcement create</kbd><br></bold></summary>Send an announcement to multiple nations, with random variations for each receiver


**Arguments:**

`<sendTo>` - [NationList](https://t.ly/maKT#nationlist)

> A comma separated list of nations, alliances and filters

`<subject>` - [String](https://t.ly/maKT#string)

> The subject used for sending an in-game mail if a discord direct message fails
> (A single line of text)

`<announcement>` - [String[TextArea]](https://t.ly/maKT#stringtextarea)

> The message you want to send
> (A single line of text)

`<replacements>` - [String[TextArea]](https://t.ly/maKT#stringtextarea)

> Lines of replacement words or phrases, separated by `|` for each variation
> Add multiple lines for each replacement you want
> (A single line of text)

`[-c channel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> The channel to post the announcement to (must be same server)
> (A discord channel name or mention)

`[-b bottomText]` - [String](https://t.ly/maKT#string)

> The text to post in the channel below the hidden announcement (e.g. mentions)
> (A single line of text)

`[-v requiredVariation=0]` - [Integer](https://t.ly/maKT#integer)

> The required number of differences between each message
> (A whole number)

`[-r requiredDepth=0]` - [Integer](https://t.ly/maKT#integer)

> The required depth of changes from the original message
> (A whole number)

`[-s seed]` - [Long](https://t.ly/maKT#long)

> Variation seed. The same seed will produce the same variations, otherwise results are random
> (A whole number)

`[-m sendMail]` - [boolean](https://t.ly/maKT#boolean)

> If messages are sent in-game

`[-d sendDM]` - [boolean](https://t.ly/maKT#boolean)

> If messages are sent via discord direct message

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

# Sending unique invites

| :books:  Get the invite for the linked milcom server |
|-|

<details><summary><bold><kbd>/announcement invite</kbd><br></bold></summary>Get the invite for the linked milcom server

**Arguments:**

`<message>` - [String](https://t.ly/maKT#string)

> A single line of text

`<inviteTo>` - [Guild](https://t.ly/maKT#guild)

> A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

`[sendTo]` - [NationList](https://t.ly/maKT#nationlist)

> A comma separated list of nations, alliances and filters

`[-e expire]` - [Long[Timediff]](https://t.ly/maKT#longtimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

`[-u maxUsesEach]` - [Integer](https://t.ly/maKT#integer)

> A whole number

`[-d sendDM]` - [boolean](https://t.ly/maKT#boolean)

> Send the invite via discord direct message

`[-m sendMail]` - [boolean](https://t.ly/maKT#boolean)

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

# Converting a screenshot to text

| :books:  Get the text from a discord image... |
|-|

<details><summary><bold><kbd>/announcement ocr</kbd><br></bold></summary>Get the text from a discord image
It is recommended to crop the image first

**Arguments:**

`<discordImageUrl>` - [String](https://t.ly/maKT#string)

> A single line of text

</details>

# Finding a nation from a message or invite

| :books:  Find the announcement closest matching a message |
|-|

<details><summary><bold><kbd>/announcement find</kbd><br></bold></summary>Find the announcement closest matching a message

**Arguments:**

`<announcementId>` - [int](https://t.ly/maKT#int)

> A whole number

`<message>` - [String](https://t.ly/maKT#string)

> A single line of text

</details>

| :books:  Find the announcement for the closest matching invite |
|-|

<details><summary><bold><kbd>/announcement find_invite</kbd><br></bold></summary>Find the announcement for the closest matching invite

**Arguments:**

`<invite>` - [String](https://t.ly/maKT#string)

> A single line of text

</details>

# Other announcement commands

| :books:  Set the archive status of the bot's announcement |
|-|

<details><summary><bold><kbd>/announcement archive</kbd><br></bold></summary>Set the archive status of the bot's announcement

**Arguments:**

`<announcementId>` - [int](https://t.ly/maKT#int)

> A whole number

`[archive]` - [Boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Mark an announcement by the bot as read/unread |
|-|

<details><summary><bold><kbd>/announcement read</kbd><br></bold></summary>Mark an announcement by the bot as read/unread

**Arguments:**

`<ann_id>` - [int](https://t.ly/maKT#int)

> A whole number

`[markRead]` - [Boolean](https://t.ly/maKT#boolean)

</details>

| :books:  View an announcement you have access to |
|-|

<details><summary><bold><kbd>/announcement view</kbd><br></bold></summary>View an announcement you have access to

**Arguments:**

`<ann_id>` - [int](https://t.ly/maKT#int)

> A whole number

</details>