<bold style="color:red">NOT PUBLICLY AVAILABLE. The documentation below applies to a feature currently in development, and not yet available for public use</bold>
- Use premade selections and sheet templates (WIP)
- Select the data you want in your sheet
- Select the columns you want for that data
- Add it as a tab in a custom sheet
- Update the sheet's tabs using a command
- Update your selection or columns at any time


# Premade sheet templates/selections

To be added. NOT currently working with custom sheet templates. For now: See the various disunified sheet commands below

<details><summary>Internal Affairs Sheets</summary><p><code>/audit sheet</code><br><code>/sheets_ia daychange</code><br><code>/sheets_ia activitysheet</code><br><code>/sheets_ia activitysheetfromid</code></p></details>

<details><summary>Milcom Sheets</summary><p><code>/sheets_milcom mmrsheet</code><br><code>/sheets_milcom warchestsheet</code><br><code>/sheets_milcom warsheet</code><br><code>/war sheet blitzsheet</code><br><code>/war sheet validate</code><br><code>/sheets_milcom combatantsheet</code><br><code>/sheets_milcom intelopsheet</code><br><code>/sheets_milcom spysheet</code><br><code>/sheets_milcom listspytargets</code><br><code>/sheets_milcom convertdtcspysheet</code><br><code>/sheets_milcom converthidudespysheet</code><br><code>/sheets_milcom converttkrspysheet</code><br><code>/sheets_milcom validatespyblitzsheet</code><br><code>/audit hasnotboughtspies</code><br><code>/sheets_milcom warcostbyalliancesheet</code><br><code>/sheets_milcom warcostbyresourcesheet</code><br><code>/sheets_milcom warcostsheet</code><br><code>/sheets_milcom lootvaluesheet</code><br><code>/sheets_milcom desertersheet</code></p></details>

<details><summary>Econ Sheets</summary><p><code>/escrow view_sheet</code><br><code>/sheets_econ warchestsheet</code><br><code>/sheets_econ stockpilesheet</code><br><code>/sheets_econ revenuesheet</code><br><code>/sheets_econ taxbracketsheet</code><br><code>/sheets_econ taxrevenue</code><br><code>/sheets_econ taxrecords</code><br><code>/tax deposits</code><br><code>/sheets_econ projectsheet</code><br><code>/sheets_econ projectcostcsv</code><br><code>/bank records</code><br><code>/sheets_econ getingamenationtransfers</code><br><code>/sheets_econ getingametransactions</code><br><code>/sheets_econ ingamenationtransfersbyreceiver</code><br><code>/sheets_econ ingamenationtransfersbysender</code><br><code>/sheets_econ warreimbursebynationcsv</code></p></details>

<details><summary>General sheets</summary><p><code>/nation sheet nationsheet</code><br><code>/sheets_ia alliancesheet</code><br><code>/alliance stats alliancenationssheet</code><br><code>/report sheet generate</code><br><code>/report loan sheet</code></p></details>

# Statistic sheets

Add `attachCsv: True` for any graph command to attach a csv file of the selected data

# Selections

Selections are used for sheets, and as inputs to certain commands (such as a selection of nations)

Use a comma separated list of ids/names, alongside filters to select records, entities, or types

See a page below for syntax and a list of supported filters

## Selection types

