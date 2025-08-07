Escrowed funds are not transferred in-game, but are added to a nation's escrow account.

When escrowing via a transfer command, this can deduct from member balance based on the note used e.g. `#deposit`.

Escrowing does not deduct from the alliance/guild's offshore when no funds are sent in-game.

Overview:
- Escrowed funds can be withdrawn by the receiver when their blockade ends
- Escrow can be set to expire
- Bulk set, add, reset or view escrow for multiple nations
- Modify escrow based on deposits, cities, stockpile, or current military units


# Viewing escrow

| :books:  Displays the account balance for a nation, alliance or guild... |
|-|

<details><summary><bold><kbd>/deposits check</kbd><br></bold></summary><p>Displays the account balance for a nation, alliance or guild<br />Balance info includes deposits, loans, grants, taxes and escrow</p><p><strong>Arguments:</strong></p><p><code>&lt;nationOrAllianceOrGuild&gt;</code> - <a href="arguments#nationorallianceorguildortaxid">NationOrAllianceOrGuildOrTaxid</a><br />Account to check holdings for<br />(A nation or alliance name, url or id, or a guild id, or a tax id or url)<br /><strong>Account Selection:</strong></p><blockquote><p><code>[-a offshores]</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />The alliances to check transfers from. Defaults to guild-configured offshores.<br />(A comma separated list of alliances)<br /><code>[-c start_time]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />Only include transfers after this time<br />(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)<br /><code>[-et end_time]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br /><code>[-z allowCheckDeleted]</code> - <a href="arguments#boolean">boolean</a><br />Allow checking deleted records<br /><strong>Source &amp; Time Filters:</strong><br /><code>[-b includeBaseTaxes]</code> - <a href="arguments#boolean">boolean</a><br />Include all taxes in account balance<br /><code>[-o ignoreInternalOffsets]</code> - <a href="arguments#boolean">boolean</a><br />Exclude manual offsets from balance<br /><code>[-e includeExpired]</code> - <a href="arguments#boolean">boolean</a><br />Include expired transfers<br /><code>[-i includeIgnored]</code> - <a href="arguments#boolean">boolean</a><br />Include ignored transfers<br /><code>[-h hideEscrowed]</code> - <a href="arguments#boolean">boolean</a><br />Hide escrowed balance section<br /><strong>Balance Options:</strong><br /><code>[-t showCategories]</code> - <a href="arguments#boolean">Boolean</a><br />Separate sections for taxes and deposits<br /><code>[-d replyInDMs]</code> - <a href="arguments#boolean">boolean</a><br />Reply via direct message<br /><code>[-s show_expiring_records]</code> - <a href="arguments#boolean">boolean</a><br />Show records nearing expiration</p></blockquote>

---

</details>

| :books:  Create a google sheet of escrowed resources amounts for a set of nations |
|-|

<details><summary><bold><kbd>/escrow view_sheet</kbd><br></bold></summary><p>Create a google sheet of escrowed resources amounts for a set of nations</p><p><strong>Arguments:</strong></p><p><strong>Optional 1: Specific Nations:</strong></p><blockquote><p><code>[nations]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />Specify the nations to include in the sheet<br />Defaults to current members<br />(A comma separated list of nations, alliances and filters)<br /><strong>Optional 2: Include past members:</strong><br /><code>[-p includePastDepositors]</code> - <a href="arguments#setinteger">Set<Integer></a><br />Include all nations that have deposited in the past</p></blockquote><p><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

| :books:  Get a sheet with member nations and their deposits... |
|-|

