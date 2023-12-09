This bot has tools for bulk communication, and for tracking leaks.
- Bulk mail players using placeholders for names and other nation attributes
- Create announcements, in-game mail, discord embeds, direct messages and invites that are unique to each user
- Use Optical Character Recognition (OCR) to parse screenshots,
- Search for matching or similar messages or invites

# Prerequisite settings

Set your alliance and api key

| :books:  Your alliance id |
|-|

<details><summary><bold><kbd>/settings_default registeralliance</kbd><br></bold></summary><p>Your alliance id</p><p><strong>Arguments:</strong></p><p><code>&lt;alliances&gt;</code> - <a href="https://t.ly/maKT#setdballiance">Set</a></p><blockquote>A comma separated list of alliances<br></blockquote>

---

</details>

| :books:  API key found at the bottom of: <https://politicsandwar.com/account/>... |
|-|

<details><summary><bold><kbd>/settings_default registerapikey</kbd><br></bold></summary><p>API key found at the bottom of: <a href="https://politicsandwar.com/account/">https://politicsandwar.com/account/</a><br>Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)<br>Needed for alliance functions and information access, such as calculating resource dispersal, sending mail<br><img src="https://cdn.discordapp.com/attachments/672310912090243092/1143703860481904691/AAAetVInX_AQsRH_PbhSwx7dANRzZ31ykmtLfBdS0-paNiZN1xt36VWmClVeuhc4FwlpP7gaeNGk_jrfV24mgYUyz3AxTPY6ljLZZKGn1YkE_6vbRztKs512.png" alt="Api Key Example"/></p><p><strong>Arguments:</strong></p><p><code>&lt;apiKeys&gt;</code> - <a href="https://t.ly/maKT#liststringtextarea">List[TextArea]</a></p><blockquote>Multiple words or text separated by spaces<br>Use quotes for multi-word arguments<br></blockquote>

---

</details>

Set a role for who can use the mail commands

`/role setalias locutusrole: MAIL discordrole: @discordRole`

# Bulk mail

| :books:  Send in-game mail to a list of nations... |
|-|

<details><summary><bold><kbd>/mail send</kbd><br></bold></summary><p>Send in-game mail to a list of nations<br>Supports subject and body nation placeholders<br>See: <a href="https://github.com/xdnw/locutus/wiki/nation_placeholders">https://github.com/xdnw/locutus/wiki/nation_placeholders</a><br>Append the channel id to the subject to direct responses there:<br><code>Hello Nation/12345678910</code><br>(Note: DM Borg to setup mail responses)</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>&lt;subject&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;message&gt;</code> - <a href="https://t.ly/maKT#stringtextarea">String[TextArea]</a></p><p><code>[-f confirm]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-l sendFromGuildAccount]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Send from the api key registered to the guild<br></blockquote><p><code>[-a apiKey]</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The api key to use to send the mail<br>(A single line of text)<br></blockquote>

---

</details>

# Reply to messages

| :books:  Reply to an in-game mail message... |
|-|

<details><summary><bold><kbd>/mail reply</kbd><br></bold></summary><p>Reply to an in-game mail message<br>Supports subject and body nation placeholders<br>See: <a href="https://github.com/xdnw/locutus/wiki/nation_placeholders">https://github.com/xdnw/locutus/wiki/nation_placeholders</a></p><p><strong>Arguments:</strong></p><p><code>&lt;receiver&gt;</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>The nation you are replying to<br>(nation id, name or url)<br></blockquote><p><code>&lt;url&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The url of the mail<br>(A single line of text)<br></blockquote><p><code>&lt;message&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>[-s sender]</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>The account to reply with<br>Must be the same account that received the mail<br>(nation id, name or url)<br></blockquote>

---

</details>

# Mail command results

| :books:  Bulk send the result of a bot command to a list of nations in your alliance... |
|-|

