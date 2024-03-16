- Converting other sheet formats to Locutus
- Copy part of a spy or war sheet by a nation filter
- Validate war or spy sheets
- Send war or spy target sheets to nations
- Send via ingame mail, discord dms
- Send only part of a sheet


# Converting spy sheet formats

| :books:  Convert dtc's spy sheet format to the bot's format |
|-|

<details><summary><bold><kbd>/spy sheet convertdtc</kbd><br></bold></summary><p>Convert dtc&apos;s spy sheet format to the bot&apos;s format</p><p><strong>Arguments:</strong></p><p><code>&lt;input&gt;</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[-s output]</code> - [SpreadSheet](arguments#spreadsheet)</p><p><code>[-a groupByAttacker]</code> - [boolean](arguments#boolean)</p><blockquote>If results (left column) are grouped by the attacker instead of the defender<br></blockquote><p><code>[-f forceUpdate]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Convert TKR's spy sheet format to the bot's format |
|-|

<details><summary><bold><kbd>/spy sheet converttkr</kbd><br></bold></summary><p>Convert TKR&apos;s spy sheet format to the bot&apos;s format</p><p><strong>Arguments:</strong></p><p><code>&lt;input&gt;</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[-s output]</code> - [SpreadSheet](arguments#spreadsheet)</p><p><code>[-a groupByAttacker]</code> - [boolean](arguments#boolean)</p><blockquote>If results (left column) are grouped by the attacker instead of the defender<br></blockquote><p><code>[-f forceUpdate]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Convert hidude's spy sheet format to the bot's format |
|-|

<details><summary><bold><kbd>/spy sheet converthidude</kbd><br></bold></summary><p>Convert hidude&apos;s spy sheet format to the bot&apos;s format</p><p><strong>Arguments:</strong></p><p><code>&lt;input&gt;</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[-s output]</code> - [SpreadSheet](arguments#spreadsheet)</p><p><code>[-a groupByAttacker]</code> - [boolean](arguments#boolean)</p><blockquote>If results (left column) are grouped by the attacker instead of the defender<br></blockquote><p><code>[-f forceUpdate]</code> - [boolean](arguments#boolean)</p>

---

</details>

## Copying or Inverting a sheet

To invert, set `groupByAttacker` to `true`

| :books:  Generate a subset of a spy sheet for only certain attackers or defenders |
|-|

<details><summary><bold><kbd>/spy sheet copyforalliance</kbd><br></bold></summary><p>Generate a subset of a spy sheet for only certain attackers or defenders</p><p><strong>Arguments:</strong></p><p><code>&lt;spySheet&gt;</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>The current spy sheet<br>(A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use)<br></blockquote><p><code>&lt;attackers&gt;</code> - [Set](arguments#setdbnation)</p><blockquote>Which attackers to include<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[defenders=*]</code> - [Set](arguments#setdbnation)</p><blockquote>Which defenders to include<br>Default: All<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[-h headerRow]</code> - [Integer](arguments#integer)</p><blockquote>The row the header is on<br>Default: 1st row<br>(A whole number)<br></blockquote><p><code>[-s output]</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>Sheet to put the subset in<br>(A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use)<br></blockquote><p><code>[-a groupByAttacker]</code> - [boolean](arguments#boolean)</p><blockquote>Group the spy operations (left column) by attacker<br></blockquote>

---

</details>

# Sheet validation

| :books:  Run checks on nations in a blitz sheet... |
|-|

<details><summary><bold><kbd>/war sheet validate</kbd><br></bold></summary><p>Run checks on nations in a blitz sheet<br>- In range of their blitz targets- Still in the alliance- Have no more than the provided number of offensive wars<br>Sheet columns: <code>nation</code>, <code>att1</code>, <code>att1</code>, <code>att3</code></p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[maxWars=3]</code> - [int](arguments#int)</p><blockquote>Max wars per attacker<br>(A whole number)<br></blockquote><p><code>[nationsFilter=*]</code> - [Set](arguments#setdbnation)</p><blockquote>Only allow attacking these nations<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[attackerFilter]</code> - [Set](arguments#setdbnation)</p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[-l useLeader]</code> - [boolean](arguments#boolean)</p><blockquote>Parse nation leader instead of nation name<br></blockquote><p><code>[-h headerRow]</code> - [Integer](arguments#integer)</p><blockquote>Which row of the sheet has the header<br>Default: 1st row<br>(A whole number)<br></blockquote>

---

</details>

| :books:  Run checks on a spy blitz sheet.... |
|-|

<details><summary><bold><kbd>/spy sheet validate</kbd><br></bold></summary><p>Run checks on a spy blitz sheet.<br>Checks that all nations are in range of their spy blitz targets and that they have no more than the provided number of offensive operations.<br>Add <code>true</code> for the day-change argument to double the offensive op limit</p><p><strong>Arguments:</strong></p><p><code>[sheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[dayChange=false]</code> - [boolean](arguments#boolean)</p><blockquote>If the sheet is for attacks at day change<br></blockquote><p><code>[filter=*]</code> - [Set](arguments#setdbnation)</p><blockquote>Only allow attacking these nations<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[-l useLeader]</code> - [boolean](arguments#boolean)</p><blockquote>Parse nation leader instead of nation name<br></blockquote>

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

<details><summary><bold><kbd>/mail targets</kbd><br></bold></summary><p>Send spy or war blitz sheets to individual nations<br>Blitz Sheet Columns: <code>nation</code>, <code>attacker 1</code>, <code>attacker 2</code>, <code>attacker 3</code></p><p><strong>Arguments:</strong></p><p><code>[blitzSheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>Url of the war blitz sheet to send<br>(A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use)<br></blockquote><p><code>[spySheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>Url of the spy sheet to send<br>(A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use)<br></blockquote><p><code>[allowedNations=*]</code> - [Set](arguments#setdbnation)</p><blockquote>What attacker nations to send to<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[allowedEnemies]</code> - [Set](arguments#setdbnation)</p><blockquote>What defender nations to include (default: all)<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[header=]</code> - [String](arguments#string)</p><blockquote>Text to prepend to the target instructions being sent<br>(A single line of text)<br></blockquote><p><code>[-g sendFromGuildAccount]</code> - [boolean](arguments#boolean)</p><blockquote>Send from the api key registered to the guild<br></blockquote><p><code>[-a apiKey]</code> - [String](arguments#string)</p><blockquote>The api key to use to send the mail<br>(A single line of text)<br></blockquote><p><code>[-b hideDefaultBlurb]</code> - [boolean](arguments#boolean)</p><blockquote>Hide the default blurb from the message<br></blockquote><p><code>[-f force]</code> - [boolean](arguments#boolean)</p><p><code>[-l useLeader]</code> - [boolean](arguments#boolean)</p><blockquote>Parse nation leader instead of nation name<br></blockquote><p><code>[-d dm]</code> - [boolean](arguments#boolean)</p><blockquote>Send instructions as direct message on discord<br></blockquote>

---

</details>

# See also

You can generate war rooms from a war blitz sheet, and ping nations with their targets, and a prewritten instruction

[Locutus/Wiki/war_rooms](../wiki/war_rooms)