- [Locutus/Wiki/nationlist_placeholders](../wiki/nationlist_placeholders)
- [Locutus/Wiki/nationoralliance_placeholders](../wiki/nationoralliance_placeholders)
- [Locutus/Wiki/user_placeholders](../wiki/user_placeholders)
- [Locutus/Wiki/treasure_placeholders](../wiki/treasure_placeholders)
- [Locutus/Wiki/project_placeholders](../wiki/project_placeholders)
- [Locutus/Wiki/resourcetype_placeholders](../wiki/resourcetype_placeholders)
- [Locutus/Wiki/taxbracket_placeholders](../wiki/taxbracket_placeholders)
- [Locutus/Wiki/nationcolor_placeholders](../wiki/nationcolor_placeholders)
- [Locutus/Wiki/bounty_placeholders](../wiki/bounty_placeholders)
- [Locutus/Wiki/attacktype_placeholders](../wiki/attacktype_placeholders)
- [Locutus/Wiki/city_placeholders](../wiki/city_placeholders)
- [Locutus/Wiki/taxdeposit_placeholders](../wiki/taxdeposit_placeholders)
- [Locutus/Wiki/treaty_placeholders](../wiki/treaty_placeholders)
- [Locutus/Wiki/treatytype_placeholders](../wiki/treatytype_placeholders)
- [Locutus/Wiki/iattack_placeholders](../wiki/iattack_placeholders)
- [Locutus/Wiki/militaryunit_placeholders](../wiki/militaryunit_placeholders)
- [Locutus/Wiki/transaction2_placeholders](../wiki/transaction2_placeholders)
- [Locutus/Wiki/guild_placeholders](../wiki/guild_placeholders)
- [Locutus/Wiki/continent_placeholders](../wiki/continent_placeholders)
- [Locutus/Wiki/nation_placeholders](../wiki/nation_placeholders)
- [Locutus/Wiki/building_placeholders](../wiki/building_placeholders)
- [Locutus/Wiki/war_placeholders](../wiki/war_placeholders)
- [Locutus/Wiki/ban_placeholders](../wiki/ban_placeholders)
- [Locutus/Wiki/alliance_placeholders](../wiki/alliance_placeholders)
- [Locutus/Wiki/audittype_placeholders](../wiki/audittype_placeholders)
- [Locutus/Wiki/trade_placeholders](../wiki/trade_placeholders)

## Selection alias

A name you set for a selection

To reference your named selection, use e.g. `$myAlias` or `select:myAlias`

### Add an alias

| :books:  Add an alias for a selection of Nations |
|-|

<details><summary><bold><kbd>/selection_alias add nation</kbd><br></bold></summary><p>Add an alias for a selection of Nations</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;nations&gt;</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of alliances |
|-|

<details><summary><bold><kbd>/selection_alias add alliance</kbd><br></bold></summary><p>Add an alias for a selection of alliances</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;alliances&gt;</code> - <a href="https://t.ly/maKT#setdballiance">Set</a></p><blockquote>A comma separated list of alliances<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of NationOrAlliances |
|-|

<details><summary><bold><kbd>/selection_alias add nationoralliance</kbd><br></bold></summary><p>Add an alias for a selection of NationOrAlliances</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;nationoralliances&gt;</code> - <a href="https://t.ly/maKT#setnationoralliance">Set</a></p><blockquote>A comma separated list of nations and alliances<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of continents |
|-|

<details><summary><bold><kbd>/selection_alias add continent</kbd><br></bold></summary><p>Add an alias for a selection of continents</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;continents&gt;</code> - <a href="https://t.ly/maKT#setcontinent">Set</a></p><blockquote>A comma separated list of continents, or `*`<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of guilds |
|-|

<details><summary><bold><kbd>/selection_alias add guild</kbd><br></bold></summary><p>Add an alias for a selection of guilds</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;guilds&gt;</code> - <a href="https://t.ly/maKT#setguilddb">Set</a></p><blockquote>TODO CM Ref<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of Projects |
|-|

<details><summary><bold><kbd>/selection_alias add project</kbd><br></bold></summary><p>Add an alias for a selection of Projects</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;projects&gt;</code> - <a href="https://t.ly/maKT#setproject">Set</a></p><blockquote>A comma separated list of nation projects<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of treaties |
|-|

<details><summary><bold><kbd>/selection_alias add treaty</kbd><br></bold></summary><p>Add an alias for a selection of treaties</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;treaties&gt;</code> - <a href="https://t.ly/maKT#settreaty">Set</a></p><blockquote>TODO CM REF<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of bans |
|-|

<details><summary><bold><kbd>/selection_alias add ban</kbd><br></bold></summary><p>Add an alias for a selection of bans</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;bans&gt;</code> - <a href="https://t.ly/maKT#setdbban">Set</a></p><blockquote>TODO CM REF<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of resources |
|-|

<details><summary><bold><kbd>/selection_alias add resourcetype</kbd><br></bold></summary><p>Add an alias for a selection of resources</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;resources&gt;</code> - <a href="https://t.ly/maKT#setresourcetype">Set</a></p><blockquote>TODO CM REF<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of attack types |
|-|

<details><summary><bold><kbd>/selection_alias add attacktype</kbd><br></bold></summary><p>Add an alias for a selection of attack types</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;attack_types&gt;</code> - <a href="https://t.ly/maKT#setattacktype">Set</a></p><blockquote>A comma separated list of attack types<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of Military Units |
|-|

