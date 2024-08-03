- Viewing tax records
- Viewing tax revenue
- Tax bracket accounts for growth circles
- Including all or a portion of taxes in member deposits using internal tax rates
 - Default or per nation internal tax rates
 - Setting a nations tax bracket or internal tax rate
- Adjusting or resetting deposits
- Automated conditional assigning of member tax brackets and internal tax rates
- Letting members change their bracket

# Prerequisites

Register your alliance id and api key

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

# Viewing tax records for a nation

| :books:  View a nation's taxability, in-game tax rate, and internal tax-rate |
|-|

<details><summary><bold><kbd>/tax info</kbd><br></bold></summary><p>View a nation&apos;s taxability, in-game tax rate, and internal tax-rate</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - [DBNation](arguments#dbnation)<br>nation id, name or url</p>

---

</details>

| :books:  Get a sheet of a nation's in-game tax records and full resource amounts over a period |
|-|

<details><summary><bold><kbd>/tax records</kbd><br></bold></summary><p>Get a sheet of a nation&apos;s in-game tax records and full resource amounts over a period</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - [DBNation](arguments#dbnation)<br>nation id, name or url<br><code>[startDate]</code> - [Long[Timestamp]](arguments#longtimestamp)<br>A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br><code>[endDate]</code> - [Long[Timestamp]](arguments#longtimestamp)<br><code>[-s sheet]</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

| :books:  Get a sheet of a nation tax deposits over a period... |
|-|

<details><summary><bold><kbd>/tax deposits</kbd><br></bold></summary><p>Get a sheet of a nation tax deposits over a period<br>If a tax base is set for the nation or alliance then only the portion within member holdings are included by default</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [Set](arguments#setdbnation)<br>A comma separated list of nations, alliances and filters<br><code>[baseTaxRate]</code> - [TaxRate](arguments#taxrate)<br>Set to 0/0 to include all taxes<br>(A tax rate in the form of <code>money/rss</code>)<br><code>[startDate]</code> - [Long[Timestamp]](arguments#longtimestamp)<br>A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br><code>[endDate]</code> - [Long[Timestamp]](arguments#longtimestamp)<br><code>[-s sheet]</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

# View tax brackets / revenue

| :books:  Generate a google sheet of tax revenue for a list of nations |
|-|

<details><summary><bold><kbd>/sheets_econ taxrevenue</kbd><br></bold></summary><p>Generate a google sheet of tax revenue for a list of nations</p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - [Set](arguments#setdbnation)<br>A comma separated list of nations, alliances and filters<br><code>[-s sheet]</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br><code>[-f forceUpdate]</code> - [boolean](arguments#boolean)<br><code>[-u includeUntaxable]</code> - [boolean](arguments#boolean)<br>Include the potential revenue of untaxable nations<br>Assumes 100/100)</p>

---

</details>

| :books:  Generate a sheet of member tax brackets and internal tax rates... |
|-|

<details><summary><bold><kbd>/sheets_econ taxbracketsheet</kbd><br></bold></summary><p>Generate a sheet of member tax brackets and internal tax rates<br><code>note: internal tax rate is the TAX_BASE and determines what % of their taxes is excluded from deposits</code></p><p><strong>Arguments:</strong></p><p><code>[-f force]</code> - [boolean](arguments#boolean)<br><code>[-a includeApplicants]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Setting the tax bracket for a nation

| :books:  List or set your tax bracket.... |
|-|

<details><summary><bold><kbd>/nation set taxbracket</kbd><br></bold></summary><p>List or set your tax bracket.<br>Notes:<br>- Internal tax rate affects what portion of taxes are not included in <code>/deposits check</code> (typically used when 100/100 taxes)<br>- Set the alliance internal tax rate with: <code>/settings key:TAX_BASE</code> (retroactive)<br>- This command is not retroactive and overrides the alliance internal taxrate</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [Set](arguments#setdbnation)<br>A comma separated list of nations, alliances and filters<br><code>[bracket]</code> - [TaxBracket](arguments#taxbracket)<br>A tax id or url<br><code>[internalTaxRate]</code> - [TaxRate](arguments#taxrate)<br>A tax rate in the form of <code>money/rss</code></p>

---

</details>

# Tax bracket accounts

By default, all taxes collected go into the tax bracket account

This can be useful to tracking how much members pay into a growth circle

### Checking bracket balance

Obtain the id of the tax bracket from the alliance's tax page

`/deposits check nationorallianceorguild: tax_id=1234 showcategories: true`

### Withdrawing from the tax bracket account

Use e.g. `taxAccount: tax_id=1234` argument in any transfer slash command e.g.

`/transfer resources receiver: Borg transfer: food=100 taxaccount: tax_id=1234`

Or use e.g. `existingTaxAccount: True` argument to withdraw from the bracket the receiver is currently on

`/transfer resources receiver: Alex transfer: {coal=100,money=10} existingtaxaccount: True force: true`

For the legacy transfer commands `!` add e.g. `tax_id:1234` for a specific tax account, or add `-t` for the receiver's tax account

### Adjusting the balance of a tax bracket account

Use the deposits add command, use a negative amount to subtract

`/deposits add accounts: tax_id=1234 amount: money=100 note: #tax`

# Internal tax rates

- Internal tax rates are used to calculate the amount of taxes to exclude from member balances

- By default, all taxes are excluded in member balances (internal tax rate of 100/100)

- Internal tax rates are absolute threshold. That means only in-game tax rates above the internal rate will go into member balances

 - For example, an internal rate of 25/25, and an in-game tax rate of 25/25 will have ZERO taxes included in member balances

 - An internal tax rate of 0/0 will include all taxes in member balances

## Setting a default internal tax rate

This setting is retroactive, and will affect all previous tax records that lack an internal tax rate

You can make a copy of member deposits beforehand, and correct any member deposits that were affected by the change. See: [Locutus/Wiki/deposits](../wiki/deposits)

| :books:  The internal tax amount ($/rss) in the format e.g. `25/25` to be excluded in deposits.... |
|-|

<details><summary><bold><kbd>/settings_tax tax_base</kbd><br></bold></summary><p>The internal tax amount ($/rss) in the format e.g. <code>25/25</code> to be excluded in deposits.<br>Defaults to <code>100/100</code> (i.e. no taxes are included in depos).<br>Setting is retroactive. See also: </p><p><strong>Arguments:</strong></p><p><code>&lt;taxRate&gt;</code> - [TaxRate](arguments#taxrate)<br>A tax rate in the form of <code>money/rss</code></p>

---

</details>

## Per nation internal tax rate

The internal tax rate can be viewed in the tax bracket sheet (see above)

| :books:  Set nation's internal taxrate... |
|-|

<details><summary><bold><kbd>/nation set taxinternal</kbd><br></bold></summary><p>Set nation&apos;s internal taxrate<br>See also: <code>/nation set taxbracket</code> and <code>/settings key:TAX_BASE</code></p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [Set](arguments#setdbnation)<br>A comma separated list of nations, alliances and filters<br><code>&lt;taxRate&gt;</code> - [TaxRate](arguments#taxrate)<br>A tax rate in the form of <code>money/rss</code></p>

---

</details>

## Adjusting taxes in deposits

Use the deposits add command, use a negative amount to subtract

`/deposits add accounts: https://politicsandwar.com/nation/id=189573 amount: $12.5m note: #tax`

## Resetting taxes in deposits

`/deposits reset nations: Borg ignoregrants: true ignoreloans: true ignoretaxes: false ignorebankdeposits: true ignoreescrow: true`

### See also: [Locutus/Wiki/deposits](../wiki/deposits)

# Automated conditional tax brackets

| :books:  This setting maps nation filters to tax bracket for bulk automation.... |
|-|

<details><summary><bold><kbd>/settings_tax required_tax_bracket</kbd><br></bold></summary><p>This setting maps nation filters to tax bracket for bulk automation.<br>To list nations current rates: <br>To bulk move nations: <br>In the form: <br><code><br>#cities&lt;10:1234<br>#cities&gt;=10:2345<br></code><br>All nation filters are supported (e.g. roles)<br>Priority is first to last (so put defaults at the bottom)</p><p><strong>Arguments:</strong></p><p><code>&lt;brackets&gt;</code> - [Map](arguments#mapnationfilter-integer)<br>A map of nation filters to tax ids<br>All nation filters are supported (e.g. roles)<br>Priority is first to last (so put defaults at the bottom)</p>

---

</details>

| :books:  List the assigned taxrate if REQUIRED_TAX_BRACKET or REQUIRED_INTERNAL_TAXRATE are set... |
|-|

<details><summary><bold><kbd>/tax listbracketauto</kbd><br></bold></summary><p>List the assigned taxrate if REQUIRED_TAX_BRACKET or REQUIRED_INTERNAL_TAXRATE are set<br>Note: this command does set nations brackets. See: <code>/tax setNationBracketAuto</code> and <code>/nation set taxinternalAuto</code> </p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

| :books:  Bulk set nation tax brackets as configured in the guild setting: `REQUIRED_TAX_BRACKET` |
|-|

<details><summary><bold><kbd>/tax setnationbracketauto</kbd><br></bold></summary><p>Bulk set nation tax brackets as configured in the guild setting: <code>REQUIRED_TAX_BRACKET</code></p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - [Set](arguments#setdbnation)<br>The nations to set tax brackets for<br>If not specified, all nations in the alliance will be used<br>(A comma separated list of nations, alliances and filters)<br><code>[-p ping]</code> - [boolean](arguments#boolean)<br>Ping users if their brackets are modified</p>

---

</details>

# Automated conditional internal rates

| :books:  This setting maps nation filters to internal tax rate for bulk automation.... |
|-|

<details><summary><bold><kbd>/settings_tax required_internal_taxrate</kbd><br></bold></summary><p>This setting maps nation filters to internal tax rate for bulk automation.<br>To list nations current rates: <br>To bulk move nations: <br>Tax rate is in the form: <code>money/rss</code><br>In the form: <br><code><br>#cities&lt;10:100/100<br>#cities&gt;=10:25/25<br></code><br>All nation filters are supported (e.g. roles)<br>Priority is first to last (so put defaults at the bottom)</p><p><strong>Arguments:</strong></p><p><code>&lt;value&gt;</code> - [Map](arguments#mapnationfilter-taxrate)<br>A map of nation filters to tax rates<br>All nation filters are supported (e.g. roles)<br>Priority is first to last (so put defaults at the bottom)</p>

---

</details>

| :books:  List the assigned taxrate if REQUIRED_TAX_BRACKET or REQUIRED_INTERNAL_TAXRATE are set... |
|-|

<details><summary><bold><kbd>/tax listbracketauto</kbd><br></bold></summary><p>List the assigned taxrate if REQUIRED_TAX_BRACKET or REQUIRED_INTERNAL_TAXRATE are set<br>Note: this command does set nations brackets. See: <code>/tax setNationBracketAuto</code> and <code>/nation set taxinternalAuto</code> </p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

| :books:  Bulk set nation internal taxrates as configured in the guild setting: `REQUIRED_INTERNAL_TAXRATE` |
|-|

<details><summary><bold><kbd>/nation set taxinternalauto</kbd><br></bold></summary><p>Bulk set nation internal taxrates as configured in the guild setting: <code>REQUIRED_INTERNAL_TAXRATE</code></p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - [Set](arguments#setdbnation)<br>The nations to set internal taxrates for<br>If not specified, all nations in the alliance will be used<br>(A comma separated list of nations, alliances and filters)<br><code>[-p ping]</code> - [boolean](arguments#boolean)<br>Ping users if their rates are modified</p>

---

</details>

# Set tax bracket or internal rate from a sheet

| :books:  Set a nation's tax bracket from a sheet... |
|-|

<details><summary><bold><kbd>/tax set_from_sheet</kbd><br></bold></summary><p>Set a nation&apos;s tax bracket from a sheet<br>Expects columns, <code>nation</code> (or <code>leader</code> or <code>user</code>) and <code>bracket</code> or <code>internal</code> (for internal taxrates)</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Letting members change their tax bracket

| :books:  Whether members can use `/nation set taxbracket` |
|-|

<details><summary><bold><kbd>/settings_tax member_can_set_bracket</kbd><br></bold></summary><p>Whether members can use </p><p><strong>Arguments:</strong></p><p><code>&lt;value&gt;</code> - [boolean](arguments#boolean)</p>

---

</details>