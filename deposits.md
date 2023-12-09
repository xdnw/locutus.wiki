Member balances are determined by what they deposit into the bank, as well as funds they receive from the alliance.
Offshores/Training alliances etc.


# Viewing balances

The deposits check command can be used to view the account balance of nations, tax brackets as well as the alliance or guild offshore account
- Nation e.g. `Borg` - Net funds a nation has deposited/received with the alliance bank
- Tax bracket e.g. `#tax_id=1234` - Net funds a from tax records
- Alliance e.g. `AA:Rose` - Net funds the alliance has deposited/received with the offshore
- Guild ID e.g. `647252780817448972` - Net funds the `#guild` has deposited/received with the offshore

Nation and Tax Bracket deposits can be adjusted by econ or admin, however alliance/guild accounts can only be set in the offshore server

| :books:  Displays the account balance for a nation, alliance or guild... |
|-|

<details><summary><bold><kbd>/deposits check</kbd><br></bold></summary><p>Displays the account balance for a nation, alliance or guild<br>Balance info includes deposits, loans, grants, taxes and escrow</p><p><strong>Arguments:</strong></p><p><code>&lt;nationOrAllianceOrGuild&gt;</code> - <a href="https://t.ly/maKT#nationorallianceorguildortaxid">NationOrAllianceOrGuildOrTaxid</a></p><blockquote>Account to check holdings for<br>(A nation or alliance name, url or id, or a guild id, or a tax id or url)<br></blockquote><p><code>[-a offshores]</code> - <a href="https://t.ly/maKT#setdballiance">Set</a></p><blockquote>The alliances to check transfers from<br>Otherwise the guild configured ones will be used<br>(A comma separated list of alliances)<br></blockquote><p><code>[-c timeCutoff]</code> - <a href="https://t.ly/maKT#longtimestamp">Long[Timestamp]</a></p><blockquote>Only include transfers after this time<br>(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)<br></blockquote><p><code>[-b includeBaseTaxes]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Include all taxes in account balance<br></blockquote><p><code>[-o ignoreInternalOffsets]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include manual offsets in account balance<br></blockquote><p><code>[-t showCategories]</code> - <a href="https://t.ly/maKT#boolean">Boolean</a></p><blockquote>Show separate sections for taxes and deposits<br></blockquote><p><code>[-d replyInDMs]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-e includeExpired]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Include expired transfers<br></blockquote><p><code>[-i includeIgnored]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Include transfers marked as ignore<br></blockquote><p><code>[-z allowCheckDeleted]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-h hideEscrowed]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Hide the escrow balance <br></blockquote>

---

</details>

| :books:  Get a sheet with member nations and their deposits... |
|-|

