- Converting other sheet formats to Locutus
- Copy part of a spy or war sheet by a nation filter
- Validate war or spy sheets
- Send war or spy target sheets to nations
- Send via ingame mail, discord dms
- Send only part of a sheet


# Converting spy sheet formats

| :books:  Convert dtc's spy sheet format to the bot's format |
|-|

<details><summary><bold><kbd>/spy sheet convertdtc</kbd><br></bold></summary><p>Convert dtc's spy sheet format to the bot's format</p><p><strong>Arguments:</strong></p><p><code>&lt;input&gt;</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-s output]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br /><code>[-a groupByAttacker]</code> - <a href="arguments#boolean">boolean</a><br />If results (left column) are grouped by the attacker instead of the defender<br /><code>[-f forceUpdate]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Convert TKR's spy sheet format to the bot's format |
|-|

<details><summary><bold><kbd>/spy sheet converttkr</kbd><br></bold></summary><p>Convert TKR's spy sheet format to the bot's format</p><p><strong>Arguments:</strong></p><p><code>&lt;input&gt;</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-s output]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br /><code>[-a groupByAttacker]</code> - <a href="arguments#boolean">boolean</a><br />If results (left column) are grouped by the attacker instead of the defender<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Convert hidude's spy sheet format to the bot's format |
|-|

<details><summary><bold><kbd>/spy sheet converthidude</kbd><br></bold></summary><p>Convert hidude's spy sheet format to the bot's format</p><p><strong>Arguments:</strong></p><p><code>&lt;input&gt;</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-s output]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br /><code>[-a groupByAttacker]</code> - <a href="arguments#boolean">boolean</a><br />If results (left column) are grouped by the attacker instead of the defender<br /><code>[-f forceUpdate]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

## Copying or Inverting a sheet

To invert, set `groupByAttacker` to `true`

| :books:  Generate a subset of a spy sheet for only certain attackers or defenders |
|-|

<details><summary><bold><kbd>/spy sheet copyforalliance</kbd><br></bold></summary><p>Generate a subset of a spy sheet for only certain attackers or defenders</p><p><strong>Arguments:</strong></p><p><code>&lt;spySheet&gt;</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />The current spy sheet<br />(A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use)<br /><code>&lt;attackers&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />Which attackers to include<br />(A comma separated list of nations, alliances and filters)<br /><code>[defenders=*]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />Which defenders to include<br />Default: All<br />(A comma separated list of nations, alliances and filters)<br /><code>[-h headerRow]</code> - <a href="arguments#integer">Integer</a><br />The row the header is on<br />Default: 1st row<br />(A whole number)<br /><code>[-s output]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />Sheet to put the subset in<br />(A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use)<br /><code>[-a groupByAttacker]</code> - <a href="arguments#boolean">boolean</a><br />Group the spy operations (left column) by attacker</p>

---

</details>

# Sheet validation

| :books:  Run checks on nations in a blitz sheet... |
|-|

<details><summary><bold><kbd>/war sheet validate</kbd><br></bold></summary><p>Run checks on nations in a blitz sheet</p><ul><li>In range of their blitz targets- Still in the alliance- Have no more than the provided number of offensive wars<br />Sheet columns: <code>nation</code>, <code>att1</code>, <code>att1</code>, <code>att3</code></li></ul><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[maxWars=3]</code> - <a href="arguments#int">int</a><br />Max wars per attacker<br />(A whole number)<br /><code>[nationsFilter=*]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />Only allow attacking these nations<br />(A comma separated list of nations, alliances and filters)<br /><code>[attackerFilter]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters<br /><code>[-l useLeader]</code> - <a href="arguments#boolean">boolean</a><br />Parse nation leader instead of nation name<br /><code>[-h headerRow]</code> - <a href="arguments#integer">Integer</a><br />Which row of the sheet has the header<br />Default: 1st row<br />(A whole number)</p>

---

</details>

| :books:  Run checks on a spy blitz sheet.... |
|-|

<details><summary><bold><kbd>/spy sheet validate</kbd><br></bold></summary><p>Run checks on a spy blitz sheet.<br />Checks that all nations are in range of their spy blitz targets and that they have no more than the provided number of offensive operations.<br />Add <code>true</code> for the day-change argument to double the offensive op limit</p><p><strong>Arguments:</strong></p><p><code>[sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[dayChange=false]</code> - <a href="arguments#boolean">boolean</a><br />If the sheet is for attacks at day change<br /><code>[filter=*]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />Only allow attacking these nations<br />(A comma separated list of nations, alliances and filters)<br /><code>[-l useLeader]</code> - <a href="arguments#boolean">boolean</a><br />Parse nation leader instead of nation name</p>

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

<details><summary><bold><kbd>/mail targets</kbd><br></bold></summary><p>Send spy or war blitz sheets to individual nations<br />Blitz Sheet Columns: <code>nation</code>, <code>attacker 1</code>, <code>attacker 2</code>, <code>attacker 3</code></p><p><strong>Arguments:</strong></p><p><strong>Sheets:</strong></p><blockquote><p><code>[blitzSheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />URL of the war blitz sheet to send<br />(A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use)<br /><code>[spySheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />URL of the spy sheet to send<br />(A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use)<br /><code>[-l useLeader]</code> - <a href="arguments#boolean">boolean</a><br />Parse using nation leader names instead of nation names<br /><strong>Filter Nations:</strong><br /><code>[allowedNations=*]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />Which attacker nations to send mails to (defaults to all)<br />(A comma separated list of nations, alliances and filters)<br /><code>[allowedEnemies]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />Which defender nations to include in mails (defaults to all)<br />(A comma separated list of nations, alliances and filters)<br /><strong>Mail Settings:</strong><br /><code>[header=]</code> - <a href="arguments#string">String</a><br />Text to prepend to the message body<br />(A single line of text)<br /><code>[-g sendFromGuildAccount]</code> - <a href="arguments#boolean">boolean</a><br />Send mail from the guild's registered API key<br /><code>[-a apiKey]</code> - <a href="arguments#string">String</a><br />Use this API key to send mails<br />(A single line of text)<br /><code>[-b hideDefaultBlurb]</code> - <a href="arguments#boolean">boolean</a><br />Hide the default email blurb in the message<br /><code>[-d dm]</code> - <a href="arguments#boolean">boolean</a><br />Send messages as direct Discord DMs to recipients</p></blockquote><p><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# See also

You can generate war rooms from a war blitz sheet, and ping nations with their targets, and a prewritten instruction

[Locutus/Wiki/war_rooms](../wiki/war_rooms)