<details><summary><bold><kbd>/selection_alias add militaryunit</kbd><br></bold></summary><p>Add an alias for a selection of Military Units</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;military_units&gt;</code> - <a href="https://t.ly/maKT#setmilitaryunit">Set</a></p><blockquote>A comma separated list of military units<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of Treaty Types |
|-|

<details><summary><bold><kbd>/selection_alias add treatytype</kbd><br></bold></summary><p>Add an alias for a selection of Treaty Types</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;treaty_types&gt;</code> - <a href="https://t.ly/maKT#settreatytype">Set</a></p><blockquote>TODO CM REF<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of Treasures |
|-|

<details><summary><bold><kbd>/selection_alias add treasure</kbd><br></bold></summary><p>Add an alias for a selection of Treasures</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;treasures&gt;</code> - <a href="https://t.ly/maKT#setdbtreasure">Set</a></p><blockquote>TODO CM REF<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of Nation Colors |
|-|

<details><summary><bold><kbd>/selection_alias add nationcolor</kbd><br></bold></summary><p>Add an alias for a selection of Nation Colors</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;colors&gt;</code> - <a href="https://t.ly/maKT#setnationcolor">Set</a></p><blockquote>TODO CM REF<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of Buildings |
|-|

<details><summary><bold><kbd>/selection_alias add building</kbd><br></bold></summary><p>Add an alias for a selection of Buildings</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;Buildings&gt;</code> - <a href="https://t.ly/maKT#setbuilding">Set</a></p><blockquote>A comma separated list of building types<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of Audit Types |
|-|

<details><summary><bold><kbd>/selection_alias add audittype</kbd><br></bold></summary><p>Add an alias for a selection of Audit Types</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;audit_types&gt;</code> - <a href="https://t.ly/maKT#setaudittype">Set</a></p><blockquote>A comma separated list of audit types<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of nationlists |
|-|

<details><summary><bold><kbd>/selection_alias add nationlist</kbd><br></bold></summary><p>Add an alias for a selection of nationlists</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;nationlists&gt;</code> - <a href="https://t.ly/maKT#setnationlist">Set</a></p><blockquote>TODO CM REF<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of bounties |
|-|

<details><summary><bold><kbd>/selection_alias add bounty</kbd><br></bold></summary><p>Add an alias for a selection of bounties</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;bounties&gt;</code> - <a href="https://t.ly/maKT#setdbbounty">Set</a></p><blockquote>TODO CM REF<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of cities |
|-|

<details><summary><bold><kbd>/selection_alias add city</kbd><br></bold></summary><p>Add an alias for a selection of cities</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;cities&gt;</code> - <a href="https://t.ly/maKT#setdbcity">Set</a></p><blockquote>TODO CM REF<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of tax brackets |
|-|

<details><summary><bold><kbd>/selection_alias add taxbracket</kbd><br></bold></summary><p>Add an alias for a selection of tax brackets</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;taxbrackets&gt;</code> - <a href="https://t.ly/maKT#settaxbracket">Set</a></p><blockquote>TODO CM REF<br></blockquote>

---

</details>

| :books:  Add an alias for a selection of users |
|-|

<details><summary><bold><kbd>/selection_alias add user</kbd><br></bold></summary><p>Add an alias for a selection of users</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;users&gt;</code> - <a href="https://t.ly/maKT#setuserwrapper">Set</a></p><blockquote>TODO CM REF<br></blockquote>

---

</details>

### List or remove aliases

| :books:  List custom selections |
|-|

<details><summary><bold><kbd>/selection_alias list</kbd><br></bold></summary><p>List custom selections</p><p><strong>Arguments:</strong></p><p><code>[type]</code> - <a href="https://t.ly/maKT#classplaceholdertype">Class[PlaceholderType]</a></p><blockquote>An entity type for a placeholder<br>Used for sheets or formatted messages<br></blockquote>

---

</details>

| :books:  View a custom sheet |
|-|

<details><summary><bold><kbd>/selection_alias remove</kbd><br></bold></summary><p>View a custom sheet</p><p><strong>Arguments:</strong></p><p><code>&lt;selection&gt;</code> - <a href="https://t.ly/maKT#selectionalias">SelectionAlias</a></p><blockquote>A selection alias name that has been created in this guild<br>A selection alias is used to reference a list of nations or other entities that can be used in commands and sheets<br></blockquote>