<details><summary><bold><kbd>/deposits sheet</kbd><br></bold></summary><p>Get a sheet with member nations and their deposits<br>Each nation&apos;s safekeep should match the total balance given by deposits commandAdd <code>-b</code> to <br>Add <code>-o</code> to not include any manual deposit offsets<br>Add <code>-d</code> to not include deposits<br>Add <code>-t</code> to not include taxes<br>Add <code>-l</code> to not include loans<br>Add <code>-g</code> to not include grants<code><br>Add </code>-p<code> to include past depositors<br>Add </code>-f<code> to force an update<br><br>**Arguments:**<br><br></code><a href="https://t.ly/maKT#setdbnation">nations]` - [Set</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[offshores]</code> - <a href="https://t.ly/maKT#setdballiance">Set</a></p><blockquote>The alliances to track transfers from<br>(A comma separated list of alliances)<br></blockquote><p><code>[-b ignoreTaxBase]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>use 0/0 as the tax base<br></blockquote><p><code>[-o ignoreOffsets]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include any manual deposit offesets<br></blockquote><p><code>[-t noTaxes]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include taxes<br></blockquote><p><code>[-l noLoans]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include loans<br></blockquote><p><code>[-g noGrants]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include grants<br></blockquote><p><code>[-d noDeposits]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include deposits<br></blockquote><p><code>[-p includePastDepositors]</code> - <a href="https://t.ly/maKT#setinteger">Set</a></p><blockquote>Include past depositors<br></blockquote><p><code>[-e noEscrowSheet]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include escrow sheet<br></blockquote><p><code>[-n useFlowNote]</code> - <a href="https://t.ly/maKT#deposittype">DepositType</a></p><blockquote>Only show the flow for this note<br>i.e. To only see funds marked as #TRADE<br>This is for transfer flow breakdown internal, withdrawal, and deposit<br>(A note to use for a bank transfer)<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

See also:[Locutus/Wiki/bank_flows](../wiki/bank_flows)

## Changing how balances are displayed

Use the argument in the deposits command, or set the following

| :books:  Display deposits in a condensed format |
|-|

<details><summary><bold><kbd>/settings_bank_info display_condensed_deposits</kbd><br></bold></summary><p>Display deposits in a condensed format</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

| :books:  Whether members's deposits are displayed by default with a breakdown of each category (true/false) |
|-|

<details><summary><bold><kbd>/settings_bank_info display_itemized_deposits</kbd><br></bold></summary><p>Whether members&apos;s deposits are displayed by default with a breakdown of each category (true/false)</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

## Listing records

| :books:  Get a sheet of a nation or alliances transactions (excluding taxes) |
|-|

<details><summary><bold><kbd>/bank records</kbd><br></bold></summary><p>Get a sheet of a nation or alliances transactions (excluding taxes)</p><p><strong>Arguments:</strong></p><p><code>&lt;nationOrAllianceOrGuild&gt;</code> - <a href="https://t.ly/maKT#nationorallianceorguild">NationOrAllianceOrGuild</a></p><blockquote>A nation or alliance name, url or id, or a guild id<br></blockquote><p><code>[timeframe=%epoch%]</code> - <a href="https://t.ly/maKT#longtimestamp">long[Timestamp]</a></p><blockquote>A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br></blockquote><p><code>[useTaxBase=false]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[useOffset=true]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#spreadsheet">SpreadSheet</a></p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[-o onlyOffshoreTransfers]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

| :books:  Get a sheet of a nation tax deposits over a period... |
|-|

<details><summary><bold><kbd>/tax deposits</kbd><br></bold></summary><p>Get a sheet of a nation tax deposits over a period<br>If a tax base is set for the nation or alliance then only the portion within member holdings are included by default</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[baseTaxRate]</code> - <a href="https://t.ly/maKT#taxrate">TaxRate</a></p><blockquote>Set to 0/0 to include all taxes<br>(A tax rate in the form of `money/rss`)<br></blockquote><p><code>[startDate]</code> - <a href="https://t.ly/maKT#longtimestamp">Long[Timestamp]</a></p><blockquote>A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br></blockquote><p><code>[endDate]</code> - <a href="https://t.ly/maKT#longtimestamp">Long[Timestamp]</a></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#spreadsheet">SpreadSheet</a></p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote>

---

</details>

| :books:  Get a sheet of a nation tax deposits over a period |
|-|

<details><summary><bold><kbd>/tax records</kbd><br></bold></summary><p>Get a sheet of a nation tax deposits over a period</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>nation id, name or url<br></blockquote><p><code>[startDate]</code> - <a href="https://t.ly/maKT#longtimestamp">Long[Timestamp]</a></p><blockquote>A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br></blockquote><p><code>[endDate]</code> - <a href="https://t.ly/maKT#longtimestamp">Long[Timestamp]</a></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#spreadsheet">SpreadSheet</a></p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote>

---

</details>

# Transfer Notes

Notes can be used in the transfer commands, as well as when sending in-game

Multiple notes can be used at a time

Notes with values go in the form `#expire=60d`

## Primary Notes

- `#deposit`: For funds directly deposited or withdrawn
- `#tax`: For city raw consumption or taxes
- `#loan`: For funds members are expected to repay at some date in the future
- `#grant`: Can be excluded from withdrawal limit, considered a loan if no time is specified e.g. `#expire=60d`
- `#ignore`: Excluded from deposits
- `#trade`: Sub type of deposits, earmarked as trading funds

## Modifier Notes

These notes are used in addition to a primary note, and usually have a value

- `#grant #city`: Go to <https://politicsandwar.com/city/create/> and purchase a new city
- `#grant #project`: Go to <https://politicsandwar.com/nation/projects/> and purchase the desired project
- `#grant #infra`: Go to your city <https://politicsandwar.com/cities/> and purchase the desired infrastructure
- `#grant #land`: Go to your city <https://politicsandwar.com/cities/> and purchase the desired land
- `#grant #build`: Go to <https://politicsandwar.com/city/improvements/bulk-import/> and import the desired build
- `#grant #warchest`: Go to <https://politicsandwar.com/nation/military/> and purchase the desired units
- `#grant #raws`: Raw resources for city consumption
- `#grant #expire`: Will be excluded from deposits after the specified time e.g. `#expire=60d`

## Tracking alliances

__This applies for guilds with a registed alliance__

| :books:  Your alliance id |
|-|

<details><summary><bold><kbd>/settings_default registeralliance</kbd><br></bold></summary><p>Your alliance id</p><p><strong>Arguments:</strong></p><p><code>&lt;alliances&gt;</code> - <a href="https://t.ly/maKT#setdballiance">Set</a></p><blockquote>A comma separated list of alliances<br></blockquote>

---

</details>

By default, any alliance alliance registered to the guild is tracked for member deposits.

Removing an alliance from being tracked will remove all those transfers from a member's balance

The following coalitions are also tracked:
- TRACK_DEPOSITS
- OFFSHORE

