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

<details><summary><bold><kbd>/deposits check</kbd><br></bold></summary><p>Displays the account balance for a nation, alliance or guild<br>Balance info includes deposits, loans, grants, taxes and escrow</p><p><strong>Arguments:</strong></p><p><code>&lt;nationOrAllianceOrGuild&gt;</code> - <a href="https://t.ly/maKT#nationorallianceorguildortaxid">NationOrAllianceOrGuildOrTaxid</a></p><blockquote>Account to check holdings for<br>(A nation or alliance name, url or id, or a guild id, or a tax id or url)<br></blockquote><p><code>[-a offshores]</code> - <a href="https://t.ly/maKT#setdballiance">Set</a></p><blockquote>The alliances to check transfers from<br>Otherwise the guild configured ones will be used<br>(A comma separated list of alliances)<br></blockquote><p><code>[-c timeCutoff]</code> - <a href="https://t.ly/maKT#longtimestamp">Long[Timestamp]</a></p><blockquote>Only include transfers after this time<br>(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)<br></blockquote><p><code>[-b includeBaseTaxes]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Include all taxes in account balance<br></blockquote><p><code>[-o ignoreInternalOffsets]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include manual offsets in account balance<br></blockquote><p><code>[-t showCategories]</code> - <a href="https://t.ly/maKT#boolean">Boolean</a></p><blockquote>Show separate sections for taxes and deposits<br></blockquote><p><code>[-d replyInDMs]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-e includeExpired]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Include expired transfers<br></blockquote><p><code>[-i includeIgnored]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Include transfers marked as ignore<br></blockquote><p><code>[-z allowCheckDeleted]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-h hideEscrowed]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Hide the escrow balance <br></blockquote>

---

</details>

| :books:  Create a google sheet of escrowed resources amounts for a set of nations |
|-|

<details><summary><bold><kbd>/escrow view_sheet</kbd><br></bold></summary><p>Create a google sheet of escrowed resources amounts for a set of nations</p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[-p includePastDepositors]</code> - <a href="https://t.ly/maKT#setinteger">Set</a></p><p><code>[-s sheet]</code> - <a href="https://t.ly/maKT#spreadsheet">SpreadSheet</a></p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote>

---

</details>

| :books:  Get a sheet with member nations and their deposits... |
|-|

