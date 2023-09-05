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

<details><summary><bold><kbd>/embed template guerilla</kbd><br></bold></summary>High infra targets where you are losing
To find contestable range, see: strengthTierGraph

**Arguments:**

`[outputChannel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

| :books:  Discord embed for sheet to update ally and enemy spy counts, generate and send spy blitz targets |
|-|

<details><summary><bold><kbd>/embed template spy_sheets</kbd><br></bold></summary>Discord embed for sheet to update ally and enemy spy counts, generate and send spy blitz targets

**Arguments:**

`[allies=spyops]` - [String[GuildCoalition]](https://t.ly/maKT#stringguildcoalition)

> A name for a default or custom Locutus coalition

`[outputChannel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

`[spySheet]` - [SpreadSheet](https://t.ly/maKT#spreadsheet)

> A google spreadsheet id or url

</details>

| :books:  Generates sheets for a coalition war:- All enemies... |
|-|

<details><summary><bold><kbd>/embed template ally_enemy_sheets</kbd><br></bold></summary>Generates sheets for a coalition war:- All enemies
- Priority enemies
- All allies
- Underutilized allies

**Arguments:**

`[outputChannel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

`[allEnemiesSheet]` - [SpreadSheet](https://t.ly/maKT#spreadsheet)

> A google spreadsheet id or url

`[priorityEnemiesSheet]` - [SpreadSheet](https://t.ly/maKT#spreadsheet)

`[allAlliesSheet]` - [SpreadSheet](https://t.ly/maKT#spreadsheet)

`[underutilizedAlliesSheet]` - [SpreadSheet](https://t.ly/maKT#spreadsheet)

</details>

| :books:  Enemy espionage finder discord embed template |
|-|

<details><summary><bold><kbd>/embed template spy_enemy</kbd><br></bold></summary>Enemy espionage finder discord embed template

**Arguments:**

`[coalition]` - [String[GuildCoalition]](https://t.ly/maKT#stringguildcoalition)

> A name for a default or custom Locutus coalition

`[outputChannel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

| :books:  Blockader Target & Requests discord embed template |
|-|

<details><summary><bold><kbd>/embed template unblockade_requests</kbd><br></bold></summary>Blockader Target & Requests discord embed template

**Arguments:**

`[outputChannel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

| :books:  Enemy war targets when you are winning... |
|-|

<details><summary><bold><kbd>/embed template war_winning</kbd><br></bold></summary>Enemy war targets when you are winning
Prioritizes down declares
To find contestable range, see: strengthTierGraph

**Arguments:**

`[outputChannel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

`[-d resultsInDm]` - [boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Econ panel for members |
|-|

<details><summary><bold><kbd>/embed template member_econ</kbd><br></bold></summary>Econ panel for members

**Arguments:**

`[outputChannel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

`[-d showDepositsInDms]` - [boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Enemy war targets where a score range is not contestable... |
|-|

<details><summary><bold><kbd>/embed template war_contested_range</kbd><br></bold></summary>Enemy war targets where a score range is not contestable
To find contestable range, see: strengthTierGraph

**Arguments:**

`<greaterOrLess>` - [Operation](https://t.ly/maKT#operation)

> If the cutoff is greater or less than the score
> (Math comparison operation)

`<score>` - [double](https://t.ly/maKT#double)

> The score at which the conflict is not contestable
> (A decimal number)

`[outputChannel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

`[-d resultsInDm]` - [boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Discord embed for checking deposits, withdrawing funds, viewing your stockpile, depositing resources and offshoring funds |
|-|

<details><summary><bold><kbd>/embed template deposits</kbd><br></bold></summary>Discord embed for checking deposits, withdrawing funds, viewing your stockpile, depositing resources and offshoring funds

**Arguments:**

`[bankerNation]` - [DBNation](https://t.ly/maKT#dbnation)

> Only applicable to corporate servers. The nation accepting trades for bank deposits. Defaults to the bot owner's nation
> (nation id, name or url)

`[-c outputChannel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

| :books:  Makes a raid panel, which is a discord embed with buttons for different options for finding raid targets |
|-|

<details><summary><bold><kbd>/embed template raid</kbd><br></bold></summary>Makes a raid panel, which is a discord embed with buttons for different options for finding raid targets

**Arguments:**

`[outputChannel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

# View the commands for a template

To show the commands needed to create or copy a template

| :books:  Show the title, description and commands for a bot embed |
|-|

<details><summary><bold><kbd>/embed info</kbd><br></bold></summary>Show the title, description and commands for a bot embed

**Arguments:**

`<embedMessage>` - [Message](https://t.ly/maKT#message)

> A discord message url

`[copyToMessage]` - [Message](https://t.ly/maKT#message)

> Show commands to update`copyToMessage` with the info from the `embedMessage`
> (A discord message url)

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

<details><summary><bold><kbd>/embed add command</kbd><br></bold></summary>Add a button to a discord embed from this bot which runs a command

**Arguments:**

`<message>` - [Message](https://t.ly/maKT#message)

> A discord message url

`<label>` - [String](https://t.ly/maKT#string)

> A single line of text

`<behavior>` - [CommandBehavior](https://t.ly/maKT#commandbehavior)

> The behavior for a command button

`<command>` - [ICommand](https://t.ly/maKT#icommand)

> A discord slash command reference for the bot

`[arguments]` - [String](https://t.ly/maKT#string)

> The arguments and values you want to submit to the command
> Example: `myarg1:myvalue1 myarg2:myvalue2`
> For placeholders: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
> (A single line of text)

`[-c channel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

# Add a modal (prompt button) to an embed

| :books:  Add a modal button to a discord embed from this bot, which creates a prompt for a command |
|-|

<details><summary><bold><kbd>/embed add modal</kbd><br></bold></summary>Add a modal button to a discord embed from this bot, which creates a prompt for a command

**Arguments:**

`<message>` - [Message](https://t.ly/maKT#message)

> A discord message url

`<label>` - [String](https://t.ly/maKT#string)

> A single line of text

`<behavior>` - [CommandBehavior](https://t.ly/maKT#commandbehavior)

> The behavior for a command button

`<command>` - [ICommand](https://t.ly/maKT#icommand)

> A discord slash command reference for the bot

`<arguments>` - [String](https://t.ly/maKT#string)

> A comma separated list of the command arguments to prompt for
> (A single line of text)

`[defaults]` - [String](https://t.ly/maKT#string)

> The default arguments and values you want to submit to the command
> Example: `myarg1:myvalue1 myarg2:myvalue2`
> For placeholders: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
> (A single line of text)

`[-c channel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

# Multiple commands in one button

Use `\n` for newlines between commands

| :books:  Add a button to a discord embed from this bot which runs a command... |
|-|

<details><summary><bold><kbd>/embed add raw</kbd><br></bold></summary>Add a button to a discord embed from this bot which runs a command
Supports legacy commands and user command syntax.
Unlike `embed add button`, this does not parse and validate command input.

**Arguments:**

`<message>` - [Message](https://t.ly/maKT#message)

> A discord message url

`<label>` - [String](https://t.ly/maKT#string)

> A single line of text

`<behavior>` - [CommandBehavior](https://t.ly/maKT#commandbehavior)

> The behavior for a command button

`<command>` - [String](https://t.ly/maKT#string)

`[-c channel]` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>