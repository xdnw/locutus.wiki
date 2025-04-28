Member balances are determined by what they deposit into the bank, as well as funds they receive from the alliance.
Offshores/Training alliances etc.


# Viewing balances

The deposits check command can be used to view the account balance of nations, tax brackets as well as the alliance or guild offshore account
- Nation e.g. `Borg` - Net funds a nation has deposited/received with the alliance bank
- Tax bracket e.g. `tax_id=1234` - Net funds a from tax records
- Alliance e.g. `AA:Rose` - Net funds the alliance has deposited/received with the offshore
- Guild ID e.g. `647252780817448972` - Net funds the `#guild` has deposited/received with the offshore

Nation and Tax Bracket deposits can be adjusted by econ or admin, however alliance/guild accounts can only be set in the offshore server

| :books:  Displays the account balance for a nation, alliance or guild... |
|-|

<details><summary><bold><kbd>/deposits check</kbd><br></bold></summary><p>Displays the account balance for a nation, alliance or guild<br />Balance info includes deposits, loans, grants, taxes and escrow</p><p><strong>Arguments:</strong></p><p><code>&lt;nationOrAllianceOrGuild&gt;</code> - <a href="arguments#nationorallianceorguildortaxid">NationOrAllianceOrGuildOrTaxid</a><br />Account to check holdings for<br />(A nation or alliance name, url or id, or a guild id, or a tax id or url)<br /><code>[-a offshores]</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />The alliances to check transfers from<br />Otherwise the guild configured ones will be used<br />(A comma separated list of alliances)<br /><code>[-c timeCutoff]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />Only include transfers after this time<br />(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)<br /><code>[-b includeBaseTaxes]</code> - <a href="arguments#boolean">boolean</a><br />Include all taxes in account balance<br /><code>[-o ignoreInternalOffsets]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include manual offsets in account balance<br /><code>[-t showCategories]</code> - <a href="arguments#boolean">Boolean</a><br />Show separate sections for taxes and deposits<br /><code>[-d replyInDMs]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-e includeExpired]</code> - <a href="arguments#boolean">boolean</a><br />Include expired transfers<br /><code>[-i includeIgnored]</code> - <a href="arguments#boolean">boolean</a><br />Include transfers marked as ignore<br /><code>[-z allowCheckDeleted]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-h hideEscrowed]</code> - <a href="arguments#boolean">boolean</a><br />Hide the escrow balance<br /><code>[-s show_expiring_records]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Get a sheet with member nations and their deposits... |
|-|

<details><summary><bold><kbd>/deposits sheet</kbd><br></bold></summary><p>Get a sheet with member nations and their deposits<br />Each nation's safekeep should match the total balance given by deposits commandAdd <code>-b</code> to<br />Add <code>-o</code> to not include any manual deposit offsets<br />Add <code>-d</code> to not include deposits<br />Add <code>-t</code> to not include taxes<br />Add <code>-l</code> to not include loans<br />Add <code>-g</code> to not include grants<br />Add <code>-p</code> to include past depositors<br />Add <code>-f</code> to force an update</p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters<br /><code>[offshores]</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />The alliances to track transfers from<br />(A comma separated list of alliances)<br /><code>[-b ignoreTaxBase]</code> - <a href="arguments#boolean">boolean</a><br />use 0/0 as the tax base<br /><code>[-o ignoreOffsets]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include any manual deposit offsets<br /><code>[-ex includeExpired]</code> - <a href="arguments#boolean">boolean</a><br />Include ALL #expire and #decay transfers<br /><code>[-i includeIgnored]</code> - <a href="arguments#boolean">boolean</a><br />Include #ignore transfers<br /><code>[-t noTaxes]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include taxes<br /><code>[-l noLoans]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include loans<br /><code>[-g noGrants]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include grants<br /><code>[-d noDeposits]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include deposits<br /><code>[-p includePastDepositors]</code> - <a href="arguments#setinteger">Set<Integer></a><br />Include past depositors<br /><code>[-e noEscrowSheet]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include escrow sheet<br /><code>[-n useFlowNote]</code> - <a href="arguments#deposittype">DepositType</a><br />Only show the flow for this note<br />i.e. To only see funds marked as #TRADE<br />This is for transfer flow breakdown internal, withdrawal, and deposit<br />(A note to use for a bank transfer)<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