See: [Locutus/Wiki/coalitions](../wiki/coalitions)

# Tax accounts & Including taxes in deposits

See: [Locutus/Wiki/tax_automation](../wiki/tax_automation)

# Manually adding/subtracing balances

Use negative amounts to subtract

Nation or tax brackets can be adjusted for a server

Offshore balances for alliances or guilds are managed in the offshore's server

| :books:  Add or subtract from a nation, alliance, guild or tax bracket's account balance... |
|-|

<details><summary><bold><kbd>/deposits add</kbd><br></bold></summary><p>Add or subtract from a nation, alliance, guild or tax bracket&apos;s account balance<br>note: Mutated alliance deposits are only valid if your server is a bank/offshore<br>Use <code>#expire=30d</code> to have the amount expire after X days</p><p><strong>Arguments:</strong></p><p><code>&lt;accounts&gt;</code> - <a href="https://t.ly/maKT#setnationorallianceorguildortaxid">Set</a></p><blockquote>A comma separated list of nations, alliances, guild ids and tax ids or urls<br></blockquote><p><code>&lt;amount&gt;</code> - <a href="https://t.ly/maKT#mapresourcetype-double">Map</a></p><blockquote>A comma separated list of resources and their amounts<br></blockquote><p><code>&lt;note&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

## Bulk add balance

Specify multiple nations for the command above, or use add balance sheet

| :books:  Add account balance using a google sheet of nation's and resource amounts... |
|-|

<details><summary><bold><kbd>/deposits addsheet</kbd><br></bold></summary><p>Add account balance using a google sheet of nation&apos;s and resource amounts<br>The google sheet must have a column for nation (name, id or url) and a column named for each in-game resource</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="https://t.ly/maKT#spreadsheet">SpreadSheet</a></p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>&lt;note&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The transaction note to use<br>(A single line of text)<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-n negative]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Subtract the amounts instead of add<br></blockquote>

---

</details>

# Shifting balance notes

For example, moving `#loan` to `#deposit`

| :books:  Bulk shift resources in a nations holdings to another note category |
|-|

<details><summary><bold><kbd>/deposits shift</kbd><br></bold></summary><p>Bulk shift resources in a nations holdings to another note category</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>nation id, name or url<br></blockquote><p><code>&lt;from&gt;</code> - <a href="https://t.ly/maKT#deposittype">DepositType</a></p><blockquote>The note to change FROM<br>(A note to use for a bank transfer)<br></blockquote><p><code>&lt;to&gt;</code> - <a href="https://t.ly/maKT#deposittype">DepositType</a></p><blockquote>The new note to use<br>(A note to use for a bank transfer)<br></blockquote><p><code>[timediff]</code> - <a href="https://t.ly/maKT#longtimestamp">Long[Timestamp]</a></p><blockquote>Only transfers after this timeframe<br>(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)<br></blockquote>

---

</details>

# Converting negative deposits

| :books:  Adjust nation's holdings by converting negative resource values of a specific note to a different resource or money |
|-|

<details><summary><bold><kbd>/deposits convertnegative</kbd><br></bold></summary><p>Adjust nation&apos;s holdings by converting negative resource values of a specific note to a different resource or money</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[negativeResources=manu,raws,food]</code> - <a href="https://t.ly/maKT#listresourcetype">List</a></p><blockquote>A comma separated list of resource types<br></blockquote><p><code>[convertTo=money]</code> - <a href="https://t.ly/maKT#resourcetype">ResourceType</a></p><blockquote>The name of a resource<br></blockquote><p><code>[-g includeGrants]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-t depositType]</code> - <a href="https://t.ly/maKT#deposittypeinfo">DepositTypeInfo</a></p><blockquote>Convert transfers of this note category<br>(A DepositType optionally with a value and a city tag)<br></blockquote><p><code>[-f conversionFactor]</code> - <a href="https://t.ly/maKT#double">Double</a></p><blockquote>What factor to multiple the converted resources by<br>e.g. Use a value below 1.0 to incur a fee<br>(A decimal number)<br></blockquote><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#spreadsheet">SpreadSheet</a></p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[-n note]</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The transfer note to use for the adjustment<br>(A single line of text)<br></blockquote>

---

</details>

# Resetting deposits

Set the arguments for the categories you do not wish to reset to false

`/deposits reset nations:  ignoregrants: true ignoreloans: true ignoretaxes: true ignorebankdeposits: true ignoreescrow: true`

| :books:  Resets a nations deposits to net zero (of the specific note categories) |
|-|

<details><summary><bold><kbd>/deposits reset</kbd><br></bold></summary><p>Resets a nations deposits to net zero (of the specific note categories)</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="https://t.ly/maKT#nationlist">NationList</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[-g ignoreGrants]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT reset grants<br></blockquote><p><code>[-l ignoreLoans]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT reset loans<br></blockquote><p><code>[-t ignoreTaxes]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT reset taxes<br></blockquote><p><code>[-d ignoreBankDeposits]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT reset deposits<br></blockquote><p><code>[-e ignoreEscrow]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT reset escrow<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