<details><summary><bold><kbd>/deposits sheet</kbd><br></bold></summary><p>Get a sheet with member nations and their deposits<br />Each nation's safekeep should match the total balance given by deposits command</p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters<br /><strong>Deposit Tracking:</strong></p><blockquote><p><code>[offshores]</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />The alliances to track transfers from<br />(A comma separated list of alliances)<br /><code>[-p includePastDepositors]</code> - <a href="arguments#setinteger">Set<Integer></a><br />Include past depositors<br /><strong>Transaction Filtering:</strong><br /><code>[-b ignoreTaxBase]</code> - <a href="arguments#boolean">boolean</a><br />Use 0/0 as the tax base<br /><code>[-o ignoreOffsets]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include any manual deposit offsets<br /><code>[-ex includeExpired]</code> - <a href="arguments#boolean">boolean</a><br />Include ALL #expire and #decay transfers<br /><code>[-i includeIgnored]</code> - <a href="arguments#boolean">boolean</a><br />Include #ignore transfers<br /><code>[-t noTaxes]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include taxes<br /><code>[-l noLoans]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include loans<br /><code>[-g noGrants]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include grants<br /><code>[-d noDeposits]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include deposits<br /><code>[-e noEscrowSheet]</code> - <a href="arguments#boolean">boolean</a><br />Do NOT include escrow sheet<br /><strong>Flow Options:</strong><br /><code>[-n useFlowNote]</code> - <a href="arguments#deposittype">DepositType</a><br />Only show the flow for this note<br />i.e. To only see funds marked as #TRADE<br />This is for transfer flow breakdown internal, withdrawal, and deposit<br />(A note to use for a bank transfer)</p></blockquote><p><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Using escrow with transfer commands

Control whether a transfer is escrowed when

## Escrow modes

- NEVER
- WHEN_BLOCKADED
- ALWAYS

## Commands

Use the `escrowMode` argument for the transfer commands, e.g.

`/transfer self amount: food=10 escrow_mode: WHEN_BLOCKADED`

### Slash commands:

| :books:  Send multiple transfers to nations/alliances according to a sheet... |
|-|

<details><summary><bold><kbd>/transfer bulk</kbd><br></bold></summary><p>Send multiple transfers to nations/alliances according to a sheet<br />The transfer sheet columns must be <code>nations</code> (which has the nations or alliance name/id/url)<br />and then there must be a column named for each resource type you wish to transfer<br />OR use a column called <code>resources</code> which has a resource list (e.g. a json object of the resources)</p><p><strong>Arguments:</strong></p><p><strong>Transfer Details:</strong></p><blockquote><p><code>[-s sheet]</code> - <a href="arguments#transfersheet">TransferSheet</a><br />The transfer sheet to use<br />Expects a <code>nation</code> or <code>leader</code> column and either columns for each resource name or <code>resources</code><br />(A google spreadsheet id or url. Must have a <code>nation</code> or <code>leader</code> column as well as the names of each resource)<br /><code>[-bn bank_note]</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />The deposit type to use for the transfer<br />Defaults to <code>#deposit</code><br />(A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br /><strong>Account Options:</strong><br /><code>[-n nation_account]</code> - <a href="arguments#dbnation">DBNation</a><br />The nation account to deduct from<br />(nation id, name or url)<br /><code>[-a ingame_bank]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The alliance bank to send from<br />Defaults to the offshore<br />(An alliance name id or url)<br /><code>[-o offshore_account]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The alliance account to deduct from<br />Alliance must be registered to this guild<br />Defaults to all the alliances of this guild<br />(An alliance name id or url)<br /><code>[-t tax_account]</code> - <a href="arguments#taxbracket">TaxBracket</a><br />The tax account to deduct from<br />(A tax id or url)<br /><code>[-ta use_receiver_tax_account]</code> - <a href="arguments#boolean">boolean</a><br />Deduct from the receiver's tax bracket account<br /><strong>Transfer Note/Behavior:</strong><br /><code>[-e expire]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer ignored from nation holdings after a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-d decay]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer decrease linearly over a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-m deduct_as_cash]</code> - <a href="arguments#boolean">boolean</a><br />Transfer valued at cash equivalent in nation holdings<br /><code>[-em escrow_mode]</code> - <a href="arguments#escrowmode">EscrowMode</a><br />The mode for escrowing funds (e.g. if the receiver is blockaded)<br />Defaults to never<br />(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)</p></blockquote><p><code>[-b bypass_checks]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-k key]</code> - <a href="arguments#uuid">UUID</a><br />Universally Unique IDentifier</p>