<details><summary><bold><kbd>/deposits sheet</kbd><br></bold></summary><p>Get a sheet with member nations and their deposits<br>Each nation&apos;s safekeep should match the total balance given by deposits commandAdd <code>-b</code> to <br>Add <code>-o</code> to not include any manual deposit offsets<br>Add <code>-d</code> to not include deposits<br>Add <code>-t</code> to not include taxes<br>Add <code>-l</code> to not include loans<br>Add <code>-g</code> to not include grants<code><br>Add </code>-p<code> to include past depositors<br>Add </code>-f<code> to force an update<br><br>**Arguments:**<br><br></code><a href="https://t.ly/maKT#setdbnation">nations]` - [Set</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[offshores]</code> - <a href="https://t.ly/maKT#setdballiance">Set</a></p><blockquote>The alliances to track transfers from<br>(A comma separated list of alliances)<br></blockquote><p><code>[-b ignoreTaxBase]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>use 0/0 as the tax base<br></blockquote><p><code>[-o ignoreOffsets]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include any manual deposit offesets<br></blockquote><p><code>[-t noTaxes]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include taxes<br></blockquote><p><code>[-l noLoans]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include loans<br></blockquote><p><code>[-g noGrants]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include grants<br></blockquote><p><code>[-d noDeposits]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include deposits<br></blockquote><p><code>[-p includePastDepositors]</code> - <a href="https://t.ly/maKT#setinteger">Set</a></p><blockquote>Include past depositors<br></blockquote><p><code>[-e noEscrowSheet]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do NOT include escrow sheet<br></blockquote><p><code>[-n useFlowNote]</code> - <a href="https://t.ly/maKT#deposittype">DepositType</a></p><blockquote>Only show the flow for this note<br>i.e. To only see funds marked as #TRADE<br>This is for transfer flow breakdown internal, withdrawal, and deposit<br>(A note to use for a bank transfer)<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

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

`/transfer self transfer: food=10 escrow_mode: WHEN_BLOCKADED`

### Slash commands:

| :books:  Send multiple transfers to nations/alliances according to a sheet... |
|-|

<details><summary><bold><kbd>/transfer bulk</kbd><br></bold></summary><p>Send multiple transfers to nations/alliances according to a sheet<br>The transfer sheet columns must be <code>nations</code> (which has the nations or alliance name/id/url)<br>and then there must be a column named for each resource type you wish to transfer<br>OR use a column called <code>resources</code> which has a resource list (e.g. a json object of the resources)</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="https://t.ly/maKT#transfersheet">TransferSheet</a></p><blockquote>A google spreadsheet id or url. Must have a `nation` or `leader` column as well as the names of each resource<br></blockquote><p><code>&lt;depositType&gt;</code> - <a href="https://t.ly/maKT#deposittypeinfo">DepositTypeInfo</a></p><blockquote>A DepositType optionally with a value and a city tag<br></blockquote><p><code>[-n depositsAccount]</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>The nation account to deduct from<br>(nation id, name or url)<br></blockquote><p><code>[-a useAllianceBank]</code> - <a href="https://t.ly/maKT#dballiance">DBAlliance</a></p><blockquote>The alliance bank to send from<br>Defaults to the offshore<br>(An alliance name id or url)<br></blockquote><p><code>[-o useOffshoreAccount]</code> - <a href="https://t.ly/maKT#dballiance">DBAlliance</a></p><blockquote>The alliance account to deduct from<br>Alliance must be registered to this guild<br>Defaults to all the alliances of this guild<br>(An alliance name id or url)<br></blockquote><p><code>[-t taxAccount]</code> - <a href="https://t.ly/maKT#taxbracket">TaxBracket</a></p><blockquote>The tax account to deduct from<br>(A tax id or url)<br></blockquote><p><code>[-ta existingTaxAccount]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Deduct from the receiver&apos;s tax bracket account<br></blockquote><p><code>[-e expire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Have the transfer ignored from nation holdings after a timeframe<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-m convertToMoney]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-em escrow_mode]</code> - <a href="https://t.ly/maKT#escrowmode">EscrowMode</a></p><blockquote>The mode for escrowing funds (e.g. if the receiver is blockaded)<br>Defaults to never<br>(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br></blockquote><p><code>[-b bypassChecks]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-k key]</code> - <a href="https://t.ly/maKT#uuid">UUID</a></p><blockquote>Universally Unique IDentifier<br></blockquote>

---

</details>

| :books:  Transfer from the alliance bank (alliance deposits) |
|-|

<details><summary><bold><kbd>/transfer resources</kbd><br></bold></summary><p>Transfer from the alliance bank (alliance deposits)</p><p><strong>Arguments:</strong></p><p><code>&lt;receiver&gt;</code> - <a href="https://t.ly/maKT#nationoralliance">NationOrAlliance</a></p><blockquote>A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id<br></blockquote><p><code>&lt;transfer&gt;</code> - <a href="https://t.ly/maKT#mapresourcetype-doublealliancedepositlimit">Map[AllianceDepositLimit]</a></p><blockquote>A comma separated list of resources and their amounts, which will be restricted by an alliance&apos;s account balance<br></blockquote><p><code>&lt;depositType&gt;</code> - <a href="https://t.ly/maKT#deposittypeinfo">DepositTypeInfo</a></p><blockquote>A DepositType optionally with a value and a city tag<br></blockquote><p><code>[-n nationAccount]</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>The nation account to deduct from<br>(nation id, name or url)<br></blockquote><p><code>[-a senderAlliance]</code> - <a href="https://t.ly/maKT#dballiance">DBAlliance</a></p><blockquote>The alliance bank to send from<br>Defaults to the offshore<br>(An alliance name id or url)<br></blockquote><p><code>[-o allianceAccount]</code> - <a href="https://t.ly/maKT#dballiance">DBAlliance</a></p><blockquote>The alliance account to deduct from<br>Alliance must be registered to this guild<br>Defaults to all the alliances of this guild<br>(An alliance name id or url)<br></blockquote><p><code>[-t taxAccount]</code> - <a href="https://t.ly/maKT#taxbracket">TaxBracket</a></p><blockquote>The tax account to deduct from<br>(A tax id or url)<br></blockquote><p><code>[-ta existingTaxAccount]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Deduct from the receiver&apos;s tax bracket account<br></blockquote><p><code>[-m onlyMissingFunds]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Only send funds the receiver is lacking from the amount<br></blockquote><p><code>[-e expire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Have the transfer ignored from nation holdings after a timeframe<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-g token]</code> - <a href="https://t.ly/maKT#uuid">UUID</a></p><blockquote>Universally Unique IDentifier<br></blockquote><p><code>[-c convertCash]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Transfer valued at cash equivalent in nation holdings<br></blockquote><p><code>[-em escrow_mode]</code> - <a href="https://t.ly/maKT#escrowmode">EscrowMode</a></p><blockquote>The mode for escrowing funds (e.g. if the receiver is blockaded)<br>Defaults to never<br>(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br></blockquote><p><code>[-b bypassChecks]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

| :books:  Disburse raw resources needed to operate cities |
|-|

<details><summary><bold><kbd>/transfer raws</kbd><br></bold></summary><p>Disburse raw resources needed to operate cities</p><p><strong>Arguments:</strong></p><p><code>&lt;nationList&gt;</code> - <a href="https://t.ly/maKT#nationlist">NationList</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>&lt;daysDefault&gt;</code> - <a href="https://t.ly/maKT#double">double</a></p><blockquote>Days of operation to send<br>(A decimal number)<br></blockquote><p><code>[depositType=#tax]</code> - <a href="https://t.ly/maKT#deposittypeinfo">DepositTypeInfo</a></p><blockquote>The transfer note<br>Use `#IGNORE` to not deduct from deposits<br>(A DepositType optionally with a value and a city tag)<br></blockquote><p><code>[-d noDailyCash]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not send money below the daily login bonus<br></blockquote><p><code>[-c noCash]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not send ANY money<br></blockquote><p><code>[-n depositsAccount]</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>The nation account to deduct from<br>(nation id, name or url)<br></blockquote><p><code>[-a useAllianceBank]</code> - <a href="https://t.ly/maKT#dballiance">DBAlliance</a></p><blockquote>The alliance bank to send from<br>Defaults to the offshore<br>(An alliance name id or url)<br></blockquote><p><code>[-o useOffshoreAccount]</code> - <a href="https://t.ly/maKT#dballiance">DBAlliance</a></p><blockquote>The alliance account to deduct from<br>Alliance must be registered to this guild<br>Defaults to all the alliances of this guild<br>(An alliance name id or url)<br></blockquote><p><code>[-t taxAccount]</code> - <a href="https://t.ly/maKT#taxbracket">TaxBracket</a></p><blockquote>The tax account to deduct from<br>(A tax id or url)<br></blockquote><p><code>[-ta existingTaxAccount]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Deduct from the receiver&apos;s tax bracket account<br></blockquote><p><code>[-e expire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Have the transfer ignored from nation holdings after a timeframe<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-m convertToMoney]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Have the transfer valued as cash in nation holdings<br></blockquote><p><code>[-em escrow_mode]</code> - <a href="https://t.ly/maKT#escrowmode">EscrowMode</a></p><blockquote>The mode for escrowing funds (e.g. if the receiver is blockaded)<br>Defaults to never<br>(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br></blockquote><p><code>[-b bypassChecks]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