---

</details>

# Sheet templates

A list of columns

See the type pages above for supported placeholders

Use `{row}` and `{column}` to reference the current row and column

Templates are used alongside a selection to create a sheet tab

## Add columns to a template

A template will be created if one does not already exist

Use the add command multiple times to add more than 25 columns

| :books:  Add columns to a Nation sheet |
|-|

<details><summary><bold><kbd>/sheet_template add nation</kbd><br></bold></summary><p>Add columns to a Nation sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[column1]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><blockquote>`/help find_nation_placeholder`<br></blockquote><p><code>[column2]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column3]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column4]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column5]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column6]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column7]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column8]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column9]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column10]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column11]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column12]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column13]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column14]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column15]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column16]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column17]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column18]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column19]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column20]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column21]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column22]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column23]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p><p><code>[column24]</code> - <a href="https://t.ly/maKT#typedfunctiondbnation-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a Alliance sheet |
|-|

<details><summary><bold><kbd>/sheet_template add alliance</kbd><br></bold></summary><p>Add columns to a Alliance sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[column1]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><blockquote><br></blockquote><p><code>[column2]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column3]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column4]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column5]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column6]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column7]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column8]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column9]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column10]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column11]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column12]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column13]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column14]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column15]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column16]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column17]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column18]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column19]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column20]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column21]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column22]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column23]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p><p><code>[column24]</code> - <a href="https://t.ly/maKT#typedfunctiondballiance-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a NationOrAlliance sheet |
|-|

<details><summary><bold><kbd>/sheet_template add nationoralliance</kbd><br></bold></summary><p>Add columns to a NationOrAlliance sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><blockquote>TODO<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctionnationoralliance-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a Continent sheet |
|-|

<details><summary><bold><kbd>/sheet_template add continent</kbd><br></bold></summary><p>Add columns to a Continent sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctioncontinent-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a Guild sheet |
|-|

<details><summary><bold><kbd>/sheet_template add guild</kbd><br></bold></summary><p>Add columns to a Guild sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><blockquote>TODO CM Ref<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctionguilddb-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a Project sheet |
|-|

<details><summary><bold><kbd>/sheet_template add project</kbd><br></bold></summary><p>Add columns to a Project sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctionproject-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a Treaty sheet |
|-|

<details><summary><bold><kbd>/sheet_template add treaty</kbd><br></bold></summary><p>Add columns to a Treaty sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctiontreaty-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a Ban sheet |
|-|

<details><summary><bold><kbd>/sheet_template add ban</kbd><br></bold></summary><p>Add columns to a Ban sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctiondbban-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a Resource sheet |
|-|

<details><summary><bold><kbd>/sheet_template add resourcetype</kbd><br></bold></summary><p>Add columns to a Resource sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctionresourcetype-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a AttackType sheet |
|-|

<details><summary><bold><kbd>/sheet_template add attacktype</kbd><br></bold></summary><p>Add columns to a AttackType sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctionattacktype-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a Military Unit sheet |
|-|

<details><summary><bold><kbd>/sheet_template add militaryunit</kbd><br></bold></summary><p>Add columns to a Military Unit sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctionmilitaryunit-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a TreatyType sheet |
|-|

<details><summary><bold><kbd>/sheet_template add treatytype</kbd><br></bold></summary><p>Add columns to a TreatyType sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctiontreatytype-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a treasure sheet |
|-|

<details><summary><bold><kbd>/sheet_template add treasure</kbd><br></bold></summary><p>Add columns to a treasure sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctiondbtreasure-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a Nation Color sheet |
|-|

<details><summary><bold><kbd>/sheet_template add nationcolor</kbd><br></bold></summary><p>Add columns to a Nation Color sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctionnationcolor-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a Building sheet |
|-|

<details><summary><bold><kbd>/sheet_template add building</kbd><br></bold></summary><p>Add columns to a Building sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctionbuilding-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a Audit Type sheet |
|-|

<details><summary><bold><kbd>/sheet_template add audittype</kbd><br></bold></summary><p>Add columns to a Audit Type sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctionaudittype-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a NationList sheet |
|-|

<details><summary><bold><kbd>/sheet_template add nationlist</kbd><br></bold></summary><p>Add columns to a NationList sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctionnationlist-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a bounty sheet |
|-|