# Allow members to withdraw or offshore

See: [Locutus/Wiki/banking](../wiki/banking)

# Resource conversion

Allow members to withdraw any resource as long as their balance has a positive market value

| :books:  If members can convert resources to cash.... |
|-|

<details><summary><bold><kbd>/settings_bank_access resource_conversion</kbd><br></bold></summary><p>If members can convert resources to cash.<br>This is done virtually in Resources are converted using market average<br>Use <code>#cash</code> as the note when depositing or transferring funds</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

# Alerts

| :books:  The #channel to receive alerts when there is a large tranfer in the game or a nation VMs with resources |
|-|

<details><summary><bold><kbd>/settings_bank_info addbalance_alert_channel</kbd><br></bold></summary><p>The #channel to receive alerts when there is a large tranfer in the game or a nation VMs with resources</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="https://t.ly/maKT#messagechannel">MessageChannel</a></p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

`/role setalias locutusrole: ECON_WITHDRAW_ALERTS discordrole: @Econ Withdraw Alerts`

| :books:  The #channel to receive alerts when a nation requests a transfer |
|-|

<details><summary><bold><kbd>/settings_bank_info withdraw_alert_channel</kbd><br></bold></summary><p>The #channel to receive alerts when a nation requests a transfer</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="https://t.ly/maKT#messagechannel">MessageChannel</a></p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

`/role setalias locutusrole: ECON_DEPOSIT_ALERTS discordrole: @Econ Deposit Alerts`

| :books:  The #channel to receive alerts when a nation makes a deposit (this will no longer reliably alert) |
|-|

<details><summary><bold><kbd>/settings_bank_info deposit_alert_channel</kbd><br></bold></summary><p>The #channel to receive alerts when a nation makes a deposit (this will no longer reliably alert)</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="https://t.ly/maKT#messagechannel">MessageChannel</a></p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

| :books:  The #channel to receive alerts e.g. for custom `!BankAlerts` |
|-|

<details><summary><bold><kbd>/settings_bank_info bank_alert_channel</kbd><br></bold></summary><p>The #channel to receive alerts e.g. for custom <code>!BankAlerts</code></p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="https://t.ly/maKT#messagechannel">MessageChannel</a></p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

# Transfer command arguments

### `/transfer resources`
Transfer from the alliance bank (alliance deposits)

**Arguments:**

`<receiver>` - [NationOrAlliance](https://t.ly/maKT#nationoralliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`<transfer>` - [Map<ResourceType, Double>[AllianceDepositLimit]](https://t.ly/maKT#mapresourcetype-doublealliancedepositlimit)

> A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance

`<depositType>` - [DepositTypeInfo](https://t.ly/maKT#deposittypeinfo)

> A DepositType optionally with a value and a city tag

`[-n nationAccount]` - [DBNation](https://t.ly/maKT#dbnation)

> The nation account to deduct from
> (nation id, name or url)

`[-a senderAlliance]` - [DBAlliance](https://t.ly/maKT#dballiance)

> The alliance bank to send from
> Defaults to the offshore
> (An alliance name id or url)

`[-o allianceAccount]` - [DBAlliance](https://t.ly/maKT#dballiance)

> The alliance account to deduct from
> Alliance must be registered to this guild
> Defaults to all the alliances of this guild
> (An alliance name id or url)

`[-t taxAccount]` - [TaxBracket](https://t.ly/maKT#taxbracket)

> The tax account to deduct from
> (A tax id or url)

`[-ta existingTaxAccount]` - [boolean](https://t.ly/maKT#boolean)

> Deduct from the receiver's tax bracket account

`[-m onlyMissingFunds]` - [boolean](https://t.ly/maKT#boolean)

> Only send funds the receiver is lacking from the amount

`[-e expire]` - [Long[Timediff]](https://t.ly/maKT#longtimediff)

> Have the transfer ignored from nation holdings after a timeframe
> (A time difference or unix timestamp which will resolve as a difference relative to the current date)

`[-g token]` - [UUID](https://t.ly/maKT#uuid)

> Universally Unique IDentifier

`[-c convertCash]` - [boolean](https://t.ly/maKT#boolean)

> Transfer valued at cash equivalent in nation holdings

`[-em escrow_mode]` - [EscrowMode](https://t.ly/maKT#escrowmode)

> The mode for escrowing funds (e.g. if the receiver is blockaded)
> Defaults to never
> (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)

`[-b bypassChecks]` - [boolean](https://t.ly/maKT#boolean)

`[-f force]` - [boolean](https://t.ly/maKT#boolean)



---