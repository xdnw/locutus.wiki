- Create or update embeds with custom title, description, and buttons
- Buttons can run commands, either directly, or open prompts for input from the user
- Buttons can submit arguments with set values or use placeholders based on the nation using it
- Run one or more commands in other channels via a button
- Set the behavior to remove the embed, allow single use, or show the result only to the user

[Locutus/Wiki/nation_placeholders](../wiki/nation_placeholders)

# Embed templates

Create an embed with preset title, description and command buttons.
See:

| :books:  High infra targets where you are losing... |
|-|

<details><summary><bold><kbd>/embed template guerilla</kbd><br></bold></summary><p>High infra targets where you are losing<br />To find contestable range, see: strengthTierGraph</p><p><strong>Arguments:</strong></p><p><code>[outputChannel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[behavior]</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button</p>

---

</details>

| :books:  Discord embed for sheet to update ally and enemy spy counts, generate and send spy blitz targets |
|-|

<details><summary><bold><kbd>/embed template spy_sheets</kbd><br></bold></summary><p>Discord embed for sheet to update ally and enemy spy counts, generate and send spy blitz targets</p><p><strong>Arguments:</strong></p><p><code>[allies=spyops]</code> - <a href="arguments#stringguildcoalition">String[GuildCoalition]</a><br />A name for a default or custom Bot coalition<br /><code>[outputChannel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[spySheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[behavior]</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button</p>

---

</details>

| :books:  Generates sheets for a coalition war:- All enemies... |
|-|

<details><summary><bold><kbd>/embed template ally_enemy_sheets</kbd><br></bold></summary><p>Generates sheets for a coalition war:- All enemies</p><ul><li>Priority enemies</li><li>All allies</li><li>Underutilized allies</li></ul><p><strong>Arguments:</strong></p><p><code>[outputChannel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[allEnemiesSheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[priorityEnemiesSheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br /><code>[allAlliesSheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br /><code>[underutilizedAlliesSheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br /><code>[behavior]</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button</p>

---

</details>

| :books:  Enemy espionage finder discord embed template |
|-|

<details><summary><bold><kbd>/embed template spy_enemy</kbd><br></bold></summary><p>Enemy espionage finder discord embed template</p><p><strong>Arguments:</strong></p><p><code>[coalition]</code> - <a href="arguments#stringguildcoalition">String[GuildCoalition]</a><br />A name for a default or custom Bot coalition<br /><code>[outputChannel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[behavior]</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button</p>

---

</details>

| :books:  Blockader Target & Requests discord embed template |
|-|

<details><summary><bold><kbd>/embed template unblockade_requests</kbd><br></bold></summary><p>Blockader Target &amp; Requests discord embed template</p><p><strong>Arguments:</strong></p><p><code>[outputChannel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[behavior]</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button</p>

---

</details>

| :books:  Enemy war targets when you are winning... |
|-|

<details><summary><bold><kbd>/embed template war_winning</kbd><br></bold></summary><p>Enemy war targets when you are winning<br />Prioritizes down declares<br />To find contestable range, see: strengthTierGraph</p><p><strong>Arguments:</strong></p><p><code>[outputChannel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[behavior]</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button<br /><code>[-d resultsInDm]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Econ panel for members |
|-|

<details><summary><bold><kbd>/embed template member_econ</kbd><br></bold></summary><p>Econ panel for members</p><p><strong>Arguments:</strong></p><p><code>[outputChannel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[behavior]</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button<br /><code>[-d showDepositsInDms]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Enemy war targets where a score range is not contestable... |
|-|

<details><summary><bold><kbd>/embed template war_contested_range</kbd><br></bold></summary><p>Enemy war targets where a score range is not contestable<br />To find contestable range, see: strengthTierGraph</p><p><strong>Arguments:</strong></p><p><code>&lt;greaterOrLess&gt;</code> - <a href="arguments#mathoperation">MathOperation</a><br />If the cutoff is greater or less than the score<br />(Math comparison operation)<br /><code>&lt;score&gt;</code> - <a href="arguments#double">double</a><br />The score at which the conflict is not contestable<br />(A decimal number)<br /><code>[outputChannel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[behavior]</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button<br /><code>[-d resultsInDm]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Discord embed for checking deposits, withdrawing funds, viewing your stockpile, depositing resources and offshoring funds |
|-|

<details><summary><bold><kbd>/embed template deposits</kbd><br></bold></summary><p>Discord embed for checking deposits, withdrawing funds, viewing your stockpile, depositing resources and offshoring funds</p><p><strong>Arguments:</strong></p><p><code>[bankerNation]</code> - <a href="arguments#dbnation">DBNation</a><br />Only applicable to corporate servers. The nation accepting trades for bank deposits. Defaults to the bot owner's nation<br />(nation id, name or url)<br /><code>[-c outputChannel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[behavior]</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button</p>

---

</details>

| :books:  Makes a raid panel, which is a discord embed with buttons for different options for finding raid targets |
|-|

<details><summary><bold><kbd>/embed template raid</kbd><br></bold></summary><p>Makes a raid panel, which is a discord embed with buttons for different options for finding raid targets</p><p><strong>Arguments:</strong></p><p><code>[outputChannel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[behavior]</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button</p>

---

</details>

# View the commands for an embed

To show the commands needed to create or copy an embed

| :books:  Show the title, description and commands for a bot embed |
|-|

<details><summary><bold><kbd>/embed info</kbd><br></bold></summary><p>Show the title, description and commands for a bot embed</p><p><strong>Arguments:</strong></p><p><code>&lt;embedMessage&gt;</code> - <a href="arguments#message">Message</a><br />A discord message url<br /><code>[copyToMessage]</code> - <a href="arguments#message">Message</a><br />Show commands to update<code>copyToMessage</code> with the info from the <code>embedMessage</code><br />(A discord message url)</p>

---

</details>

# Create an embed with title and description

`/embed create title: Your Title description: Your Description`

# Update the title and description

Copy the message url for an embed

`/embed title discmessage:  title: New Title`

`/embed description discmessage:  description: New Description`

# Remove a button from an embed

Copy the message url for an embed, and use the name of the button

`/embed remove button message:  labels: button name`

# Add a button to an embed

| :books:  Add a button to a discord embed from this bot which runs a command |
|-|

<details><summary><bold><kbd>/embed add command</kbd><br></bold></summary><p>Add a button to a discord embed from this bot which runs a command</p><p><strong>Arguments:</strong></p><p><code>&lt;message&gt;</code> - <a href="arguments#message">Message</a><br />A discord message url<br /><code>&lt;label&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;behavior&gt;</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button<br /><code>&lt;command&gt;</code> - <a href="arguments#icommand">ICommand</a><br />A discord slash command reference for the bot<br /><code>[arguments]</code> - <a href="arguments#string">String</a><br />The arguments and values you want to submit to the command<br />Example: <code>myarg1:myvalue1 myarg2:myvalue2</code><br />For placeholders: <a href="https://github.com/xdnw/locutus/wiki/nation_placeholders"><a href="https://github.com/xdnw/locutus/wiki/nation_placeholders">https://github.com/xdnw/locutus/wiki/nation_placeholders</a></a><br />(A single line of text)<br /><code>[-c channel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

Example: `/embed add command message: <url> label: Blah behavior: EPHEMERAL command: who arguments: nationoralliances`

# Add a modal (prompt button) to an embed

| :books:  Add a modal button to a discord embed from this bot, which creates a prompt for a command |
|-|

<details><summary><bold><kbd>/embed add modal</kbd><br></bold></summary><p>Add a modal button to a discord embed from this bot, which creates a prompt for a command</p><p><strong>Arguments:</strong></p><p><code>&lt;message&gt;</code> - <a href="arguments#message">Message</a><br />A discord message url<br /><code>&lt;label&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;behavior&gt;</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button<br /><code>&lt;command&gt;</code> - <a href="arguments#icommand">ICommand</a><br />A discord slash command reference for the bot<br /><code>&lt;arguments&gt;</code> - <a href="arguments#string">String</a><br />A comma separated list of the command arguments to prompt for<br />Arguments can be one of the named arguments for the command, or the name of any <code>{placeholder}</code> you have for <code>defaults</code><br />(A single line of text)<br /><code>[defaults]</code> - <a href="arguments#string">String</a><br />The default arguments and values you want to submit to the command<br />Example: <code>myarg1:myvalue1 myarg2:myvalue2</code><br />For placeholders: <a href="https://github.com/xdnw/locutus/wiki/nation_placeholders"><a href="https://github.com/xdnw/locutus/wiki/nation_placeholders">https://github.com/xdnw/locutus/wiki/nation_placeholders</a></a><br />(A single line of text)<br /><code>[-c channel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

Example with default:

`/embed add modal message: <url> label: Who behavior: EPHEMERAL command: who arguments: nationoralliances defaults: list: True`

Example with placeholder, and default

`/embed add modal message: <url> label: Who Cities behavior: EPHEMERAL command: who arguments: num_cities,position defaults: nationoralliances: Rose,#cities>{num_cities},#position={position=1}`

# Multiple commands in one button

Use `\n` for newlines between commands

| :books:  Add a button to a discord embed from this bot which runs a command... |
|-|

<details><summary><bold><kbd>/embed add raw</kbd><br></bold></summary><p>Add a button to a discord embed from this bot which runs a command<br />Supports legacy commands and user command syntax.<br />Unlike <code>embed add button</code>, this does not parse and validate command input.</p><p><strong>Arguments:</strong></p><p><code>&lt;message&gt;</code> - <a href="arguments#message">Message</a><br />A discord message url<br /><code>&lt;label&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;behavior&gt;</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button<br /><code>&lt;command&gt;</code> - <a href="arguments#string">String</a><br /><code>[-c channel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>