<details><summary><bold><kbd>/mail command</kbd><br></bold></summary><p>Bulk send the result of a bot command to a list of nations in your alliance<br>The command will run as each user<br>Nations which are not registered or lack permission to use a command will result in an error<br>It is recommended to review the output sheet before confirming and sending the results</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>Nations to mail command results to<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>&lt;subject&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;command&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The locutus command to run<br>(A single line of text)<br></blockquote><p><code>&lt;body&gt;</code> - <a href="https://t.ly/maKT#stringtextarea">String[TextArea]</a></p><blockquote>Message to send along with the command result<br>(A single line of text)<br></blockquote><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#spreadsheet">SpreadSheet</a></p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote>

---

</details>

# Mail a google spreadsheet

| :books:  Bulk send in-game mail from a google sheet... |
|-|

<details><summary><bold><kbd>/mail sheet</kbd><br></bold></summary><p>Bulk send in-game mail from a google sheet<br>Columns: <code>nation</code>, <code>subject</code>, <code>body</code><br>Other bulk mail commands forward to this command</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="https://t.ly/maKT#spreadsheet">SpreadSheet</a></p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[-f confirm]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

# Sending unique announcements

Supports sending dms, mail and clickable discord embeds

| :books:  Send an announcement to multiple nations, with random variations for each receiver |
|-|

<details><summary><bold><kbd>/announcement create</kbd><br></bold></summary><p>Send an announcement to multiple nations, with random variations for each receiver</p><p><strong>Arguments:</strong></p><p><code>&lt;sendTo&gt;</code> - <a href="https://t.ly/maKT#nationlist">NationList</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>&lt;subject&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The subject used for sending an in-game mail if a discord direct message fails<br>(A single line of text)<br></blockquote><p><code>&lt;announcement&gt;</code> - <a href="https://t.ly/maKT#stringtextarea">String[TextArea]</a></p><blockquote>The message you want to send<br>(A single line of text)<br></blockquote><p><code>&lt;replacements&gt;</code> - <a href="https://t.ly/maKT#stringtextarea">String[TextArea]</a></p><blockquote>Lines of replacement words or phrases, separated by `|` for each variation<br>Add multiple lines for each replacement you want<br>(A single line of text)<br></blockquote><p><code>[-c channel]</code> - <a href="https://t.ly/maKT#messagechannel">MessageChannel</a></p><blockquote>The channel to post the announcement to (must be same server)<br>(A discord channel name or mention)<br></blockquote><p><code>[-b bottomText]</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The text to post in the channel below the hidden announcement (e.g. mentions)<br>(A single line of text)<br></blockquote><p><code>[-v requiredVariation=0]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>The required number of differences between each message<br>(A whole number)<br></blockquote><p><code>[-r requiredDepth=0]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>The required depth of changes from the original message<br>(A whole number)<br></blockquote><p><code>[-s seed]</code> - <a href="https://t.ly/maKT#long">Long</a></p><blockquote>Variation seed. The same seed will produce the same variations, otherwise results are random<br>(A whole number)<br></blockquote><p><code>[-m sendMail]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If messages are sent in-game<br></blockquote><p><code>[-d sendDM]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If messages are sent via discord direct message<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

# Sending unique invites

Note: Recommended to use `allowCreation`

| :books:  Create, send and record unique invites to a set of nations... |
|-|

<details><summary><bold><kbd>/announcement invite</kbd><br></bold></summary><p>Create, send and record unique invites to a set of nations<br>The invite can be sent via discord direct message, mail, viewed from an embed, or command<br>If <code>allowCreation</code> is not enabled, only a single invite will be created per nation; invites may expire and no new invites are permitted.</p><p><strong>Arguments:</strong></p><p><code>&lt;message&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;inviteTo&gt;</code> - <a href="https://t.ly/maKT#guild">Guild</a></p><blockquote>A discord guild id. See: <br></blockquote><p><code>[sendTo]</code> - <a href="https://t.ly/maKT#nationlist">NationList</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[-e expire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>A time difference or unix timestamp which will resolve as a difference relative to the current date<br></blockquote><p><code>[-u maxUsesEach]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>A whole number<br></blockquote><p><code>[-d sendDM]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Send the invite via discord direct message<br></blockquote><p><code>[-m sendMail]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-c allowCreation]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Allow creating an invite when any nation matches `sendTo`, when they don&apos;t already have an invite, or theirs has expired<br>Invites can be created by using viewing the announcement embed or running the announcement view command<br>Defaults to false<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