See also:[Locutus/Wiki/bank_flows](../wiki/bank_flows)

## Changing how balances are displayed

Use the argument in the deposits command, or set the following

| :books:  Display deposits in a condensed format |
|-|

<details><summary><bold><kbd>/settings_bank_info display_condensed_deposits</kbd><br></bold></summary><p>Display deposits in a condensed format</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Whether members's deposits are displayed by default with a breakdown of each category (true/false) |
|-|

<details><summary><bold><kbd>/settings_bank_info display_itemized_deposits</kbd><br></bold></summary><p>Whether members's deposits are displayed by default with a breakdown of each category (true/false)</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

## Listing records

| :books:  Get a sheet of a nation or alliances transactions (excluding taxes) |
|-|

<details><summary><bold><kbd>/bank records</kbd><br></bold></summary><p>Get a sheet of a nation or alliances transactions (excluding taxes)</p><p><strong>Arguments:</strong></p><p><code>&lt;nationOrAllianceOrGuild&gt;</code> - <a href="arguments#nationorallianceorguildortaxid">NationOrAllianceOrGuildOrTaxid</a><br />A nation or alliance name, url or id, or a guild id, or a tax id or url<br /><strong>Optional: Specify timeframe:</strong></p><blockquote><p><code>[timeframe=%epoch%]</code> - <a href="arguments#longtimestamp">long[Timestamp]</a><br />Only show transactions after this time<br />(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)<br /><strong>Display Options:</strong><br /><code>[useTaxBase=false]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include the tax record resources below the internal tax rate<br />Default: False<br /><code>[useOffset=true]</code> - <a href="arguments#boolean">boolean</a><br />Include balance offset records (i.e. from commands)<br />Default: True</p></blockquote><p><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-o onlyOffshoreTransfers]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Get a sheet of a nation tax deposits over a period... |
|-|

<details><summary><bold><kbd>/tax deposits</kbd><br></bold></summary><p>Get a sheet of a nation tax deposits over a period<br />If a tax base is set for the nation or alliance then only the portion within member holdings are included by default</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters<br /><code>[baseTaxRate]</code> - <a href="arguments#taxrate">TaxRate</a><br />Set to 0/0 to include all taxes<br />(A tax rate in the form of <code>money/rss</code>)<br /><code>[startDate]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br /><code>[endDate]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br /><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

| :books:  Get a sheet of a nation's in-game tax records and full resource amounts over a period |
|-|

<details><summary><bold><kbd>/tax records</kbd><br></bold></summary><p>Get a sheet of a nation's in-game tax records and full resource amounts over a period</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url<br /><code>[startDate]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br /><code>[endDate]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br /><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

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
- `#grant`: Can be excluded from withdrawal limit, considered a loan if no time is specified e.g. `#expire=60d` or `#decay=3w`
- `#ignore`: Excluded from deposits
- `#trade`: Sub type of deposits, earmarked as trading funds
- `#guild`: The guild id this transfer belongs to
- `#alliance`: The guild id this transfer belongs to
- `#nation`: Reserved. DO NOT USE
- `#account`: Reserved. DO NOT USE
- `#cash`: The value of this transfer in nation balance is converted to cash
- `#rss`: The bits representing the resources in the transfer. Resource ordinals aare the same as appear in the game's bank records table
- `#banker`: The nation initiating the transfer

## Modifier Notes

These notes are used in addition to a primary note, and usually have a value

