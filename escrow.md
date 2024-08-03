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

<details><summary><bold><kbd>/deposits check</kbd><br></bold></summary><p>Displays the account balance for a nation, alliance or guild<br>Balance info includes deposits, loans, grants, taxes and escrow</p><p><strong>Arguments:</strong></p><p><code>&lt;nationOrAllianceOrGuild&gt;</code> - [NationOrAllianceOrGuildOrTaxid](arguments#nationorallianceorguildortaxid)<br>Account to check holdings for<br>(A nation or alliance name, url or id, or a guild id, or a tax id or url)<br><code>[-a offshores]</code> - [Set](arguments#setdballiance)<br>The alliances to check transfers from<br>Otherwise the guild configured ones will be used<br>(A comma separated list of alliances)<br><code>[-c timeCutoff]</code> - [Long[Timestamp]](arguments#longtimestamp)<br>Only include transfers after this time<br>(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)<br><code>[-b includeBaseTaxes]</code> - [boolean](arguments#boolean)<br>Include all taxes in account balance<br><code>[-o ignoreInternalOffsets]</code> - [boolean](arguments#boolean)<br>Do NOT include manual offsets in account balance<br><code>[-t showCategories]</code> - [Boolean](arguments#boolean)<br>Show separate sections for taxes and deposits<br><code>[-d replyInDMs]</code> - [boolean](arguments#boolean)<br><code>[-e includeExpired]</code> - [boolean](arguments#boolean)<br>Include expired transfers<br><code>[-i includeIgnored]</code> - [boolean](arguments#boolean)<br>Include transfers marked as ignore<br><code>[-z allowCheckDeleted]</code> - [boolean](arguments#boolean)<br><code>[-h hideEscrowed]</code> - [boolean](arguments#boolean)<br>Hide the escrow balance </p>

---

</details>

| :books:  Create a google sheet of escrowed resources amounts for a set of nations |
|-|

<details><summary><bold><kbd>/escrow view_sheet</kbd><br></bold></summary><p>Create a google sheet of escrowed resources amounts for a set of nations</p><p><strong>Arguments:</strong></p><p>__Optional 1: Specific Nations:__<br>&gt; <code>[nations]</code> - [Set](arguments#setdbnation)<br>&gt; Specify the nations to include in the sheet<br>&gt; Defaults to current members<br>&gt; (A comma separated list of nations, alliances and filters)<br>__Optional 2: Include past members:__<br>&gt; <code>[-p includePastDepositors]</code> - [Set](arguments#setinteger)<br>&gt; Include all nations that have deposited in the past</p><p><code>[-s sheet]</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

| :books:  Get a sheet with member nations and their deposits... |
|-|

<details><summary><bold><kbd>/deposits sheet</kbd><br></bold></summary><p>Get a sheet with member nations and their deposits<br>Each nation&apos;s safekeep should match the total balance given by deposits commandAdd <code>-b</code> to <br>Add <code>-o</code> to not include any manual deposit offsets<br>Add <code>-d</code> to not include deposits<br>Add <code>-t</code> to not include taxes<br>Add <code>-l</code> to not include loans<br>Add <code>-g</code> to not include grants<br>Add <code>-p</code> to include past depositors<br>Add <code>-f</code> to force an update</p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - [Set](arguments#setdbnation)<br>A comma separated list of nations, alliances and filters<br><code>[offshores]</code> - [Set](arguments#setdballiance)<br>The alliances to track transfers from<br>(A comma separated list of alliances)<br><code>[-b ignoreTaxBase]</code> - [boolean](arguments#boolean)<br>use 0/0 as the tax base<br><code>[-o ignoreOffsets]</code> - [boolean](arguments#boolean)<br>Do NOT include any manual deposit offsets<br><code>[-ex includeExpired]</code> - [boolean](arguments#boolean)<br>Include ALL #expire and #decay transfers<br><code>[-i includeIgnored]</code> - [boolean](arguments#boolean)<br>Include #ignore transfers<br><code>[-t noTaxes]</code> - [boolean](arguments#boolean)<br>Do NOT include taxes<br><code>[-l noLoans]</code> - [boolean](arguments#boolean)<br>Do NOT include loans<br><code>[-g noGrants]</code> - [boolean](arguments#boolean)<br>Do NOT include grants<br><code>[-d noDeposits]</code> - [boolean](arguments#boolean)<br>Do NOT include deposits<br><code>[-p includePastDepositors]</code> - [Set](arguments#setinteger)<br>Include past depositors<br><code>[-e noEscrowSheet]</code> - [boolean](arguments#boolean)<br>Do NOT include escrow sheet<br><code>[-n useFlowNote]</code> - [DepositType](arguments#deposittype)<br>Only show the flow for this note<br>i.e. To only see funds marked as #TRADE<br>This is for transfer flow breakdown internal, withdrawal, and deposit<br>(A note to use for a bank transfer)<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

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

<details><summary><bold><kbd>/transfer bulk</kbd><br></bold></summary><p>Send multiple transfers to nations/alliances according to a sheet<br>The transfer sheet columns must be <code>nations</code> (which has the nations or alliance name/id/url)<br>and then there must be a column named for each resource type you wish to transfer<br>OR use a column called <code>resources</code> which has a resource list (e.g. a json object of the resources)</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [TransferSheet](arguments#transfersheet)<br>A google spreadsheet id or url. Must have a <code>nation</code> or <code>leader</code> column as well as the names of each resource<br><code>&lt;depositType&gt;</code> - [DepositTypeInfo](arguments#deposittypeinfo)<br>A DepositType optionally with a value and a city tag<br>See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a><br><code>[-n depositsAccount]</code> - [DBNation](arguments#dbnation)<br>The nation account to deduct from<br>(nation id, name or url)<br><code>[-a useAllianceBank]</code> - [DBAlliance](arguments#dballiance)<br>The alliance bank to send from<br>Defaults to the offshore<br>(An alliance name id or url)<br><code>[-o useOffshoreAccount]</code> - [DBAlliance](arguments#dballiance)<br>The alliance account to deduct from<br>Alliance must be registered to this guild<br>Defaults to all the alliances of this guild<br>(An alliance name id or url)<br><code>[-t taxAccount]</code> - [TaxBracket](arguments#taxbracket)<br>The tax account to deduct from<br>(A tax id or url)<br><code>[-ta existingTaxAccount]</code> - [boolean](arguments#boolean)<br>Deduct from the receiver&apos;s tax bracket account<br><code>[-e expire]</code> - [Long[Timediff]](arguments#longtimediff)<br>Have the transfer ignored from nation holdings after a timeframe<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-d decay]</code> - [Long[Timediff]](arguments#longtimediff)<br>Have the transfer decrease linearly over a timeframe<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-m convertToMoney]</code> - [boolean](arguments#boolean)<br><code>[-em escrow_mode]</code> - [EscrowMode](arguments#escrowmode)<br>The mode for escrowing funds (e.g. if the receiver is blockaded)<br>Defaults to never<br>(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br><code>[-b bypassChecks]</code> - [boolean](arguments#boolean)<br><code>[-f force]</code> - [boolean](arguments#boolean)<br><code>[-k key]</code> - [UUID](arguments#uuid)<br>Universally Unique IDentifier</p>

---

</details>

| :books:  Transfer from the alliance bank (alliance deposits) |
|-|

<details><summary><bold><kbd>/transfer resources</kbd><br></bold></summary><p>Transfer from the alliance bank (alliance deposits)</p><p><strong>Arguments:</strong></p><p><code>&lt;receiver&gt;</code> - [NationOrAlliance](arguments#nationoralliance)<br>A nation or alliance name, url or id. Prefix with <code>AA:</code> or <code>nation:</code> to avoid ambiguity if there exists both by the same name or id<br><code>&lt;transfer&gt;</code> - [Map[AllianceDepositLimit]](arguments#mapresourcetype-doublealliancedepositlimit)<br>A comma separated list of resources and their amounts, which will be restricted by an alliance&apos;s account balance<br><code>&lt;depositType&gt;</code> - [DepositTypeInfo](arguments#deposittypeinfo)<br>A DepositType optionally with a value and a city tag<br>See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a><br><code>[-n nationAccount]</code> - [DBNation](arguments#dbnation)<br>The nation account to deduct from<br>(nation id, name or url)<br><code>[-a senderAlliance]</code> - [DBAlliance](arguments#dballiance)<br>The alliance bank to send from<br>Defaults to the offshore<br>(An alliance name id or url)<br><code>[-o allianceAccount]</code> - [DBAlliance](arguments#dballiance)<br>The alliance account to deduct from<br>Alliance must be registered to this guild<br>Defaults to all the alliances of this guild<br>(An alliance name id or url)<br><code>[-t taxAccount]</code> - [TaxBracket](arguments#taxbracket)<br>The tax account to deduct from<br>(A tax id or url)<br><code>[-ta existingTaxAccount]</code> - [boolean](arguments#boolean)<br>Deduct from the receiver&apos;s tax bracket account<br><code>[-m onlyMissingFunds]</code> - [boolean](arguments#boolean)<br>Only send funds the receiver is lacking from the amount<br><code>[-e expire]</code> - [Long[Timediff]](arguments#longtimediff)<br>Have the transfer ignored from nation holdings after a timeframe<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-d decay]</code> - [Long[Timediff]](arguments#longtimediff)<br>Have the transfer decrease linearly to zero for balances over a timeframe<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-g token]</code> - [UUID](arguments#uuid)<br>Universally Unique IDentifier<br><code>[-c convertCash]</code> - [boolean](arguments#boolean)<br>Transfer valued at cash equivalent in nation holdings<br><code>[-em escrow_mode]</code> - [EscrowMode](arguments#escrowmode)<br>The mode for escrowing funds (e.g. if the receiver is blockaded)<br>Defaults to never<br>(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br><code>[-b bypassChecks]</code> - [boolean](arguments#boolean)<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Disburse raw resources needed to operate cities |
|-|

<details><summary><bold><kbd>/transfer raws</kbd><br></bold></summary><p>Disburse raw resources needed to operate cities</p><p><strong>Arguments:</strong></p><p><code>&lt;nationList&gt;</code> - [NationList](arguments#nationlist)<br>The nations to send to<br>(A comma separated list of nations, alliances and filters)<br>__Amount Options:__<br>&gt; <code>&lt;days&gt;</code> - [double](arguments#double)<br>&gt; Days of operation to send<br>&gt; (A decimal number)<br>&gt; <code>[-dc no_daily_cash]</code> - [boolean](arguments#boolean)<br>&gt; Do not send money below the daily login bonus<br>&gt; <code>[-c no_cash]</code> - [boolean](arguments#boolean)<br>&gt; Do not send ANY money<br>__Optional: Bank Note:__<br>&gt; <code>[bank_note=#tax]</code> - [DepositTypeInfo](arguments#deposittypeinfo)<br>&gt; Transfer note<br>&gt; Use <code>#IGNORE</code> to not deduct from deposits<br>&gt; (A DepositType optionally with a value and a city tag<br>&gt; See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br>&gt; <code>[-e expire]</code> - [Long[Timediff]](arguments#longtimediff)<br>&gt; Have the transfer ignored from nation holdings after a timeframe<br>&gt; (A time difference or unix timestamp which will resolve as a difference relative to the current date)<br>&gt; <code>[-d decay]</code> - [Long[Timediff]](arguments#longtimediff)<br>&gt; Have the transfer decrease linearly from balances over a timeframe<br>&gt; (A time difference or unix timestamp which will resolve as a difference relative to the current date)<br>&gt; <code>[-m deduct_as_cash]</code> - [boolean](arguments#boolean)<br>&gt; Have the transfer valued as cash in nation holdings<br>__Optional: Nation Account:__<br>&gt; <code>[-n nation_account]</code> - [DBNation](arguments#dbnation)<br>&gt; The guild&apos;s nation account to deduct from<br>&gt; Defaults to None if bulk disburse, else the receivers account<br>&gt; (nation id, name or url)<br>&gt; <code>[-em escrow_mode]</code> - [EscrowMode](arguments#escrowmode)<br>&gt; How to handle the transfer if the receiver is blockaded<br>&gt; Defaults to never escrow<br>&gt; (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br>__Optional: Specify Offshore/Bank:__<br>&gt; <code>[-a ingame_bank]</code> - [DBAlliance](arguments#dballiance)<br>&gt; The in-game alliance bank to send from<br>&gt; Defaults to the offshore set<br>&gt; (An alliance name id or url)<br>&gt; <code>[-o offshore_account]</code> - [DBAlliance](arguments#dballiance)<br>&gt; The account with the offshore to use<br>&gt; The alliance must be registered to this guild<br>&gt; Defaults to all the alliances of this guild<br>&gt; (An alliance name id or url)<br>__Optional: Tax Bracket Account (pick either or none):__<br>&gt; <code>[-t tax_account]</code> - [TaxBracket](arguments#taxbracket)<br>&gt; The tax account to deduct from<br>&gt; (A tax id or url)<br>&gt; <code>[-ta use_receiver_tax_account]</code> - [boolean](arguments#boolean)<br>&gt; Deduct from the receiver&apos;s tax bracket account<br><code>[-b bypass_checks]</code> - [boolean](arguments#boolean)<br>Skip checking receiver activity, blockade, VM etc.</p><p><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Withdraw from the alliance bank (nation balance) |
|-|

<details><summary><bold><kbd>/transfer self</kbd><br></bold></summary><p>Withdraw from the alliance bank (nation balance)</p><p><strong>Arguments:</strong></p><p>__Amount Options:__<br>&gt; <code>&lt;amount&gt;</code> - [Map[NationDepositLimit]](arguments#mapresourcetype-doublenationdepositlimit)<br>&gt; Amount to send<br>&gt; (A comma separated list of resources and their amounts, which will be restricted by an nations&apos;s account balance)<br><code>[-m only_send_missing]</code> - [boolean](arguments#boolean)<br>Only send funds the receiver is lacking from the amount<br>__Optional: Bank Note:__<br>&gt; <code>[bank_note=#deposit]</code> - [DepositTypeInfo](arguments#deposittypeinfo)<br>&gt; Transfer note<br>&gt; (A DepositType optionally with a value and a city tag<br>&gt; See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br>&gt; <code>[-e expire]</code> - [Long[Timediff]](arguments#longtimediff)<br>&gt; Have the transfer ignored from nation holdings after a timeframe<br>&gt; (A time difference or unix timestamp which will resolve as a difference relative to the current date)<br>&gt; <code>[-d decay]</code> - [Long[Timediff]](arguments#longtimediff)<br>&gt; Have the transfer decrease linearly from balances over a timeframe<br>&gt; (A time difference or unix timestamp which will resolve as a difference relative to the current date)<br>&gt; <code>[-c deduct_as_cash]</code> - [boolean](arguments#boolean)<br>&gt; Transfer valued at cash equivalent in nation balance<br>__Specify Offshore/Bank:__<br>&gt; <code>[-a ingame_bank]</code> - [DBAlliance](arguments#dballiance)<br>&gt; The in-game alliance bank to send from<br>&gt; Defaults to the offshore set<br>&gt; (An alliance name id or url)<br>&gt; <code>[-o offshore_account]</code> - [DBAlliance](arguments#dballiance)<br>&gt; The account with the offshore to use<br>&gt; The alliance must be registered to this guild<br>&gt; Defaults to all the alliances of this guild<br>&gt; (An alliance name id or url)<br>__Optional: Nation Account:__<br>&gt; <code>[-n nation_account]</code> - [DBNation](arguments#dbnation)<br>&gt; The guild&apos;s nation account to use<br>&gt; Defaults to your nation<br>&gt; (nation id, name or url)<br>&gt; <code>[-em escrow_mode]</code> - [EscrowMode](arguments#escrowmode)<br>&gt; How to handle the transfer if the receiver is blockaded<br>&gt; Defaults to never escrow<br>&gt; (The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br>__Optional: Tax Bracket Account (pick either or none):__<br>&gt; <code>[-t tax_account]</code> - [TaxBracket](arguments#taxbracket)<br>&gt; The guild&apos;s tax account to deduct from<br>&gt; Defaults to None<br>&gt; (A tax id or url)<br>&gt; <code>[-ta use_receiver_tax_account]</code> - [boolean](arguments#boolean)<br>&gt; OR deduct from the receiver&apos;s tax bracket account<br>&gt; Defaults to false<br><code>[-b bypass_checks]</code> - [boolean](arguments#boolean)<br>Skip checking receiver activity, blockade, VM etc.</p><p><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Transfer the missing resource amounts per city to a list of nations |
|-|

<details><summary><bold><kbd>/transfer warchest</kbd><br></bold></summary><p>Transfer the missing resource amounts per city to a list of nations</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [NationList](arguments#nationlist)<br>A comma separated list of nations, alliances and filters<br><code>&lt;resourcesPerCity&gt;</code> - [Map](arguments#mapresourcetype-double)<br>The resources each nation needs for each city<br>Only resources they are missing is sent<br>(A comma separated list of resources and their amounts)<br><code>[note]</code> - [DepositTypeInfo](arguments#deposittypeinfo)<br>The transfer note to use<br>Defaults to <code>#WARCHEST</code><br>(A DepositType optionally with a value and a city tag<br>See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br><code>[-s skipStockpile]</code> - [boolean](arguments#boolean)<br>Do not check nation stockpile<br>Sends the full amount of resources to each nation<br><code>[-n depositsAccount]</code> - [DBNation](arguments#dbnation)<br>The nation account to deduct from<br>(nation id, name or url)<br><code>[-a useAllianceBank]</code> - [DBAlliance](arguments#dballiance)<br>The alliance bank to send from<br>Defaults to the offshore<br>(An alliance name id or url)<br><code>[-o useOffshoreAccount]</code> - [DBAlliance](arguments#dballiance)<br>The alliance account to deduct from<br>Alliance must be registered to this guild<br>Defaults to all the alliances of this guild<br>(An alliance name id or url)<br><code>[-t taxAccount]</code> - [TaxBracket](arguments#taxbracket)<br>The tax account to deduct from<br>(A tax id or url)<br><code>[-ta existingTaxAccount]</code> - [boolean](arguments#boolean)<br>Deduct from the receiver&apos;s tax bracket account<br><code>[-e expire]</code> - [Long[Timediff]](arguments#longtimediff)<br>Have the transfer ignored from nation holdings after a timeframe<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-d decay]</code> - [Long[Timediff]](arguments#longtimediff)<br>Have the transfer decay linearly in balances over a timeframe<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-m convertToMoney]</code> - [boolean](arguments#boolean)<br>Have the transfer valued as cash in nation holdings<br><code>[-em escrow_mode]</code> - [EscrowMode](arguments#escrowmode)<br>The mode for escrowing funds (e.g. if the receiver is blockaded)<br>Defaults to never<br>(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br><code>[-b bypassChecks]</code> - [boolean](arguments#boolean)<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

### Legacy commands:

Add an argument such as `escrow:WHEN_BLOCKADED` to the legacy `!` commands

# Withdraw escrow

<details><summary><bold><kbd>/escrow withdraw</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;receiver&gt;</code> - [DBNation](arguments#dbnation)<br>nation id, name or url<br><code>&lt;amount&gt;</code> - [Map](arguments#mapresourcetype-double)<br>A comma separated list of resources and their amounts<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Add escrow

Add amounts to nation's existing escrow balance
- Use negative to remove escrow amounts
- See the arguments for handling cities/stockpile/military units

| :books:  Add funds to the escrow account for a set of nations... |
|-|

<details><summary><bold><kbd>/escrow add</kbd><br></bold></summary><p>Add funds to the escrow account for a set of nations<br>Escrow funds can be withdrawn at a later date by the receiver, such as when a blockade ends<br>To transfer funds from a nation&apos;s deposits into their escrow, see the transfer command</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [NationList](arguments#nationlist)<br>A comma separated list of nations, alliances and filters<br><code>[-b amountBase]</code> - [Map](arguments#mapresourcetype-double)<br>The base amount of resources to escrow<br>If per city is set, the highest value of each resource is chosen<br>(A comma separated list of resources and their amounts)<br><code>[-p amountPerCity]</code> - [Map](arguments#mapresourcetype-double)<br>Amount of resources to escrow for each city the receiver has<br>If base is set, the highest value of each resource is chosen<br>This uses the city count now, not when the funds are withdrawn later<br>(A comma separated list of resources and their amounts)<br><code>[-e amountExtra]</code> - [Map](arguments#mapresourcetype-double)<br>Additional resources to escrow<br>If a base or per city are set, this adds to what is calculated for that<br>(A comma separated list of resources and their amounts)<br><code>[-s subtractStockpile]</code> - [boolean](arguments#boolean)<br>Don&apos;t add escrow resources that the nation has in their stockpile<br><code>[-m subtractNationsUnits]</code> - [Set](arguments#setmilitaryunit)<br>When the nation has these units, don&apos;t add the resources equivalent to their cost<br>Useful to only give resources to those missing units<br>(A comma separated list of military units)<br><code>[-d subtractDeposits]</code> - [boolean](arguments#boolean)<br>Do not add escrow resources that the nation has in their deposits<br><code>[expireAfter]</code> - [Long[Timediff]](arguments#longtimediff)<br>Delete all receiver escrow after a time period<br>Recommended: 5d<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

## Set escrow

Overwrite existing and set nations escrow balance
- See the arguments for handling cities/stockpile/military units

| :books:  Set the escrow account balances for a set of nations... |
|-|

<details><summary><bold><kbd>/escrow set</kbd><br></bold></summary><p>Set the escrow account balances for a set of nations<br>Escrow funds can be withdrawn at a later date by the receiver, such as when a blockade ends<br>To transfer funds from a nation&apos;s deposits into their escrow, see the transfer command</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [NationList](arguments#nationlist)<br>A comma separated list of nations, alliances and filters<br><code>[-b amountBase]</code> - [Map](arguments#mapresourcetype-double)<br>The base amount of resources to escrow<br>If per city is set, the highest value of each resource is chosen<br>(A comma separated list of resources and their amounts)<br><code>[-p amountPerCity]</code> - [Map](arguments#mapresourcetype-double)<br>Amount of resources to escrow for each city the receiver has<br>If base is set, the highest value of each resource is chosen<br>This uses the city count now, not when the funds are withdrawn later<br>(A comma separated list of resources and their amounts)<br><code>[-e amountExtra]</code> - [Map](arguments#mapresourcetype-double)<br>Additional resources to escrow<br>If a base or per city are set, this adds to what is calculated for that<br>(A comma separated list of resources and their amounts)<br><code>[-s subtractStockpile]</code> - [boolean](arguments#boolean)<br>Don&apos;t add escrow resources that the nation has in their stockpile<br><code>[-m subtractNationsUnits]</code> - [Set](arguments#setmilitaryunit)<br>When the nation has these units, don&apos;t add the resources equivalent to their cost<br>Useful to only give resources to those missing units<br>(A comma separated list of military units)<br><code>[-d subtractDeposits]</code> - [boolean](arguments#boolean)<br>Do not add escrow resources that the nation has in their deposits<br><code>[expireAfter]</code> - [Long[Timediff]](arguments#longtimediff)<br>Delete all receiver escrow after a time period<br>Recommended: 5d<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Reset escrow

`/deposits reset nations:  ignoregrants: true ignoreloans: true ignoretaxes: true ignorebankdeposits: true ignoreescrow: false`

# Add or set escrow using a sheet

| :books:  Set the escrow account balances for nation to the values in a spreadshet... |
|-|

<details><summary><bold><kbd>/escrow set_sheet</kbd><br></bold></summary><p>Set the escrow account balances for nation to the values in a spreadshet<br>The sheet must have a <code>nation</code> column, and then a column for each resource type<br>Escrow funds can be withdrawn at a later date by the receiver, such as when a blockade ends<br>Use the deposits sheet command to get a spreadsheet of the current escrow balances</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - [TransferSheet](arguments#transfersheet)<br>A google spreadsheet id or url. Must have a <code>nation</code> or <code>leader</code> column as well as the names of each resource<br><code>[expireAfter]</code> - [Long[Timediff]](arguments#longtimediff)<br>A time difference or unix timestamp which will resolve as a difference relative to the current date<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Escrow alerts

Setup blockade alerts: [Locutus/Wiki/blockade_tools](../wiki/blockade_tools)

`/role setalias locutusrole: ESCROW_GOV_ALERT discordrole: @escrowGovRole`