<details><summary><bold><kbd>/sheet_template add bounty</kbd><br></bold></summary><p>Add columns to a bounty sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctiondbbounty-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a City sheet |
|-|

<details><summary><bold><kbd>/sheet_template add city</kbd><br></bold></summary><p>Add columns to a City sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctiondbcity-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a TaxBracket sheet |
|-|

<details><summary><bold><kbd>/sheet_template add taxbracket</kbd><br></bold></summary><p>Add columns to a TaxBracket sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctiontaxbracket-string">TypedFunction</a></p>

---

</details>

| :books:  Add columns to a User sheet |
|-|

<details><summary><bold><kbd>/sheet_template add user</kbd><br></bold></summary><p>Add columns to a User sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[a]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><blockquote>TODO CM REF<br></blockquote><p><code>[b]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[c]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[d]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[e]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[f]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[g]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[h]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[i]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[j]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[k]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[l]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[m]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[n]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[o]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[p]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[q]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[r]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[s]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[t]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[u]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[v]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[w]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p><p><code>[x]</code> - <a href="https://t.ly/maKT#typedfunctionuserwrapper-string">TypedFunction</a></p>

---

</details>

### View, list, remove or modify a template

| :books:  View a custom sheet |
|-|

<details><summary><bold><kbd>/sheet_template view</kbd><br></bold></summary><p>View a custom sheet</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote>

---

</details>

| :books:  List custom sheets |
|-|

<details><summary><bold><kbd>/sheet_template list</kbd><br></bold></summary><p>List custom sheets</p><p><strong>Arguments:</strong></p><p><code>[type]</code> - <a href="https://t.ly/maKT#classplaceholdertype">Class[PlaceholderType]</a></p><blockquote>An entity type for a placeholder<br>Used for sheets or formatted messages<br></blockquote>

---

</details>

| :books:  Delete a custom spreadsheet |
|-|

<details><summary><bold><kbd>/sheet_template remove</kbd><br></bold></summary><p>Delete a custom spreadsheet</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote>

---

</details>

| :books:  Delete columns in a custom sheet |
|-|

<details><summary><bold><kbd>/sheet_template remove_column</kbd><br></bold></summary><p>Delete columns in a custom sheet</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>&lt;columns&gt;</code> - <a href="https://t.ly/maKT#listinteger">List</a></p><blockquote>A list of whole numbers (comma separated)<br></blockquote>

---

</details>

# Creating tabbed sheet

<details><summary><bold><kbd>/sheet_custom add_tab</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="https://t.ly/maKT#customsheet">CustomSheet</a></p><blockquote>A custom sheet name that has been created in this guild<br>Custom sheets have named tabs comprised of template-selection pairs<br></blockquote><p><code>&lt;tabName&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>&lt;alias&gt;</code> - <a href="https://t.ly/maKT#selectionalias">SelectionAlias</a></p><blockquote>A selection alias name that has been created in this guild<br>A selection alias is used to reference a list of nations or other entities that can be used in commands and sheets<br></blockquote><p><code>&lt;template&gt;</code> - <a href="https://t.ly/maKT#sheettemplate">SheetTemplate</a></p><blockquote>A sheet template name that has been created in this guild<br>Sheet templates are column formats for a sheet<br>Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

<details><summary><bold><kbd>/sheet_custom update</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="https://t.ly/maKT#customsheet">CustomSheet</a></p><blockquote>A custom sheet name that has been created in this guild<br>Custom sheets have named tabs comprised of template-selection pairs<br></blockquote>

---

</details>

## List and view custom sheets

| :books:  List custom sheets |
|-|

<details><summary><bold><kbd>/sheet_custom list</kbd><br></bold></summary><p>List custom sheets</p><p><code>This command has no arguments</code></p>

---

</details>

<details><summary><bold><kbd>/sheet_custom view</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="https://t.ly/maKT#customsheet">CustomSheet</a></p><blockquote>A custom sheet name that has been created in this guild<br>Custom sheets have named tabs comprised of template-selection pairs<br></blockquote>

---

</details>

## Remove a tab from a sheet

<details><summary><bold><kbd>/sheet_custom remove_tab</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="https://t.ly/maKT#customsheet">CustomSheet</a></p><blockquote>A custom sheet name that has been created in this guild<br>Custom sheets have named tabs comprised of template-selection pairs<br></blockquote><p><code>&lt;tabName&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote>

---

</details>