| :books:  Withdraw from the alliance bank (your deposits) |
|-|

<details><summary><bold><kbd>/transfer self</kbd><br></bold></summary><p>Withdraw from the alliance bank (your deposits)</p><p><strong>Arguments:</strong></p><p><code>&lt;transfer&gt;</code> - <a href="https://t.ly/maKT#mapresourcetype-doublenationdepositlimit">Map[NationDepositLimit]</a></p><blockquote>A comma separated list of resources and their amounts, which will be restricted by an nations&apos;s account balance<br></blockquote><p><code>[depositType=#deposit]</code> - <a href="https://t.ly/maKT#deposittypeinfo">DepositTypeInfo</a></p><blockquote>A DepositType optionally with a value and a city tag<br></blockquote><p><code>[-n depositsAccount]</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>The nation account to deduct from<br>(nation id, name or url)<br></blockquote><p><code>[-a useAllianceBank]</code> - <a href="https://t.ly/maKT#dballiance">DBAlliance</a></p><blockquote>The alliance bank to send from<br>Defaults to the offshore<br>(An alliance name id or url)<br></blockquote><p><code>[-o useOffshoreAccount]</code> - <a href="https://t.ly/maKT#dballiance">DBAlliance</a></p><blockquote>The alliance account to deduct from<br>Alliance must be registered to this guild<br>Defaults to all the alliances of this guild<br>(An alliance name id or url)<br></blockquote><p><code>[-t taxAccount]</code> - <a href="https://t.ly/maKT#taxbracket">TaxBracket</a></p><blockquote>The tax account to deduct from<br>(A tax id or url)<br></blockquote><p><code>[-ta existingTaxAccount]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Deduct from the receiver&apos;s tax bracket account<br></blockquote><p><code>[-m onlyMissingFunds]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Only send funds the receiver is lacking from the amount<br></blockquote><p><code>[-e expire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Have the transfer ignored from nation holdings after a timeframe<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-g token]</code> - <a href="https://t.ly/maKT#uuid">UUID</a></p><blockquote>Universally Unique IDentifier<br></blockquote><p><code>[-c convertCash]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Transfer valued at cash equivalent in nation holdings<br></blockquote><p><code>[-em escrow_mode]</code> - <a href="https://t.ly/maKT#escrowmode">EscrowMode</a></p><blockquote>The mode for escrowing funds (e.g. if the receiver is blockaded)<br>Defaults to never<br>(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br></blockquote><p><code>[-b bypassChecks]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

| :books:  Transfer the missing resource amounts per city to a list of nations |
|-|

<details><summary><bold><kbd>/transfer warchest</kbd><br></bold></summary><p>Transfer the missing resource amounts per city to a list of nations</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="https://t.ly/maKT#nationlist">NationList</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>&lt;resourcesPerCity&gt;</code> - <a href="https://t.ly/maKT#mapresourcetype-double">Map</a></p><blockquote>The resources each nation needs for each city<br>Only resources they are missing is sent<br>(A comma separated list of resources and their amounts)<br></blockquote><p><code>[note]</code> - <a href="https://t.ly/maKT#deposittypeinfo">DepositTypeInfo</a></p><blockquote>The transfer note to use<br>Defaults to `#WARCHEST`<br>(A DepositType optionally with a value and a city tag)<br></blockquote><p><code>[-s skipStockpile]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not check nation stockpile<br>Sends the full amount of resources to each nation<br></blockquote><p><code>[-n depositsAccount]</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>The nation account to deduct from<br>(nation id, name or url)<br></blockquote><p><code>[-a useAllianceBank]</code> - <a href="https://t.ly/maKT#dballiance">DBAlliance</a></p><blockquote>The alliance bank to send from<br>Defaults to the offshore<br>(An alliance name id or url)<br></blockquote><p><code>[-o useOffshoreAccount]</code> - <a href="https://t.ly/maKT#dballiance">DBAlliance</a></p><blockquote>The alliance account to deduct from<br>Alliance must be registered to this guild<br>Defaults to all the alliances of this guild<br>(An alliance name id or url)<br></blockquote><p><code>[-t taxAccount]</code> - <a href="https://t.ly/maKT#taxbracket">TaxBracket</a></p><blockquote>The tax account to deduct from<br>(A tax id or url)<br></blockquote><p><code>[-ta existingTaxAccount]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Deduct from the receiver&apos;s tax bracket account<br></blockquote><p><code>[-e expire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Have the transfer ignored from nation holdings after a timeframe<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-m convertToMoney]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Have the transfer valued as cash in nation holdings<br></blockquote><p><code>[-em escrow_mode]</code> - <a href="https://t.ly/maKT#escrowmode">EscrowMode</a></p><blockquote>The mode for escrowing funds (e.g. if the receiver is blockaded)<br>Defaults to never<br>(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br></blockquote><p><code>[-b bypassChecks]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

### Legacy commands:

Add an argument such as `escrow:WHEN_BLOCKADED` to the legacy `!` commands

# Withdraw escrow

<details><summary><bold><kbd>/escrow withdraw</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;receiver&gt;</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>nation id, name or url<br></blockquote><p><code>&lt;amount&gt;</code> - <a href="https://t.ly/maKT#mapresourcetype-double">Map</a></p><blockquote>A comma separated list of resources and their amounts<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

# Add escrow

Add amounts to nation's existing escrow balance
- Use negative to remove escrow amounts
- See the arguments for handling cities/stockpile/military units

| :books:  Add funds to the escrow account for a set of nations... |
|-|

<details><summary><bold><kbd>/escrow add</kbd><br></bold></summary><p>Add funds to the escrow account for a set of nations<br>Escrow funds can be withdrawn at a later date by the receiver, such as when a blockade ends<br>To transfer funds from a nation&apos;s deposits into their escrow, see the transfer command</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="https://t.ly/maKT#nationlist">NationList</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[-b amountBase]</code> - <a href="https://t.ly/maKT#mapresourcetype-double">Map</a></p><blockquote>The base amount of resources to escrow<br>If per city is set, the highest value of each resource is chosen<br>(A comma separated list of resources and their amounts)<br></blockquote><p><code>[-p amountPerCity]</code> - <a href="https://t.ly/maKT#mapresourcetype-double">Map</a></p><blockquote>Amount of resources to escrow for each city the receiver has<br>If base is set, the highest value of each resource is chosen<br>This uses the city count now, not when the funds are withdrawn later<br>(A comma separated list of resources and their amounts)<br></blockquote><p><code>[-e amountExtra]</code> - <a href="https://t.ly/maKT#mapresourcetype-double">Map</a></p><blockquote>Additional resources to escrow<br>If a base or per city are set, this adds to what is calculated for that<br>(A comma separated list of resources and their amounts)<br></blockquote><p><code>[-s subtractStockpile]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Don&apos;t add escrow resources that the nation has in their stockpile<br></blockquote><p><code>[-m subtractNationsUnits]</code> - <a href="https://t.ly/maKT#setmilitaryunit">Set</a></p><blockquote>When the nation has these units, don&apos;t add the resources equivalent to their cost<br>Useful to only give resources to those missing units<br>(A comma separated list of military units)<br></blockquote><p><code>[-d subtractDeposits]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not add escrow resources that the nation has in their deposits<br></blockquote><p><code>[expireAfter]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Delete all receiver escrow after a time period<br>Recommended: 5d<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

## Set escrow

Overwrite existing and set nations escrow balance
- See the arguments for handling cities/stockpile/military units

| :books:  Set the escrow account balances for a set of nations... |
|-|

<details><summary><bold><kbd>/escrow set</kbd><br></bold></summary><p>Set the escrow account balances for a set of nations<br>Escrow funds can be withdrawn at a later date by the receiver, such as when a blockade ends<br>To transfer funds from a nation&apos;s deposits into their escrow, see the transfer command</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="https://t.ly/maKT#nationlist">NationList</a></p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[-b amountBase]</code> - <a href="https://t.ly/maKT#mapresourcetype-double">Map</a></p><blockquote>The base amount of resources to escrow<br>If per city is set, the highest value of each resource is chosen<br>(A comma separated list of resources and their amounts)<br></blockquote><p><code>[-p amountPerCity]</code> - <a href="https://t.ly/maKT#mapresourcetype-double">Map</a></p><blockquote>Amount of resources to escrow for each city the receiver has<br>If base is set, the highest value of each resource is chosen<br>This uses the city count now, not when the funds are withdrawn later<br>(A comma separated list of resources and their amounts)<br></blockquote><p><code>[-e amountExtra]</code> - <a href="https://t.ly/maKT#mapresourcetype-double">Map</a></p><blockquote>Additional resources to escrow<br>If a base or per city are set, this adds to what is calculated for that<br>(A comma separated list of resources and their amounts)<br></blockquote><p><code>[-s subtractStockpile]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Don&apos;t add escrow resources that the nation has in their stockpile<br></blockquote><p><code>[-m subtractNationsUnits]</code> - <a href="https://t.ly/maKT#setmilitaryunit">Set</a></p><blockquote>When the nation has these units, don&apos;t add the resources equivalent to their cost<br>Useful to only give resources to those missing units<br>(A comma separated list of military units)<br></blockquote><p><code>[-d subtractDeposits]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not add escrow resources that the nation has in their deposits<br></blockquote><p><code>[expireAfter]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Delete all receiver escrow after a time period<br>Recommended: 5d<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

# Reset escrow

`/deposits reset nations:  ignoregrants: true ignoreloans: true ignoretaxes: true ignorebankdeposits: true ignoreescrow: false`

# Add or set escrow using a sheet

| :books:  Set the escrow account balances for nation to the values in a spreadshet... |
|-|

<details><summary><bold><kbd>/escrow set_sheet</kbd><br></bold></summary><p>Set the escrow account balances for nation to the values in a spreadshet<br>The sheet must have a <code>nation</code> column, and then a column for each resource type<br>Escrow funds can be withdrawn at a later date by the receiver, such as when a blockade ends<br>Use the deposits sheet command to get a spreadsheet of the current escrow balances</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="https://t.ly/maKT#transfersheet">TransferSheet</a></p><blockquote>A google spreadsheet id or url. Must have a `nation` or `leader` column as well as the names of each resource<br></blockquote><p><code>[expireAfter]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>A time difference or unix timestamp which will resolve as a difference relative to the current date<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

# Escrow alerts

Setup blockade alerts: [Locutus/Wiki/blockade_tools](../wiki/blockade_tools)

`/role setalias locutusrole: ESCROW_GOV_ALERT discordrole: @escrowGovRole`