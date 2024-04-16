<bold style="color:red">NOT PUBLICLY AVAILABLE. The documentation below applies to a feature currently in development, and not yet available for public use</bold>
- Use premade selections and sheet templates (WIP)
- Select the data you want in your sheet
- Select the columns you want for that data
- Add it as a tab in a custom sheet
- Update the sheet's tabs using a command
- Update your selection or columns at any time

`Note: Ensure the bot owner has edit access to a sheet if using a custom url`

email: `jessepaleg@gmail.com`


# Premade sheet templates/selections

To be added. NOT currently working with custom sheet templates. For now: See the various disunified sheet commands below

<details><summary>Internal Affairs Sheets</summary><p><code>/audit sheet</code><br><code>/sheets_ia daychange</code><br><code>/sheets_ia activitysheet</code><br><code>/sheets_ia activitysheetfromid</code></p></details>

<details><summary>Milcom Sheets</summary><p><code>/sheets_milcom mmrsheet</code><br><code>/sheets_milcom warchestsheet</code><br><code>/sheets_milcom warsheet</code><br><code>/war sheet blitzsheet</code><br><code>/war sheet validate</code><br><code>/sheets_milcom combatantsheet</code><br><code>/sheets_milcom intelopsheet</code><br><code>/sheets_milcom spysheet</code><br><code>/sheets_milcom listspytargets</code><br><code>/sheets_milcom convertdtcspysheet</code><br><code>/sheets_milcom converthidudespysheet</code><br><code>/sheets_milcom converttkrspysheet</code><br><code>/sheets_milcom validatespyblitzsheet</code><br><code>/audit hasnotboughtspies</code><br><code>/sheets_milcom warcostbyalliancesheet</code><br><code>/sheets_milcom warcostbyresourcesheet</code><br><code>/sheets_milcom warcostsheet</code><br><code>/sheets_milcom lootvaluesheet</code><br><code>/sheets_milcom desertersheet</code></p></details>

<details><summary>Econ Sheets</summary><p><code>/escrow view_sheet</code><br><code>/sheets_econ warchestsheet</code><br><code>/sheets_econ stockpilesheet</code><br><code>/sheets_econ revenuesheet</code><br><code>/sheets_econ taxbracketsheet</code><br><code>/sheets_econ taxrevenue</code><br><code>/sheets_econ taxrecords</code><br><code>/tax deposits</code><br><code>/sheets_econ projectsheet</code><br><code>/sheets_econ projectcostcsv</code><br><code>/bank records</code><br><code>/sheets_econ getingamenationtransfers</code><br><code>/sheets_econ getingametransactions</code><br><code>/sheets_econ ingamenationtransfersbyreceiver</code><br><code>/sheets_econ ingamenationtransfersbysender</code><br><code>/sheets_econ warreimbursebynationcsv</code></p></details>

<details><summary>General sheets</summary><p><code>/nation sheet nationsheet</code><br><code>/sheets_ia alliancesheet</code><br><code>/alliance stats alliancenationssheet</code><br><code>/report sheet generate</code><br><code>/report loan sheet</code></p></details>

## List and configure

List and set the worksheet or tab used for the above commands

| :books:  List the sheet keys in use |
|-|

<details><summary><bold><kbd>/settings_sheet list</kbd><br></bold></summary><p>List the sheet keys in use</p><p><code>This command has no arguments</code></p>

---

</details>

| :books:  Set the url used for a sheet key |
|-|