# Sending unique documents

| :books:  Create an embed to view a google document for multiple nations, with random variations for each receiver |
|-|

<details><summary><bold><kbd>/announcement document</kbd><br></bold></summary><p>Create an embed to view a google document for multiple nations, with random variations for each receiver</p><p><strong>Arguments:</strong></p><p><code>&lt;original&gt;</code> - <a href="https://t.ly/maKT#googledoc">GoogleDoc</a></p><blockquote>A google document id or url<br></blockquote><p><code>&lt;sendTo&gt;</code> - <a href="https://t.ly/maKT#nationlist">NationList</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>&lt;replacements&gt;</code> - <a href="https://t.ly/maKT#stringtextarea">String[TextArea]</a></p><blockquote>Lines of replacement words or phrases, separated by `|` for each variation<br>Add multiple lines for each replacement you want<br>(A single line of text)<br></blockquote>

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

<details><summary><bold><kbd>/announcement ocr</kbd><br></bold></summary><p>Get the text from a discord image<br>It is recommended to crop the image first</p><p><strong>Arguments:</strong></p><p><code>&lt;discordImageUrl&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote>

---

</details>

# Finding a nation from a message or invite

| :books:  Find the announcement closest matching a message |
|-|

<details><summary><bold><kbd>/announcement find</kbd><br></bold></summary><p>Find the announcement closest matching a message</p><p><strong>Arguments:</strong></p><p><code>&lt;announcementId&gt;</code> - <a href="https://t.ly/maKT#int">int</a></p><blockquote>A whole number<br></blockquote><p><code>&lt;message&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote>

---

</details>

| :books:  Find the announcement for the closest matching invite |
|-|

<details><summary><bold><kbd>/announcement find_invite</kbd><br></bold></summary><p>Find the announcement for the closest matching invite</p><p><strong>Arguments:</strong></p><p><code>&lt;invite&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote>

---

</details>

# Other announcement commands

| :books:  Set the archive status of the bot's announcement |
|-|

<details><summary><bold><kbd>/announcement archive</kbd><br></bold></summary><p>Set the archive status of the bot&apos;s announcement</p><p><strong>Arguments:</strong></p><p><code>&lt;announcementId&gt;</code> - <a href="https://t.ly/maKT#int">int</a></p><blockquote>A whole number<br></blockquote><p><code>[archive]</code> - <a href="https://t.ly/maKT#boolean">Boolean</a></p>

---

</details>

| :books:  Mark an announcement by the bot as read/unread |
|-|

<details><summary><bold><kbd>/announcement read</kbd><br></bold></summary><p>Mark an announcement by the bot as read/unread</p><p><strong>Arguments:</strong></p><p><code>&lt;ann_id&gt;</code> - <a href="https://t.ly/maKT#int">int</a></p><blockquote>A whole number<br></blockquote><p><code>[markRead]</code> - <a href="https://t.ly/maKT#boolean">Boolean</a></p>

---

</details>

| :books:  View an announcement you have access to |
|-|

<details><summary><bold><kbd>/announcement view</kbd><br></bold></summary><p>View an announcement you have access to</p><p><strong>Arguments:</strong></p><p><code>&lt;ann_id&gt;</code> - <a href="https://t.ly/maKT#int">int</a></p><blockquote>A whole number<br></blockquote><p><code>[-d document]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-n nation]</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>nation id, name or url<br></blockquote>

---

</details>