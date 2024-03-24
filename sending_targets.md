- Converting other sheet formats to Locutus
- Copy part of a spy or war sheet by a nation filter
- Validate war or spy sheets
- Send war or spy target sheets to nations
- Send via ingame mail, discord dms
- Send only part of a sheet


# Converting spy sheet formats

| :books:  Convert dtc's spy sheet format to the bot's format |
|-|

<details><summary><bold><kbd>/spy sheet convertdtc</kbd><br></bold></summary><p>Convert dtc&apos;s spy sheet format to the bot&apos;s format</p><p><strong>Arguments:</strong></p><p><code>&lt;input&gt;</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br><code>[-s output]</code> - [SpreadSheet](arguments#spreadsheet)<br><code>[-a groupByAttacker]</code> - [boolean](arguments#boolean)<br>If results (left column) are grouped by the attacker instead of the defender<br><code>[-f forceUpdate]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Convert TKR's spy sheet format to the bot's format |
|-|

<details><summary><bold><kbd>/spy sheet converttkr</kbd><br></bold></summary><p>Convert TKR&apos;s spy sheet format to the bot&apos;s format</p><p><strong>Arguments:</strong></p><p><code>&lt;input&gt;</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br><code>[-s output]</code> - [SpreadSheet](arguments#spreadsheet)<br><code>[-a groupByAttacker]</code> - [boolean](arguments#boolean)<br>If results (left column) are grouped by the attacker instead of the defender<br><code>[-f forceUpdate]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Convert hidude's spy sheet format to the bot's format |
|-|

<details><summary><bold><kbd>/spy sheet converthidude</kbd><br></bold></summary><p>Convert hidude&apos;s spy sheet format to the bot&apos;s format</p><p><strong>Arguments:</strong></p><p><code>&lt;input&gt;</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br><code>[-s output]</code> - [SpreadSheet](arguments#spreadsheet)<br><code>[-a groupByAttacker]</code> - [boolean](arguments#boolean)<br>If results (left column) are grouped by the attacker instead of the defender<br><code>[-f forceUpdate]</code> - [boolean](arguments#boolean)</p>

---

</details>

## Copying or Inverting a sheet

To invert, set `groupByAttacker` to `true`

| :books:  Generate a subset of a spy sheet for only certain attackers or defenders |
|-|

<details><summary><bold><kbd>/spy sheet copyforalliance</kbd><br></bold></summary><p>Generate a subset of a spy sheet for only certain attackers or defenders</p><p><strong>Arguments:</strong></p><p><code>&lt;spySheet&gt;</code> - [SpreadSheet](arguments#spreadsheet)<br>The current spy sheet<br>(A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use)<br><code>&lt;attackers&gt;</code> - [Set](arguments#setdbnation)<br>Which attackers to include<br>(A comma separated list of nations, alliances and filters)<br><code>[defenders=*]</code> - [Set](arguments#setdbnation)<br>Which defenders to include<br>Default: All<br>(A comma separated list of nations, alliances and filters)<br><code>[-h headerRow]</code> - [Integer](arguments#integer)<br>The row the header is on<br>Default: 1st row<br>(A whole number)<br><code>[-s output]</code> - [SpreadSheet](arguments#spreadsheet)<br>Sheet to put the subset in<br>(A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use)<br><code>[-a groupByAttacker]</code> - [boolean](arguments#boolean)<br>Group the spy operations (left column) by attacker</p>

---

</details>

# Sheet validation

| :books:  Run checks on nations in a blitz sheet... |
|-|

<details><summary><bold><kbd>/war sheet validate</kbd><br></bold></summary><p>Run checks on nations in a blitz sheet<br>- In range of their blitz targets- Still in the alliance- Have no more than the provided number of offensive wars<br>Sheet columns: <code>nation</code>, <code>att1</code>, <code>att1</code>, <code>att3</code></p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br><code>[maxWars=3]</code> - [int](arguments#int)<br>Max wars per attacker<br>(A whole number)<br><code>[nationsFilter=*]</code> - [Set](arguments#setdbnation)<br>Only allow attacking these nations<br>(A comma separated list of nations, alliances and filters)<br><code>[attackerFilter]</code> - [Set](arguments#setdbnation)<br>A comma separated list of nations, alliances and filters<br><code>[-l useLeader]</code> - [boolean](arguments#boolean)<br>Parse nation leader instead of nation name<br><code>[-h headerRow]</code> - [Integer](arguments#integer)<br>Which row of the sheet has the header<br>Default: 1st row<br>(A whole number)</p>

---

</details>

| :books:  Run checks on a spy blitz sheet.... |
|-|

<details><summary><bold><kbd>/spy sheet validate</kbd><br></bold></summary><p>Run checks on a spy blitz sheet.<br>Checks that all nations are in range of their spy blitz targets and that they have no more than the provided number of offensive operations.<br>Add <code>true</code> for the day-change argument to double the offensive op limit</p><p><strong>Arguments:</strong></p><p><code>[sheet]</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br><code>[dayChange=false]</code> - [boolean](arguments#boolean)<br>If the sheet is for attacks at day change<br><code>[filter=*]</code> - [Set](arguments#setdbnation)<br>Only allow attacking these nations<br>(A comma separated list of nations, alliances and filters)<br><code>[-l useLeader]</code> - [boolean](arguments#boolean)<br>Parse nation leader instead of nation name</p>

---

</details>

# Sending sheets

- Requires the api key to be set (see: [Setting the API Key](../wiki/initial_setup#setting-your-api-key))
- Send war blitz sheets, spy sheets, or both at the same time
- Discord Direct Message (`dm`) requires `mail` role on the ROOT Locutus server
- Set `allowedNations` to only mail to specific nations (See: [Nation Filters](../wiki/Nation_placeholders))
- To replace default message, set `header` and set `hideDefaultBlurb: True` (HTML formatting. To convert: [Markdown](https://euangoddard.github.io/clipboard2markdown/) | [HTML](https://markdowntohtml.com/)->)
- Requires the `MAIL` role to set a custom message (see: [Registering Roles](../wiki/initial_setup#creating-and-registering-roles))


| :books:  Send spy or war blitz sheets to individual nations... |
|-|

<details><summary><bold><kbd>/mail targets</kbd><br></bold></summary><p>Send spy or war blitz sheets to individual nations<br>Blitz Sheet Columns: <code>nation</code>, <code>attacker 1</code>, <code>attacker 2</code>, <code>attacker 3</code></p><p><strong>Arguments:</strong></p><p><code>[blitzSheet]</code> - [SpreadSheet](arguments#spreadsheet)<br>Url of the war blitz sheet to send<br>(A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use)<br><code>[spySheet]</code> - [SpreadSheet](arguments#spreadsheet)<br>Url of the spy sheet to send<br>(A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use)<br><code>[allowedNations=*]</code> - [Set](arguments#setdbnation)<br>What attacker nations to send to<br>(A comma separated list of nations, alliances and filters)<br><code>[allowedEnemies]</code> - [Set](arguments#setdbnation)<br>What defender nations to include (default: all)<br>(A comma separated list of nations, alliances and filters)<br><code>[header=]</code> - [String](arguments#string)<br>Text to prepend to the target instructions being sent<br>(A single line of text)<br><code>[-g sendFromGuildAccount]</code> - [boolean](arguments#boolean)<br>Send from the api key registered to the guild<br><code>[-a apiKey]</code> - [String](arguments#string)<br>The api key to use to send the mail<br>(A single line of text)<br><code>[-b hideDefaultBlurb]</code> - [boolean](arguments#boolean)<br>Hide the default blurb from the message<br><code>[-f force]</code> - [boolean](arguments#boolean)<br><code>[-l useLeader]</code> - [boolean](arguments#boolean)<br>Parse nation leader instead of nation name<br><code>[-d dm]</code> - [boolean](arguments#boolean)<br>Send instructions as direct message on discord</p>

---

</details>

# See also

You can generate war rooms from a war blitz sheet, and ping nations with their targets, and a prewritten instruction

[Locutus/Wiki/war_rooms](../wiki/war_rooms)