- `#grant #city`: A city grant with a value either the number of cities, -1 for all cities, or the city id
Can be applied alongside another modifier, e.g. `#land=2000 #city=-1` would be 2000 land for all cities
- `#grant #project`: A project grant with the id or name for a value. `#project=BAUXITEWORKS`
- `#grant #infra`: A grant for infra level. Can be added with `#city`
- `#grant #land`: A grant for a land level. Can be added with `#city`
- `#grant #build`: A grant for a city build. The value is optional and is equal to `infra << 32 | land` (see: <https://bit-calculator.com/bit-shift-calculator> ). Can be added with `#city` / `#infra` / `#land`
- `#grant #warchest`: A grant for war resources
- `#grant #research`: A grant for research
- `#grant #raws`: Raw resources for city consumption
- `#grant #expire`: Will be excluded from deposits after the specified time e.g. `#expire=60d`
- `#grant #decay`: Expires by reducing linearly over time until 0 e.g. `#decay=60d`
- `#grant #amount`: Meta note for recording an amount of a tag
- `#deposit #incentive`: Reward for government activity

## Tracking alliances

__This applies for guilds with a registed alliance__

| :books:  Your alliance id |
|-|

<details><summary><bold><kbd>/settings_default registeralliance</kbd><br></bold></summary><p>Your alliance id</p><p><strong>Arguments:</strong></p><p><code>&lt;alliances&gt;</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />A comma separated list of alliances</p>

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

<details><summary><bold><kbd>/deposits add</kbd><br></bold></summary><p>Add or subtract from a nation, alliance, guild or tax bracket's account balance<br />note: Mutated alliance deposits are only valid if your server is a bank/offshore<br />Use <code>#expire=30d</code> to have the amount expire after X days</p><p><strong>Arguments:</strong></p><p><code>&lt;accounts&gt;</code> - <a href="arguments#setnationorallianceorguildortaxid">Set<NationOrAllianceOrGuildOrTaxid></a><br />A comma separated list of nations, alliances, guild ids and tax ids or urls<br /><code>&lt;amount&gt;</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />A comma separated list of resources and their amounts<br /><code>&lt;note&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

## Bulk add balance

Specify multiple nations for the command above, or use add balance sheet

| :books:  Add account balance using a google sheet of nation's and resource amounts... |
|-|

<details><summary><bold><kbd>/deposits addsheet</kbd><br></bold></summary><p>Add account balance using a google sheet of nation's and resource amounts<br />The google sheet must have a column for nation (name, id or url) and a column named for each in-game resource</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>&lt;note&gt;</code> - <a href="arguments#string">String</a><br />The transaction note to use<br />(A single line of text)<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-n negative]</code> - <a href="arguments#boolean">boolean</a><br />Subtract the amounts instead of add</p>

---

</details>

# Shifting balance notes

For example, moving `#loan` to `#deposit`

| :books:  Bulk shift resources in a nations holdings to another note category |
|-|

<details><summary><bold><kbd>/deposits shift</kbd><br></bold></summary><p>Bulk shift resources in a nations holdings to another note category</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url<br /><code>&lt;from&gt;</code> - <a href="arguments#deposittype">DepositType</a><br />The note to change FROM<br />(A note to use for a bank transfer)<br /><code>&lt;to&gt;</code> - <a href="arguments#deposittype">DepositType</a><br />The new note to use<br />(A note to use for a bank transfer)<br /><code>[expireTime]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />Make the funds expire<br />(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)<br /><code>[decayTime]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />Make the funds decay<br />(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)</p>

---

</details>

# Converting deposits

Specify resource types, rates, and whether to convert negative or all deposits

| :books:  Adjust nation's holdings by converting negative resource values of a specific note to a different resource or money |
|-|

<details><summary><bold><kbd>/deposits convert</kbd><br></bold></summary><p>Adjust nation's holdings by converting negative resource values of a specific note to a different resource or money</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters<br /><code>&lt;mode&gt;</code> - <a href="arguments#rssconvertmode">RssConvertMode</a><br />The mode for calculating resource conversion<br /><strong>Optional: Resources to convert:</strong></p><blockquote><p><code>If no resources are specified, all negative resources are converted to money</code><br /><code>[from_resources=manu,raws,food]</code> - <a href="arguments#setresourcetype">Set<ResourceType></a><br />The resources to convert<br />(A comma separated list of resource types)<br /><code>[to_resource=money]</code> - <a href="arguments#resourcetype">ResourceType</a><br />What resource to convert to<br />Conversion uses weekly market average prices<br />(The name of a resource)<br /><strong>Optional (max 1): Specify the deposit notes to convert:</strong><br /><code>Defaults to all types, except grants</code><br /><code>[-g includeGrants]</code> - <a href="arguments#boolean">boolean</a><br />If grants are also converted<br /><code>[-t depositType]</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />Convert transfers of this note category<br />(A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br /><strong>Conversion Options:</strong><br /><code>[-f conversionFactor]</code> - <a href="arguments#double">Double</a><br />What factor to multiple the converted resources by<br />e.g. Use a value below 1.0 to incur a fee<br />(A decimal number)<br /><code>[-n note]</code> - <a href="arguments#string">String</a><br />The transfer note to use for the adjustment<br />(A single line of text)</p></blockquote><p><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-force force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Resetting deposits

Set the arguments for the categories you do not wish to reset to false

`/deposits reset nations:  ignoregrants: true ignoreloans: true ignoretaxes: true ignorebankdeposits: true ignoreescrow: true`

| :books:  Resets a nations deposits to net zero (of the specific note categories) |
|-|

<details><summary><bold><kbd>/deposits reset</kbd><br></bold></summary><p>Resets a nations deposits to net zero (of the specific note categories)</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#nationlist">NationList</a><br />A comma separated list of nations, alliances and filters<br /><strong>Reset Options:</strong></p><blockquote><p><code>[-g ignoreGrants]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT reset grants<br /><code>[-l ignoreLoans]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT reset loans<br /><code>[-t ignoreTaxes]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT reset taxes<br /><code>[-d ignoreBankDeposits]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT reset deposits<br /><code>[-e ignoreEscrow]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT reset escrow</p></blockquote><p><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

Note: You can also create a deposit sheet and use the bulk add balance or reset to adjust balances via a spreadsheet

# Allow members to withdraw or offshore

See: [Locutus/Wiki/banking](../wiki/banking)

# Resource conversion

Some of these settings will require member withdrawals to already be enabled

## Allow members to deposit with `#cash` bank note

Allow members to use `#cash` to have resources deposited into their account as their weekly average market value (configurable)

| :books:  If members can convert resources to cash.... |
|-|

<details><summary><bold><kbd>/settings_bank_access resource_conversion</kbd><br></bold></summary><p>If members can convert resources to cash.<br />This is done virtually in &lt;/deposits check:1366341961165967450&gt;Resources are converted using market average<br />Use <code>#cash</code> as the note when depositing or transferring funds</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

## Set conversion rates

Set the rate (as a percent of market value) each resource converts to cash
defaults to 100% of weekly market average
`*` matches all nations. A filter can be e.g. a tax bracket, a discord role, spreadsheet etc.

`/settings_bank_access add_rss_conversion_rate filter: * prices: {food=60, ... }`

## Force conversion of all new deposits

| :books:  If set, all allowed resources will be converted to cash at the rates set, regardless of #cash being present as a note... |
|-|

<details><summary><bold><kbd>/settings_bank_access force_rss_conversion</kbd><br></bold></summary><p>If set, all allowed resources will be converted to cash at the rates set, regardless of #cash being present as a note<br />This is performed when deposits are checked, and only to new deposits<br />Requires resource conversion to be enabled for the nation</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

## View rates

`/settings info key: RSS_CONVERSION_RATES`

## Restrict resource conversion to a discord role

Enable resource conversion for people with a role (instead of everyone)

`/role setalias locutusrole: RESOURCE_CONVERSION discordrole: @discordRole`

## Allow negative resource withdrawals

As long as a member's total balance value remains positive

| :books:  If members can withdraw resources they don't have, so long as the total value of their balance is positive.... |
|-|

<details><summary><bold><kbd>/settings_bank_access allow_negative_resources</kbd><br></bold></summary><p>If members can withdraw resources they don't have, so long as the total value of their balance is positive.<br />This is done virtually in &lt;/deposits check:1366341961165967450&gt;Resources are converted using market average<br />Use <code>#cash</code> as the note when depositing or transferring funds to convert to #cash</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Alerts

| :books:  The #channel to receive alerts when there is a large tranfer in the game or a nation VMs with resources |
|-|

<details><summary><bold><kbd>/settings_bank_info addbalance_alert_channel</kbd><br></bold></summary><p>The #channel to receive alerts when there is a large tranfer in the game or a nation VMs with resources</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

`/role setalias locutusrole: ECON_WITHDRAW_ALERTS discordrole: @Econ Withdraw Alerts`

| :books:  The #channel to receive alerts when a nation requests a transfer |
|-|

<details><summary><bold><kbd>/settings_bank_info withdraw_alert_channel</kbd><br></bold></summary><p>The #channel to receive alerts when a nation requests a transfer</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

`/role setalias locutusrole: ECON_DEPOSIT_ALERTS discordrole: @Econ Deposit Alerts`

| :books:  The #channel to receive alerts when a nation makes a deposit (this will no longer reliably alert) |
|-|

<details><summary><bold><kbd>/settings_bank_info deposit_alert_channel</kbd><br></bold></summary><p>The #channel to receive alerts when a nation makes a deposit (this will no longer reliably alert)</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

# Transfer command arguments

### `/transfer resources`
Transfer from the alliance bank (alliance deposits)

**Arguments:**

`<receiver>` - [NationOrAlliance](arguments#nationoralliance)
A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id
`<transfer>` - [Map<ResourceType,Double>[AllianceDepositLimit]](arguments#mapresourcetypedoublealliancedepositlimit)
A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance
`<depositType>` - [DepositTypeInfo](arguments#deposittypeinfo)
A DepositType optionally with a value and a city tag
See: <https://github.com/xdnw/locutus/wiki/deposits#transfer-notes>
`[-n nationAccount]` - [DBNation](arguments#dbnation)
The nation account to deduct from
(nation id, name or url)
`[-a senderAlliance]` - [DBAlliance](arguments#dballiance)
The alliance bank to send from
Defaults to the offshore
(An alliance name id or url)
`[-o allianceAccount]` - [DBAlliance](arguments#dballiance)
The alliance account to deduct from
Alliance must be registered to this guild
Defaults to all the alliances of this guild
(An alliance name id or url)
`[-t taxAccount]` - [TaxBracket](arguments#taxbracket)
The tax account to deduct from
(A tax id or url)
`[-ta existingTaxAccount]` - [boolean](arguments#boolean)
Deduct from the receiver's tax bracket account
`[-m onlyMissingFunds]` - [boolean](arguments#boolean)
Only send funds the receiver is lacking from the amount
`[-e expire]` - [Long[Timediff]](arguments#longtimediff)
Have the transfer ignored from nation holdings after a timeframe
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-d decay]` - [Long[Timediff]](arguments#longtimediff)
Have the transfer decrease linearly to zero for balances over a timeframe
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-g token]` - [UUID](arguments#uuid)
Universally Unique IDentifier
`[-c convertCash]` - [boolean](arguments#boolean)
Transfer valued at cash equivalent in nation holdings
`[-em escrow_mode]` - [EscrowMode](arguments#escrowmode)
The mode for escrowing funds (e.g. if the receiver is blockaded)
Defaults to never
(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)
`[-b bypassChecks]` - [boolean](arguments#boolean)
`[-p ping_when_sent]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)


---