---

</details>

| :books:  Transfer the resources specified to a desired nation or alliance |
|-|

<details><summary><bold><kbd>/transfer resources</kbd><br></bold></summary><p>Transfer the resources specified to a desired nation or alliance</p><p><strong>Arguments:</strong></p><p><strong>Transfer Details:</strong></p><blockquote><p><code>&lt;receiver&gt;</code> - <a href="arguments#nationoralliance">NationOrAlliance</a><br />The nation or alliance to receive the transfer<br />(A nation or alliance name, url or id. Prefix with <code>AA:</code> or <code>nation:</code> to avoid ambiguity if there exists both by the same name or id)<br /><code>&lt;transfer&gt;</code> - <a href="arguments#mapresourcetypedoublealliancedepositlimit">Map&lt;ResourceType,Double&gt;[AllianceDepositLimit]</a><br />The resources to transfer<br />(A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance)<br /><code>&lt;bank_note&gt;</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />The note to categorize the transfer<br />(A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br /><strong>Account Options:</strong><br /><code>[-n nation_account]</code> - <a href="arguments#dbnation">DBNation</a><br />The nation account to deduct from<br />(nation id, name or url)<br /><code>[-a ingame_bank]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The alliance bank to send from<br />Defaults to the offshore<br />(An alliance name id or url)<br /><code>[-o offshore_account]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The alliance account to deduct from<br />Alliance must be registered to this guild<br />Defaults to all the alliances of this guild<br />(An alliance name id or url)<br /><code>[-t tax_account]</code> - <a href="arguments#taxbracket">TaxBracket</a><br />The tax account to deduct from<br />(A tax id or url)<br /><code>[-ta use_receiver_tax_account]</code> - <a href="arguments#boolean">boolean</a><br />Deduct from the receiver's tax bracket account<br /><strong>Transfer Note/Behavior:</strong><br /><code>[-m onlyMissingFunds]</code> - <a href="arguments#boolean">boolean</a><br />Only send funds the receiver is lacking from the amount<br /><code>[-e expire]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer ignored from nation holdings after a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-d decay]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer decrease linearly to zero for balances over a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-c deduct_as_cash]</code> - <a href="arguments#boolean">boolean</a><br />Transfer valued at cash equivalent in nation holdings<br /><code>[-em escrow_mode]</code> - <a href="arguments#escrowmode">EscrowMode</a><br />The mode for escrowing funds (e.g. if the receiver is blockaded)<br />Defaults to never<br />(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)</p></blockquote><p><code>[-b bypass_checks]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-p ping_when_sent]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-cmd calling_command]</code> - <a href="arguments#jsonobject">JSONObject</a></p>

---

</details>

| :books:  Disburse raw resources needed to operate cities |
|-|

<details><summary><bold><kbd>/transfer raws</kbd><br></bold></summary><p>Disburse raw resources needed to operate cities</p><p><strong>Arguments:</strong></p><p><code>&lt;nationList&gt;</code> - <a href="arguments#nationlist">NationList</a><br />The nations to send to<br />(A comma separated list of nations, alliances and filters)<br /><strong>Amount Options:</strong></p><blockquote><p><code>&lt;days&gt;</code> - <a href="arguments#double">double</a><br />Days of operation to send<br />(A decimal number)<br /><code>[-dc no_daily_cash]</code> - <a href="arguments#boolean">boolean</a><br />Do not send money below the daily login bonus<br /><code>[-c no_cash]</code> - <a href="arguments#boolean">boolean</a><br />Do not send ANY money<br /><strong>Optional: Bank Note:</strong><br /><code>[bank_note=#tax]</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />Transfer note<br />Use <code>#IGNORE</code> to not deduct from deposits<br />(A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br /><code>[-e expire]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer ignored from nation holdings after a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-d decay]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer decrease linearly from balances over a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-m deduct_as_cash]</code> - <a href="arguments#boolean">boolean</a><br />Have the transfer valued as cash in nation holdings<br /><strong>Optional: Nation Account:</strong><br /><code>[-n nation_account]</code> - <a href="arguments#dbnation">DBNation</a><br />The guild's nation account to deduct from<br />Defaults to None if bulk disburse, else the receivers account<br />(nation id, name or url)<br /><code>[-em escrow_mode]</code> - <a href="arguments#escrowmode">EscrowMode</a><br />How to handle the transfer if the receiver is blockaded<br />Defaults to never escrow<br />(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br /><strong>Optional: Specify Offshore/Bank:</strong><br /><code>[-a ingame_bank]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The in-game alliance bank to send from<br />Defaults to the offshore set<br />(An alliance name id or url)<br /><code>[-o offshore_account]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The account with the offshore to use<br />The alliance must be registered to this guild<br />Defaults to all the alliances of this guild<br />(An alliance name id or url)<br /><strong>Optional: Tax Bracket Account (pick either or none):</strong><br /><code>[-t tax_account]</code> - <a href="arguments#taxbracket">TaxBracket</a><br />The tax account to deduct from<br />(A tax id or url)<br /><code>[-ta use_receiver_tax_account]</code> - <a href="arguments#boolean">boolean</a><br />Deduct from the receiver's tax bracket account<br /><code>[-b bypass_checks]</code> - <a href="arguments#boolean">boolean</a><br />Skip checking receiver activity, blockade, VM etc.</p></blockquote><p><code>[-p ping_when_sent]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-pr ping_role]</code> - <a href="arguments#roles">Roles</a><br />A discord role name, mention or id<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Withdraw from the alliance bank (nation balance) |
|-|

<details><summary><bold><kbd>/transfer self</kbd><br></bold></summary><p>Withdraw from the alliance bank (nation balance)</p><p><strong>Arguments:</strong></p><p><strong>Amount Options:</strong></p><blockquote><p><code>&lt;amount&gt;</code> - <a href="arguments#mapresourcetypedoublenationdepositlimit">Map&lt;ResourceType,Double&gt;[NationDepositLimit]</a><br />Amount to send<br />(A comma separated list of resources and their amounts, which will be restricted by an nations's account balance)<br /><code>[-m only_send_missing]</code> - <a href="arguments#boolean">boolean</a><br />Only send funds the receiver is lacking from the amount<br /><strong>Optional: Bank Note:</strong><br /><code>[bank_note=#deposit]</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />Transfer note<br />(A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br /><code>[-e expire]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer ignored from nation holdings after a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-d decay]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer decrease linearly from balances over a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-c deduct_as_cash]</code> - <a href="arguments#boolean">boolean</a><br />Transfer valued at cash equivalent in nation balance<br /><strong>Specify Offshore/Bank:</strong><br /><code>[-a ingame_bank]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The in-game alliance bank to send from<br />Defaults to the offshore set<br />(An alliance name id or url)<br /><code>[-o offshore_account]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The account with the offshore to use<br />The alliance must be registered to this guild<br />Defaults to all the alliances of this guild<br />(An alliance name id or url)<br /><strong>Optional: Nation Account:</strong><br /><code>[-n nation_account]</code> - <a href="arguments#dbnation">DBNation</a><br />The guild's nation account to use<br />Defaults to your nation<br />(nation id, name or url)<br /><code>[-em escrow_mode]</code> - <a href="arguments#escrowmode">EscrowMode</a><br />How to handle the transfer if the receiver is blockaded<br />Defaults to never escrow<br />(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br /><strong>Optional: Tax Bracket Account (pick either or none):</strong><br /><code>[-t tax_account]</code> - <a href="arguments#taxbracket">TaxBracket</a><br />The guild's tax account to deduct from<br />Defaults to None<br />(A tax id or url)<br /><code>[-ta use_receiver_tax_account]</code> - <a href="arguments#boolean">boolean</a><br />OR deduct from the receiver's tax bracket account<br />Defaults to false<br /><code>[-b bypass_checks]</code> - <a href="arguments#boolean">boolean</a><br />Skip checking receiver activity, blockade, VM etc.</p></blockquote><p><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Transfer the missing resource amounts per city to a list of nations |
|-|

<details><summary><bold><kbd>/transfer warchest</kbd><br></bold></summary><p>Transfer the missing resource amounts per city to a list of nations</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#nationlist">NationList</a><br />A comma separated list of nations, alliances and filters<br /><strong>Resource Details:</strong></p><blockquote><p><code>&lt;resourcesPerCity&gt;</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />The resources each nation needs for each city<br />Only resources they are missing is sent<br />(A comma separated list of resources and their amounts)<br /><code>[bank_note]</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />The transfer note to use<br />Defaults to <code>#WARCHEST</code><br />(A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a>)<br /><strong>Transfer Options:</strong><br /><code>[-s skipStockpile]</code> - <a href="arguments#boolean">boolean</a><br />Do not check nation stockpile<br />Sends the full amount of resources to each nation<br /><strong>Source Accounts:</strong><br /><code>[-n nation_account]</code> - <a href="arguments#dbnation">DBNation</a><br />The nation account to deduct from<br />(nation id, name or url)<br /><code>[-a ingame_bank]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The alliance bank to send from<br />Defaults to the offshore<br />(An alliance name id or url)<br /><code>[-o offshore_account]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The alliance account to deduct from<br />Alliance must be registered to this guild<br />Defaults to all the alliances of this guild<br />(An alliance name id or url)<br /><code>[-t tax_account]</code> - <a href="arguments#taxbracket">TaxBracket</a><br />The tax account to deduct from<br />(A tax id or url)<br /><code>[-ta use_receiver_tax_account]</code> - <a href="arguments#boolean">boolean</a><br />Deduct from the receiver's tax bracket account<br /><strong>Transfer Options:</strong><br /><code>[-e expire]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer ignored from nation holdings after a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-d decay]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer decay linearly in balances over a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-m deduct_as_cash]</code> - <a href="arguments#boolean">boolean</a><br />Have the transfer valued as cash in nation holdings<br /><code>[-em escrow_mode]</code> - <a href="arguments#escrowmode">EscrowMode</a><br />The mode for escrowing funds (e.g. if the receiver is blockaded)<br />Defaults to never<br />(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br /><strong>Miscellaneous:</strong><br /><code>[-p ping_when_sent]</code> - <a href="arguments#boolean">boolean</a><br />Ping the user when the transfer is sent<br /><code>[-b bypass_checks]</code> - <a href="arguments#boolean">boolean</a><br />Bypass validation checks<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a><br />Force the transfer even if conditions are not met</p></blockquote>

---

</details>

### Legacy commands:

Add an argument such as `escrow:WHEN_BLOCKADED` to the legacy `!` commands

# Withdraw escrow

| :books:  Send a nation funds from their escrowed balance, if they have any |
|-|

<details><summary><bold><kbd>/escrow withdraw</kbd><br></bold></summary><p>Send a nation funds from their escrowed balance, if they have any</p><p><strong>Arguments:</strong></p><p><code>&lt;receiver&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url<br /><code>&lt;amount&gt;</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />A comma separated list of resources and their amounts<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Add escrow

Add amounts to nation's existing escrow balance
- Use negative to remove escrow amounts
- See the arguments for handling cities/stockpile/military units

| :books:  Add funds to the escrow account for a set of nations... |
|-|

<details><summary><bold><kbd>/escrow add</kbd><br></bold></summary><p>Add funds to the escrow account for a set of nations<br />Escrow funds can be withdrawn at a later date by the receiver, such as when a blockade ends<br />To transfer funds from a nation's deposits into their escrow, see the transfer command</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#nationlist">NationList</a><br />A comma separated list of nations, alliances and filters<br /><code>[-b amountBase]</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />The base amount of resources to escrow<br />If per city is set, the highest value of each resource is chosen<br />(A comma separated list of resources and their amounts)<br /><code>[-p amountPerCity]</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />Amount of resources to escrow for each city the receiver has<br />If base is set, the highest value of each resource is chosen<br />This uses the city count now, not when the funds are withdrawn later<br />(A comma separated list of resources and their amounts)<br /><code>[-e amountExtra]</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />Additional resources to escrow<br />If a base or per city are set, this adds to what is calculated for that<br />(A comma separated list of resources and their amounts)<br /><code>[-s subtractStockpile]</code> - <a href="arguments#boolean">boolean</a><br />Don't add escrow resources that the nation has in their stockpile<br /><code>[-m subtractNationsUnits]</code> - <a href="arguments#setmilitaryunit">Set<MilitaryUnit></a><br />When the nation has these units, don't add the resources equivalent to their cost<br />Useful to only give resources to those missing units<br />(A comma separated list of military units)<br /><code>[-d subtractDeposits]</code> - <a href="arguments#boolean">boolean</a><br />Do not add escrow resources that the nation has in their deposits<br /><code>[expireAfter]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Delete all receiver escrow after a time period<br />Recommended: 5d<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

## Set escrow

Overwrite existing and set nations escrow balance
- See the arguments for handling cities/stockpile/military units

| :books:  Set the escrow account balances for a set of nations... |
|-|

<details><summary><bold><kbd>/escrow set</kbd><br></bold></summary><p>Set the escrow account balances for a set of nations<br />Escrow funds can be withdrawn at a later date by the receiver, such as when a blockade ends<br />To transfer funds from a nation's deposits into their escrow, see the transfer command</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#nationlist">NationList</a><br />A comma separated list of nations, alliances and filters<br /><code>[-b amountBase]</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />The base amount of resources to escrow<br />If per city is set, the highest value of each resource is chosen<br />(A comma separated list of resources and their amounts)<br /><code>[-p amountPerCity]</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />Amount of resources to escrow for each city the receiver has<br />If base is set, the highest value of each resource is chosen<br />This uses the city count now, not when the funds are withdrawn later<br />(A comma separated list of resources and their amounts)<br /><code>[-e amountExtra]</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />Additional resources to escrow<br />If a base or per city are set, this adds to what is calculated for that<br />(A comma separated list of resources and their amounts)<br /><code>[-s subtractStockpile]</code> - <a href="arguments#boolean">boolean</a><br />Don't add escrow resources that the nation has in their stockpile<br /><code>[-m subtractNationsUnits]</code> - <a href="arguments#setmilitaryunit">Set<MilitaryUnit></a><br />When the nation has these units, don't add the resources equivalent to their cost<br />Useful to only give resources to those missing units<br />(A comma separated list of military units)<br /><code>[-d subtractDeposits]</code> - <a href="arguments#boolean">boolean</a><br />Do not add escrow resources that the nation has in their deposits<br /><code>[expireAfter]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Delete all receiver escrow after a time period<br />Recommended: 5d<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Reset escrow

`/deposits reset nations:  ignoregrants: true ignoreloans: true ignoretaxes: true ignorebankdeposits: true ignoreescrow: false`

# Add or set escrow using a sheet

| :books:  Set the escrow account balances for nation to the values in a spreadshet... |
|-|

<details><summary><bold><kbd>/escrow set_sheet</kbd><br></bold></summary><p>Set the escrow account balances for nation to the values in a spreadshet<br />The sheet must have a <code>nation</code> column, and then a column for each resource type<br />Escrow funds can be withdrawn at a later date by the receiver, such as when a blockade ends<br />Use the deposits sheet command to get a spreadsheet of the current escrow balances</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#transfersheet">TransferSheet</a><br />A google spreadsheet id or url. Must have a <code>nation</code> or <code>leader</code> column as well as the names of each resource<br /><code>[expireAfter]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />A time difference or unix timestamp which will resolve as a difference relative to the current date<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Escrow alerts

Setup blockade alerts: [Locutus/Wiki/blockade_tools](../wiki/blockade_tools)

`/role setalias locutusrole: ESCROW_GOV_ALERT discordrole: @escrowGovRole`