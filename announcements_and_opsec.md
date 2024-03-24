This bot has tools for bulk communication, and for tracking leaks.
- Bulk mail players using placeholders for names and other nation attributes
- Create announcements, in-game mail, discord embeds, direct messages and invites that are unique to each user
- Use Optical Character Recognition (OCR) to parse screenshots,
- Search for matching or similar messages or invites

# Prerequisite settings

Set your alliance and api key

| :books:  Your alliance id |
|-|

<details><summary><bold><kbd>/settings_default registeralliance</kbd><br></bold></summary><p>Your alliance id</p><p><strong>Arguments:</strong></p><p><code>&lt;alliances&gt;</code> - [Set](arguments#setdballiance)<br>A comma separated list of alliances</p>

---

</details>

| :books:  API key found at the bottom of: <https://politicsandwar.com/account/>... |
|-|

<details><summary><bold><kbd>/settings_default registerapikey</kbd><br></bold></summary><p>API key found at the bottom of: <a href="https://politicsandwar.com/account/"><a href="https://politicsandwar.com/account/">https://politicsandwar.com/account/</a></a><br>Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)<br>Needed for alliance functions and information access, such as calculating resource dispersal, sending mail<br>![Api Key Example](<a href="https://cdn.discordapp.com/attachments/672310912090243092/1143703860481904691/AAAetVInX_AQsRH_PbhSwx7dANRzZ31ykmtLfBdS0-paNiZN1xt36VWmClVeuhc4FwlpP7gaeNGk_jrfV24mgYUyz3AxTPY6ljLZZKGn1YkE_6vbRztKs512.png">https://cdn.discordapp.com/attachments/672310912090243092/1143703860481904691/AAAetVInX_AQsRH_PbhSwx7dANRzZ31ykmtLfBdS0-paNiZN1xt36VWmClVeuhc4FwlpP7gaeNGk_jrfV24mgYUyz3AxTPY6ljLZZKGn1YkE_6vbRztKs512.png</a>)</p><p><strong>Arguments:</strong></p><p><code>&lt;apiKeys&gt;</code> - [List[TextArea]](arguments#liststringtextarea)<br>Multiple words or text separated by spaces<br>Use quotes for multi-word arguments</p>

---

</details>

Set a role for who can use the mail commands

`/role setalias locutusrole: MAIL discordrole: @discordRole`

# Bulk mail

| :books:  Send in-game mail to a list of nations... |
|-|

<details><summary><bold><kbd>/mail send</kbd><br></bold></summary><p>Send in-game mail to a list of nations<br>Supports subject and body nation placeholders<br>See: <br>Append the channel id to the subject to direct responses there:<br><code>Hello Nation/12345678910</code><br>(Note: DM Borg to setup mail responses)</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [Set](arguments#setdbnation)<br>A comma separated list of nations, alliances and filters<br><code>&lt;subject&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;message&gt;</code> - [String[TextArea]](arguments#stringtextarea)<br><code>[-f confirm]</code> - [boolean](arguments#boolean)<br><code>[-l sendFromGuildAccount]</code> - [boolean](arguments#boolean)<br>Send from the api key registered to the guild<br><code>[-a apiKey]</code> - [String](arguments#string)<br>The api key to use to send the mail<br>(A single line of text)</p>

---

</details>

# Reply to messages

| :books:  Reply to an in-game mail message... |
|-|

<details><summary><bold><kbd>/mail reply</kbd><br></bold></summary><p>Reply to an in-game mail message<br>Supports subject and body nation placeholders<br>See: </p><p><strong>Arguments:</strong></p><p><code>&lt;receiver&gt;</code> - [DBNation](arguments#dbnation)<br>The nation you are replying to<br>(nation id, name or url)<br><code>&lt;url&gt;</code> - [String](arguments#string)<br>The url of the mail<br>(A single line of text)<br><code>&lt;message&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>[-s sender]</code> - [DBNation](arguments#dbnation)<br>The account to reply with<br>Must be the same account that received the mail<br>(nation id, name or url)</p>

---

</details>

# Mail command results

| :books:  Bulk send the result of a bot command to a list of nations in your alliance... |
|-|

<details><summary><bold><kbd>/mail command</kbd><br></bold></summary><p>Bulk send the result of a bot command to a list of nations in your alliance<br>The command will run as each user<br>Nations which are not registered or lack permission to use a command will result in an error<br>It is recommended to review the output sheet before confirming and sending the results</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [Set](arguments#setdbnation)<br>Nations to mail command results to<br>(A comma separated list of nations, alliances and filters)<br><code>&lt;subject&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;command&gt;</code> - [String](arguments#string)<br>The locutus command to run<br>(A single line of text)<br><code>&lt;body&gt;</code> - [String[TextArea]](arguments#stringtextarea)<br>Message to send along with the command result<br>(A single line of text)<br><code>[-s sheet]</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br><code>[-d sendDM]</code> - [boolean](arguments#boolean)<br>Send as a discord direct message<br><code>[-m skipMail]</code> - [boolean](arguments#boolean)<br>Skip sending in-game mail<br>(only valid if <code>sendDM</code> is true)</p>

---

</details>

# Mail a google spreadsheet

| :books:  Bulk send in-game mail from a google sheet... |
|-|

<details><summary><bold><kbd>/mail sheet</kbd><br></bold></summary><p>Bulk send in-game mail from a google sheet<br>Columns: <code>nation</code>, <code>subject</code>, <code>body</code><br>Other bulk mail commands forward to this command</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br><code>[-f force]</code> - [boolean](arguments#boolean)<br><code>[-d dm]</code> - [boolean](arguments#boolean)<br><code>[-m skipMail]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Sending unique announcements

Supports sending dms, mail and clickable discord embeds

| :books:  Send an announcement to multiple nations, with random variations for each receiver |
|-|

<details><summary><bold><kbd>/announcement create</kbd><br></bold></summary><p>Send an announcement to multiple nations, with random variations for each receiver</p><p><strong>Arguments:</strong></p><p><code>&lt;sendTo&gt;</code> - [NationList](arguments#nationlist)<br>A comma separated list of nations, alliances and filters<br><code>&lt;subject&gt;</code> - [String](arguments#string)<br>The subject used for sending an in-game mail if a discord direct message fails<br>(A single line of text)<br><code>&lt;announcement&gt;</code> - [String[TextArea]](arguments#stringtextarea)<br>The message you want to send<br>(A single line of text)<br><code>&lt;replacements&gt;</code> - [String[TextArea]](arguments#stringtextarea)<br>Lines of replacement words or phrases, separated by <code>|</code> for each variation<br>Add multiple lines for each replacement you want<br>(A single line of text)<br><code>[-c channel]</code> - [MessageChannel](arguments#messagechannel)<br>The channel to post the announcement to (must be same server)<br>(A discord channel name or mention)<br><code>[-b bottomText]</code> - [String](arguments#string)<br>The text to post in the channel below the hidden announcement (e.g. mentions)<br>(A single line of text)<br><code>[-v requiredVariation=0]</code> - [Integer](arguments#integer)<br>The required number of differences between each message<br>(A whole number)<br><code>[-r requiredDepth=0]</code> - [Integer](arguments#integer)<br>The required depth of changes from the original message<br>(A whole number)<br><code>[-s seed]</code> - [Long](arguments#long)<br>Variation seed. The same seed will produce the same variations, otherwise results are random<br>(A whole number)<br><code>[-m sendMail]</code> - [boolean](arguments#boolean)<br>If messages are sent in-game<br><code>[-d sendDM]</code> - [boolean](arguments#boolean)<br>If messages are sent via discord direct message<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Sending unique invites

Note: Recommended to use `allowCreation`

| :books:  Create, send and record unique invites to a set of nations... |
|-|

<details><summary><bold><kbd>/announcement invite</kbd><br></bold></summary><p>Create, send and record unique invites to a set of nations<br>The invite can be sent via discord direct message, mail, viewed from an embed, or command<br>If <code>allowCreation</code> is not enabled, only a single invite will be created per nation; invites may expire and no new invites are permitted.</p><p><strong>Arguments:</strong></p><p><code>&lt;message&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;inviteTo&gt;</code> - [Guild](arguments#guild)<br>A discord guild id. See: <br><code>[sendTo]</code> - [NationList](arguments#nationlist)<br>A comma separated list of nations, alliances and filters<br><code>[-e expire]</code> - [Long[Timediff]](arguments#longtimediff)<br>A time difference or unix timestamp which will resolve as a difference relative to the current date<br><code>[-u maxUsesEach]</code> - [Integer](arguments#integer)<br>A whole number<br><code>[-d sendDM]</code> - [boolean](arguments#boolean)<br>Send the invite via discord direct message<br><code>[-m sendMail]</code> - [boolean](arguments#boolean)<br><code>[-c allowCreation]</code> - [boolean](arguments#boolean)<br>Allow creating an invite when any nation matches <code>sendTo</code>, when they don&apos;t already have an invite, or theirs has expired<br>Invites can be created by using viewing the announcement embed or running the announcement view command<br>Defaults to false<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Sending unique documents

| :books:  Create an embed to view a google document for multiple nations, with random variations for each receiver |
|-|

<details><summary><bold><kbd>/announcement document</kbd><br></bold></summary><p>Create an embed to view a google document for multiple nations, with random variations for each receiver</p><p><strong>Arguments:</strong></p><p><code>&lt;original&gt;</code> - [GoogleDoc](arguments#googledoc)<br>A google document id or url<br><code>&lt;sendTo&gt;</code> - [NationList](arguments#nationlist)<br>A comma separated list of nations, alliances and filters<br><code>&lt;replacements&gt;</code> - [String[TextArea]](arguments#stringtextarea)<br>Lines of replacement words or phrases, separated by <code>|</code> for each variation<br>Add multiple lines for each replacement you want<br>(A single line of text)</p>

---

</details>

# Sending unique polls

Create a new spreadsheet, then add the following google app script:
- <https://gist.github.com/xdnw/10c64fb8f78c7676c581273f04ed5c1a>

App-Script Tutorial: <https://www.benlcollins.com/apps-script/google-apps-script-beginner-guide/>

How to use this script:
- Edit the `title` and `replacements` in the your script file (typically `Code.gs`)
- Add your nations to the `nations` tab
- Add your questions to the `questions` tab. See the `Set Example Questions` from the `Poll` menu. Refresh the page if you dont see the menu.
- Press the `Create Polls` button from the `Poll` menu
- View the created polls in the `nations` tab
- To send the polls via in-game mail, see the `/mail sheet` command

Note: Polls will not be created if one already exists in the `nations` tab


# Converting a screenshot to text

| :books:  Get the text from a discord image... |
|-|

<details><summary><bold><kbd>/announcement ocr</kbd><br></bold></summary><p>Get the text from a discord image<br>It is recommended to crop the image first</p><p><strong>Arguments:</strong></p><p><code>&lt;discordImageUrl&gt;</code> - [String](arguments#string)<br>A single line of text</p>

---

</details>

# Finding a nation from a message or invite

| :books:  Find the announcement closest matching a message |
|-|

<details><summary><bold><kbd>/announcement find</kbd><br></bold></summary><p>Find the announcement closest matching a message</p><p><strong>Arguments:</strong></p><p><code>&lt;announcementId&gt;</code> - [int](arguments#int)<br>A whole number<br><code>&lt;message&gt;</code> - [String](arguments#string)<br>A single line of text</p>

---

</details>

| :books:  Find the announcement for the closest matching invite |
|-|

<details><summary><bold><kbd>/announcement find_invite</kbd><br></bold></summary><p>Find the announcement for the closest matching invite</p><p><strong>Arguments:</strong></p><p><code>&lt;invite&gt;</code> - [String](arguments#string)<br>A single line of text</p>

---

</details>

# Other announcement commands

| :books:  Set the archive status of the bot's announcement |
|-|

<details><summary><bold><kbd>/announcement archive</kbd><br></bold></summary><p>Set the archive status of the bot&apos;s announcement</p><p><strong>Arguments:</strong></p><p><code>&lt;announcementId&gt;</code> - [int](arguments#int)<br>A whole number<br><code>[archive]</code> - [Boolean](arguments#boolean)</p>

---

</details>

| :books:  Mark an announcement by the bot as read/unread |
|-|

<details><summary><bold><kbd>/announcement read</kbd><br></bold></summary><p>Mark an announcement by the bot as read/unread</p><p><strong>Arguments:</strong></p><p><code>&lt;ann_id&gt;</code> - [int](arguments#int)<br>A whole number<br><code>[markRead]</code> - [Boolean](arguments#boolean)</p>

---

</details>

| :books:  View an announcement you have access to |
|-|

<details><summary><bold><kbd>/announcement view</kbd><br></bold></summary><p>View an announcement you have access to</p><p><strong>Arguments:</strong></p><p><code>&lt;ann_id&gt;</code> - [int](arguments#int)<br>A whole number<br><code>[-d document]</code> - [boolean](arguments#boolean)<br><code>[-n nation]</code> - [DBNation](arguments#dbnation)<br>nation id, name or url</p>

---

</details>