<details><summary><bold><kbd>/settings_sheet set</kbd><br></bold></summary><p>Set the url used for a sheet key</p><p><strong>Arguments:</strong></p><p><code>&lt;key&gt;</code> - [SheetKey](arguments#sheetkey)<br>The name of a premade sheet<br>Premade sheet commands assign a google sheet to a key, so subsequent commands use the same sheet<br><code>&lt;sheetId&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>[tab]</code> - [String](arguments#string)</p>

---

</details>

# Statistic sheets

Add `attachCsv: True` for any graph command to attach a csv file of the selected data

# Selections

Selections are used for sheets, and as inputs to certain commands (such as a selection of nations)

Use a comma separated list of ids/names, alongside filters to select records, entities, or types

See a page below for syntax and a list of supported filters

## Selection types

- [alliance](alliance_placeholders)
- [attacktype](attacktype_placeholders)
- [audittype](audittype_placeholders)
- [ban](ban_placeholders)
- [bounty](bounty_placeholders)
- [building](building_placeholders)
- [city](city_placeholders)
- [conflict](conflict_placeholders)
- [continent](continent_placeholders)
- [guild](guild_placeholders)
- [guildsetting](guildsetting_placeholders)
- [iattack](iattack_placeholders)
- [militaryunit](militaryunit_placeholders)
- [nation](nation_placeholders)
- [nationcolor](nationcolor_placeholders)
- [nationlist](nationlist_placeholders)
- [nationoralliance](nationoralliance_placeholders)
- [project](project_placeholders)
- [resourcetype](resourcetype_placeholders)
- [taxbracket](taxbracket_placeholders)
- [taxdeposit](taxdeposit_placeholders)
- [trade](trade_placeholders)
- [transaction](transaction_placeholders)
- [treasure](treasure_placeholders)
- [treaty](treaty_placeholders)
- [treatytype](treatytype_placeholders)
- [user](user_placeholders)
- [war](war_placeholders)

## Tab autofill

Populate a sheet's tabs based on the first row column

- Each tab can have 1 selection. See the list above for supported types
- Enter placeholders in the first row, for example, `{nation}` is a placeholder for a nation selection.
- Placeholders can be combined with formulas.
- Use `$row` or `$column` to reference the current row or column
![Column Placeholder](column_placeholders.png)
- The tab name **must** be the type, colon, followed by the comma-separated selection
![Tab Selection](tab_selection.png)

Run the command:


| :books:  Generate or update a spreadsheet from a url... |
|-|

<details><summary><bold><kbd>/sheet_custom auto</kbd><br></bold></summary><p>Generate or update a spreadsheet from a url<br>Each tab must be a valid selection, prefixed by the type e.g. <code>nation:*</code><br>The first row must have placeholders in each column, such as <code>{nation}</code> <code>{cities}</code> <code>{score}</code></p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br><code>[-s saveSheet]</code> - [boolean](arguments#boolean)</p>

---

</details>

## Selection alias

A name you set for a selection

To reference your named selection, use e.g. `$myAlias` or `select:myAlias`

### Add an alias

<details><summary><bold><kbd>/selection_alias add nation</kbd><br></bold></summary><p>Add an alias for a selection of Nations</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;nations&gt;</code> - [Set](arguments#setdbnation)<br>A comma separated list of nations, alliances and filters</p>

---

</details><details><summary><bold><kbd>/selection_alias add alliance</kbd><br></bold></summary><p>Add an alias for a selection of alliances</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;alliances&gt;</code> - [Set](arguments#setdballiance)<br>A comma separated list of alliances</p>

---

</details><details><summary><bold><kbd>/selection_alias add nationoralliance</kbd><br></bold></summary><p>Add an alias for a selection of NationOrAlliances</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;nationoralliances&gt;</code> - [Set](arguments#setnationoralliance)<br>A comma separated list of nations and alliances</p>

---

</details><details><summary><bold><kbd>/selection_alias add continent</kbd><br></bold></summary><p>Add an alias for a selection of continents</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;continents&gt;</code> - [Set](arguments#setcontinent)<br>A comma separated list of continents, or <code>*</code></p>

---

</details><details><summary><bold><kbd>/selection_alias add guild</kbd><br></bold></summary><p>Add an alias for a selection of guilds</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;guilds&gt;</code> - [Set](arguments#setguilddb)<br>TODO CM Ref</p>

---

</details><details><summary><bold><kbd>/selection_alias add project</kbd><br></bold></summary><p>Add an alias for a selection of Projects</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;projects&gt;</code> - [Set](arguments#setproject)<br>A comma separated list of nation projects</p>

---

</details><details><summary><bold><kbd>/selection_alias add treaty</kbd><br></bold></summary><p>Add an alias for a selection of treaties</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;treaties&gt;</code> - [Set](arguments#settreaty)<br>TODO CM REF</p>

---

</details><details><summary><bold><kbd>/selection_alias add ban</kbd><br></bold></summary><p>Add an alias for a selection of bans</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;bans&gt;</code> - [Set](arguments#setdbban)<br>TODO CM REF</p>

---

</details><details><summary><bold><kbd>/selection_alias add resourcetype</kbd><br></bold></summary><p>Add an alias for a selection of resources</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;resources&gt;</code> - [Set](arguments#setresourcetype)<br>TODO CM REF</p>

---

</details><details><summary><bold><kbd>/selection_alias add attacktype</kbd><br></bold></summary><p>Add an alias for a selection of attack types</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;attack_types&gt;</code> - [Set](arguments#setattacktype)<br>A comma separated list of attack types</p>

---

</details><details><summary><bold><kbd>/selection_alias add militaryunit</kbd><br></bold></summary><p>Add an alias for a selection of Military Units</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;military_units&gt;</code> - [Set](arguments#setmilitaryunit)<br>A comma separated list of military units</p>

---

</details><details><summary><bold><kbd>/selection_alias add treatytype</kbd><br></bold></summary><p>Add an alias for a selection of Treaty Types</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;treaty_types&gt;</code> - [Set](arguments#settreatytype)<br>TODO CM REF</p>

---

</details><details><summary><bold><kbd>/selection_alias add treasure</kbd><br></bold></summary><p>Add an alias for a selection of Treasures</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;treasures&gt;</code> - [Set](arguments#setdbtreasure)<br>TODO CM REF</p>

---

</details><details><summary><bold><kbd>/selection_alias add nationcolor</kbd><br></bold></summary><p>Add an alias for a selection of Nation Colors</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;colors&gt;</code> - [Set](arguments#setnationcolor)<br>TODO CM REF</p>

---

</details><details><summary><bold><kbd>/selection_alias add building</kbd><br></bold></summary><p>Add an alias for a selection of Buildings</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;Buildings&gt;</code> - [Set](arguments#setbuilding)<br>A comma separated list of building types</p>

---

</details><details><summary><bold><kbd>/selection_alias add audittype</kbd><br></bold></summary><p>Add an alias for a selection of Audit Types</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;audit_types&gt;</code> - [Set](arguments#setaudittype)<br>A comma separated list of audit types</p>

---

</details><details><summary><bold><kbd>/selection_alias add nationlist</kbd><br></bold></summary><p>Add an alias for a selection of nationlists</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;nationlists&gt;</code> - [Set](arguments#setnationlist)<br>TODO CM REF</p>

---

</details><details><summary><bold><kbd>/selection_alias add bounty</kbd><br></bold></summary><p>Add an alias for a selection of bounties</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;bounties&gt;</code> - [Set](arguments#setdbbounty)<br>TODO CM REF</p>

---

</details><details><summary><bold><kbd>/selection_alias add city</kbd><br></bold></summary><p>Add an alias for a selection of cities</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;cities&gt;</code> - [Set](arguments#setdbcity)<br>TODO CM REF</p>

---

</details><details><summary><bold><kbd>/selection_alias add taxbracket</kbd><br></bold></summary><p>Add an alias for a selection of tax brackets</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;taxbrackets&gt;</code> - [Set](arguments#settaxbracket)<br>TODO CM REF</p>

---

</details><details><summary><bold><kbd>/selection_alias add user</kbd><br></bold></summary><p>Add an alias for a selection of users</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;users&gt;</code> - [Set](arguments#setuserwrapper)<br>TODO CM REF</p>

---

</details>

| :books:  Add an alias for a selection of tax records |
|-|

<details><summary><bold><kbd>/selection_alias add taxdeposit</kbd><br></bold></summary><p>Add an alias for a selection of tax records</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;taxes&gt;</code> - [Set](arguments#settaxdeposit)<br>TODO CM REF</p>

---

</details>

| :books:  Add an alias for a selection of attacks |
|-|

<details><summary><bold><kbd>/selection_alias add iattack</kbd><br></bold></summary><p>Add an alias for a selection of attacks</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;attacks&gt;</code> - [Set](arguments#setiattack)<br>TODO CM REF</p>

---

</details>

| :books:  Add an alias for a selection of wars |
|-|

<details><summary><bold><kbd>/selection_alias add war</kbd><br></bold></summary><p>Add an alias for a selection of wars</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;wars&gt;</code> - [Set](arguments#setdbwar)<br>TODO CM REF</p>

---

</details>

### List or remove aliases

| :books:  List selection aliases for this guild |
|-|

<details><summary><bold><kbd>/selection_alias list</kbd><br></bold></summary><p>List selection aliases for this guild</p><p><strong>Arguments:</strong></p><p><code>[type]</code> - [Class[PlaceholderType]](arguments#classplaceholdertype)<br>An entity type for a placeholder<br>Used for sheets or formatted messages</p>

---

</details>

| :books:  View a custom sheet |
|-|

<details><summary><bold><kbd>/selection_alias remove</kbd><br></bold></summary><p>View a custom sheet</p><p><strong>Arguments:</strong></p><p><code>&lt;selection&gt;</code> - [SelectionAlias](arguments#selectionalias)<br>A selection alias name that has been created in this guild<br>Used to reference a list of nations or other entities that can be used in commands and sheets<br>If the command supports it, you can specify a new selection alias inline e.g. <code>nation:*,#cities&gt;10</code></p>

---

</details>

| :books:  Rename a selection alias |
|-|

<details><summary><bold><kbd>/selection_alias rename</kbd><br></bold></summary><p>Rename a selection alias</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [SelectionAlias](arguments#selectionalias)<br>A selection alias name that has been created in this guild<br>Used to reference a list of nations or other entities that can be used in commands and sheets<br>If the command supports it, you can specify a new selection alias inline e.g. <code>nation:*,#cities&gt;10</code><br><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text</p>

---

</details>

# Sheet templates

A list of columns

See the type pages above for supported placeholders

Use `$row` and `$column` to reference the current row and column

Templates are used alongside a selection to create a sheet tab

## Add columns to a template

A template will be created if one does not already exist

Use the add command multiple times to add more than 25 columns

<details><summary><bold><kbd>/sheet_template add nation</kbd><br></bold></summary><p>Add columns to a Nation sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[column1]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>/help find_nation_placeholder</code><br><code>[column2]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column3]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column4]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column5]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column6]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column7]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column8]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column9]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column10]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column11]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column12]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column13]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column14]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column15]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column16]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column17]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column18]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column19]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column20]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column21]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column22]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column23]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)<br><code>[column24]</code> - [TypedFunction](arguments#typedfunctiondbnation-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add alliance</kbd><br></bold></summary><p>Add columns to a Alliance sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[column1]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><br><code>[column2]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column3]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column4]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column5]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column6]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column7]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column8]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column9]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column10]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column11]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column12]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column13]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column14]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column15]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column16]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column17]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column18]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column19]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column20]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column21]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column22]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column23]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)<br><code>[column24]</code> - [TypedFunction](arguments#typedfunctiondballiance-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add nationoralliance</kbd><br></bold></summary><p>Add columns to a NationOrAlliance sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br>TODO<br><code>[b]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctionnationoralliance-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add continent</kbd><br></bold></summary><p>Add columns to a Continent sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctioncontinent-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add guild</kbd><br></bold></summary><p>Add columns to a Guild sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br>TODO CM Ref<br><code>[b]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctionguilddb-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add project</kbd><br></bold></summary><p>Add columns to a Project sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctionproject-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctionproject-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add treaty</kbd><br></bold></summary><p>Add columns to a Treaty sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctiontreaty-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add ban</kbd><br></bold></summary><p>Add columns to a Ban sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctiondbban-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctiondbban-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add resourcetype</kbd><br></bold></summary><p>Add columns to a Resource sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctionresourcetype-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add attacktype</kbd><br></bold></summary><p>Add columns to a AttackType sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctionattacktype-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add militaryunit</kbd><br></bold></summary><p>Add columns to a Military Unit sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctionmilitaryunit-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add treatytype</kbd><br></bold></summary><p>Add columns to a TreatyType sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctiontreatytype-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add treasure</kbd><br></bold></summary><p>Add columns to a treasure sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctiondbtreasure-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add nationcolor</kbd><br></bold></summary><p>Add columns to a Nation Color sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctionnationcolor-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add building</kbd><br></bold></summary><p>Add columns to a Building sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctionbuilding-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add audittype</kbd><br></bold></summary><p>Add columns to a Audit Type sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctionaudittype-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add nationlist</kbd><br></bold></summary><p>Add columns to a NationList sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctionnationlist-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add bounty</kbd><br></bold></summary><p>Add columns to a bounty sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctiondbbounty-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add city</kbd><br></bold></summary><p>Add columns to a City sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctiondbcity-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add taxbracket</kbd><br></bold></summary><p>Add columns to a TaxBracket sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctiontaxbracket-string)</p>

---

</details><details><summary><bold><kbd>/sheet_template add user</kbd><br></bold></summary><p>Add columns to a User sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctionuserwrapper-string)</p>

---

</details>

| :books:  Add columns to a Bank TaxDeposit sheet |
|-|

<details><summary><bold><kbd>/sheet_template add taxdeposit</kbd><br></bold></summary><p>Add columns to a Bank TaxDeposit sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctiontaxdeposit-string)</p>

---

</details>

| :books:  Add columns to an Attack sheet |
|-|

<details><summary><bold><kbd>/sheet_template add iattack</kbd><br></bold></summary><p>Add columns to an Attack sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctioniattack-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctioniattack-string)</p>

---

</details>

| :books:  Add columns to a War sheet |
|-|

<details><summary><bold><kbd>/sheet_template add war</kbd><br></bold></summary><p>Add columns to a War sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[a]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br>TODO CM REF<br><code>[b]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[c]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[d]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[e]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[f]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[g]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[h]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[i]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[j]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[k]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[l]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[m]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[n]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[o]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[p]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[q]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[r]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[s]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[t]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[u]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[v]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[w]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)<br><code>[x]</code> - [TypedFunction](arguments#typedfunctiondbwar-string)</p>

---

</details>

### View, list, remove or modify a template

| :books:  View a sheet template |
|-|

<details><summary><bold><kbd>/sheet_template view</kbd><br></bold></summary><p>View a sheet template</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline</p>

---

</details>

| :books:  List sheet templates for this guild |
|-|

<details><summary><bold><kbd>/sheet_template list</kbd><br></bold></summary><p>List sheet templates for this guild</p><p><strong>Arguments:</strong></p><p><code>[type]</code> - [Class[PlaceholderType]](arguments#classplaceholdertype)<br>An entity type for a placeholder<br>Used for sheets or formatted messages</p>

---

</details>

| :books:  Delete a sheet template |
|-|

<details><summary><bold><kbd>/sheet_template remove</kbd><br></bold></summary><p>Delete a sheet template</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline</p>

---

</details>

| :books:  Remove columns in a sheet template |
|-|

<details><summary><bold><kbd>/sheet_template remove_column</kbd><br></bold></summary><p>Remove columns in a sheet template</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>&lt;columns&gt;</code> - [List](arguments#listinteger)<br>A list of whole numbers (comma separated)</p>

---

</details>

| :books:  Rename a sheet template |
|-|

<details><summary><bold><kbd>/sheet_template rename</kbd><br></bold></summary><p>Rename a sheet template</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text</p>

---

</details>

# Creating tabbed sheet

| :books:  Add a tab to a custom sheet... |
|-|

<details><summary><bold><kbd>/sheet_custom add_tab</kbd><br></bold></summary><p>Add a tab to a custom sheet<br>Tabs are named and are comprised of a selection alias (rows) and a sheet template (columns)<br>You must create a selection alias and sheet template first<br>Sheets must be generated/updated with the update command</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [CustomSheet](arguments#customsheet)<br>A custom sheet name that has been created in this guild<br>Custom sheets have named tabs comprised of template-selection pairs<br><code>&lt;tabName&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>&lt;select&gt;</code> - [SelectionAlias](arguments#selectionalias)<br>A selection alias name that has been created in this guild<br>Used to reference a list of nations or other entities that can be used in commands and sheets<br>If the command supports it, you can specify a new selection alias inline e.g. <code>nation:*,#cities&gt;10</code><br><code>&lt;columns&gt;</code> - [SheetTemplate](arguments#sheettemplate)<br>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br>If the command supports it, you can specify a new template inline<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Update the tabs in a custom sheet and return the url... |
|-|

<details><summary><bold><kbd>/sheet_custom update</kbd><br></bold></summary><p>Update the tabs in a custom sheet and return the url<br>A sheet update may produce errors if a selection is no longer valid<br>Tabs in the google sheet which aren&apos;t registered will be ignored</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [CustomSheet](arguments#customsheet)<br>A custom sheet name that has been created in this guild<br>Custom sheets have named tabs comprised of template-selection pairs</p>

---

</details>

## List and view custom sheets

| :books:  List custom sheets for this guild |
|-|

<details><summary><bold><kbd>/sheet_custom list</kbd><br></bold></summary><p>List custom sheets for this guild</p><p><code>This command has no arguments</code></p>

---

</details>

| :books:  Get the google sheet url and view the tabs for a custom sheet, and their respective selection alias (rows) and sheet template (columns) |
|-|

<details><summary><bold><kbd>/sheet_custom view</kbd><br></bold></summary><p>Get the google sheet url and view the tabs for a custom sheet, and their respective selection alias (rows) and sheet template (columns)</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [CustomSheet](arguments#customsheet)<br>A custom sheet name that has been created in this guild<br>Custom sheets have named tabs comprised of template-selection pairs</p>

---

</details>

## Remove a tab from a sheet

| :books:  Unregister a tab from a custom sheet... |
|-|

<details><summary><bold><kbd>/sheet_custom remove_tab</kbd><br></bold></summary><p>Unregister a tab from a custom sheet<br>The tab wont be deleted from the google sheet, but it will no longer be updated. You may manually delete it from the google sheet</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [CustomSheet](arguments#customsheet)<br>A custom sheet name that has been created in this guild<br>Custom sheets have named tabs comprised of template-selection pairs<br><code>&lt;tabName&gt;</code> - [String](arguments#string)<br>A single line of text</p>

---

</details>