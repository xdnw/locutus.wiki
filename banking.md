The bot can enable withdrawals from the local alliance bank, or a bot managed offshore.
It is recommended to use an offshore as an alliance bank will be looted from wars.
Enable banking on discord servers (such as for a player corporation) without an alliance by using an offshore.

You can use the public offshore or setup your own.
Automatic withdrawals for member deposits can be enabled.

See also: [Deposits](../wiki/deposits)

# Prerequisites

Setting up member roles: [Registering Roles](../wiki/initial_setup#creating-and-registering-roles)

If you are an alliance:

| :books:  Your alliance id |
|-|

<details><summary><bold><kbd>/settings_default registeralliance</kbd><br></bold></summary><p>Your alliance id</p><p><strong>Arguments:</strong></p><p><code>&lt;alliances&gt;</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />A comma separated list of alliances</p>

---

</details>

If you want to run your own offshore, or use the local bank:

| :books:  API key found at the bottom of: <https://politicsandwar.com/account/>... |
|-|

<details><summary><bold><kbd>/settings_default registerapikey</kbd><br></bold></summary><p>API key found at the bottom of: <a href="https://politicsandwar.com/account/"><a href="https://politicsandwar.com/account/">https://politicsandwar.com/account/</a></a><br />Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)<br />Needed for alliance functions and information access, such as calculating resource dispersal, sending mail<br /><img src="https://github.com/xdnw/locutus/blob/master/src/main/resources/img/api_key.png?raw=true" alt="Api Key Example" /></p><p><strong>Arguments:</strong></p><p><code>&lt;apiKeys&gt;</code> - <a href="arguments#liststringtextarea">List<String>[TextArea]</a><br />Multiple words or text separated by spaces<br />Use quotes for multi-word arguments</p>

---

</details>

# Using the public offshore

Alliance or corporate accounts will hold the funds that you send to the offshore alliance in-game.

Withdrawals will send from the offshore alliance to the receiver and deduct from your offshore account.

This bot can track nation deposits with your alliance or corporation, but you are responsible for managing their balances in your guild.
If member withdrawals are enabled, they will only be able to withdraw if you have sufficient funds in your offshore account.

The bot owner runs the public offshore. For Locutus that is `Borg`.
Use the who command to see the current offshore alliance

`/who nationoralliances: Borg`

Set that alliance as your offshore:

| :books:  Set the bot managed offshore for this guild... |
|-|

<details><summary><bold><kbd>/offshore add</kbd><br></bold></summary><p>Set the bot managed offshore for this guild<br />The alliance must use a guild with locutus settings <code>ALLIANCE_ID</code> and <code>API_KEY</code> set, and the coalitions <code>offshore</code> and <code>offshoring</code> set to include the offshore alliance</p><p><strong>Arguments:</strong></p><p><code>&lt;offshoreAlliance&gt;</code> - <a href="arguments#dballiance">DBAlliance</a><br />An alliance name id or url<br /><code>[-n newAccount]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-i importAccount]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

**Alternatively** you can use the coalition command in your alliance server to set `OFFSHORE` to the desired offshore alliance, and ensure `OFFSHORING` is empty

`/coalition create alliances:  coalitionname: OFFSHORE`

`/coalition delete coalitionname: OFFSHORING`

And ask an admin in the offshore alliance to add your alliance to the `OFFSHORING` coalition

Note: Your offshore will updated automatically if a new public offshore is made

<details><summary>Legal/Disclaimer</summary>Offshoring and bot services are non political, and should be assumed to continue operating regardless of any attacks on Borg.

Borg is not an arbitration body. In-game drama or actions are not a concern if they do not break any game rules.

If there is evidence of breaking game rules, relevant funds will be frozen until it can be resolved by game moderators.

It is assumed whoever owns the discord has full authority to withdraw funds.

Anyone given econ roles on discord can withdraw to whatever limits have been set via the bot.

If the owner has been inactive without notice for over one month (both on discord and in-game), no one can access funds, nor is there a succession plan - funds can be transferred to stakeholders if there is reasonable claim. Reasonable claim can be considered:
- Alliance leadership (in-game)
- Discord admin perms
- Deposits (sheet, bank log, in-game or discord position etc.) (Alliance leader / admin takes precedence over deposits)

If there is a dispute with the above process, it must be resolved by the people disputing it (not Borg).</details>

# Offshoring funds

## For my alliance

**Option 1:** Send Via Same Alliance
- Send from your alliance to the offshore alliance. No note is required

**Option 2:** Send Via Other Alliance
- Send from any alliance to the offshore alliance with the note `#alliance=1234`
(where `1234` is your alliance id)

**Option 3:** Via Trade
(See below. Same instructions as corporate account)


## For my corporation

**Option 1:** Via Alliance Bank
- Send the funds to the offshore alliance with the note `#guild=1234`
(where `1234` is your guild id)
[How-To: Obtaining Guild Id](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)

**Option 2:** Via Trade

Specify a receiver nation that has bank access to an alliance using the offshore, who has provided credentials to the bot (i.e. `/credentials login`)

- Input the amount you wish to deposit

- Run the command in the discord server you wish to deposit into (i.e. your alliance or corporate server)

`/trade accept receiver: Borg amount: {food=1,coal=3,money=4}`

Note: If the banker has not provided their login, or the sender has not provided their api, then trades must be sent to the receiver.
- Create a __private__ trade of either a `$0` ppu sell offer, or a food buy offer __over__ `$100,000` ppu.
- You will run the commands in the discord server you wish to deposit into (i.e. your alliance or corporate server)
- Use the command `/trade accept` without specifying an amount, only the receiver who you sent the trades to

<details><summary><bold><kbd>/trade accept</kbd><br></bold></summary><p>Deposit your pending trades into your nation's holdings for this guild<br />The receiver must be authenticated with the bot and have bank access in an alliance<br />Only resources sold for $0 or food bought for cash are accepted</p><p><strong>Arguments:</strong></p><p><code>&lt;receiver&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url<br /><code>[amount]</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />A comma separated list of resources and their amounts<br /><code>[-a useLogin]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# For my nation

You can deposit with an alliance or corporation that has enabled withdrawals.
Alternatively join the Locutus Corporation server and open a ticket to deposit there:
- <https://discord.gg/cUuskPDrB7>

# Checking alliance/guild balance

Use the command with either your alliance or guild id.
The command must be run in the guild for that account.
- [How-To: Obtaining Guild Id](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)

`/deposits check nationorallianceorguild: `

# Using the local alliance

It is recommended to use an offshore instead, to avoid loot losses.
To enable banking using the local alliance, use your alliance url in:

`/offshore add offshorealliance: `

**Alternatively** you can use the coalition command to set both `OFFSHORE` and `OFFSHORING` to your alliance

`/coalition add alliances:  coalitionname: OFFSHORE`

`/coalition add alliances:  coalitionname: OFFSHORING`

And no other values are set:

`/coalition list`

# Running your own offshore

Go to the discord guild for your offshore, or create a new one if it does not exist.
Ensure no other alliance is registered for that guild:

`/settings delete key: ALLIANCE_ID`

### Register the alliance and api key

Set the alliance to the alliance for your offshore.

`/settings_default registeralliance alliances: `

Set the api key to someone with bank access in the offshore alliance.
- For the api key, enable whitelisted access from the account page: <https://politicsandwar.com/account/>

`/settings_default registerapikey apikeys: `

### Set it as an offshore

In the guild for your offshore, use the alliance id of the offshore:

`/offshore add offshorealliance: `

**Alternatively**, you can use the coalition command to set both `OFFSHORE` and `OFFSHORING` to your offshore alliance

`/coalition add alliances:  coalitionname: OFFSHORE`

`/coalition add alliances:  coalitionname: OFFSHORING`

And ensure ONLY past offshores (not connected to any other guild) are set as those coalitions

`/coalition list`

### Set the offshore in your alliance or corporation

Go to the guild you have setup for your alliance or corporation, and use the offshore add command with the alliance id of your offshore:

`/offshore add offshorealliance: `

**Alternatively**:
1. In your alliance/corporation server, use the coalition command to set `OFFSHORE` and ensure `OFFSHORING` is not set

`/coalition add alliances:  coalitionname: OFFSHORE`
`/coalition delete coalitionname: OFFSHORING`

2. In your offshore server, add your alliance id (if an alliance) or guild id (if corporation) to the `OFFSHORING` coalition

`/coalition add alliances:  coalitionname: OFFSHORING`

### Check deposits of alliances or guilds

In the offshore server, as above, use the deposits command with the alliance or guild id you wish to check

`/deposits check nationorallianceorguild: `

Or get a spreadsheet and breakdown

| :books:  Compare the stockpile in the offshore alliance in-game bank to the total account balances of all offshoring alliances/guilds |
|-|

<details><summary><bold><kbd>/offshore accountsheet</kbd><br></bold></summary><p>Compare the stockpile in the offshore alliance in-game bank to the total account balances of all offshoring alliances/guilds</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

### Adjust the balance of any alliance or corporation

Deposits are automatically tracked, but you may need to adjust balances if funds are sent from another source, using the wrong note, or to set initial amounts.
Use the alliance or guild id as the account, and then the amounts you wish to add.


`/deposits add accounts:  amount:  note: #deposit`

### Creating a new offshore (e.g. during war)

In the offshore server, add the new offshore using the alliance id of the new offshore:

`/offshore add offshorealliance: `

Guilds using the previous offshore should be updated.
You can manually add an offshore by going to the alliance or corporation discord which has an account and adding the alliance id of the offshore to the `offshore` coalition.

`/coalition add alliances: id of offshore coalitionname: OFFSHORE`

# Removing an offshore

If you wish to stop using an offshore. In the alliance or corporation discord:

`/coalition remove coalitionname: OFFSHORE`

`/coalition remove coalitionname: OFFSHORING`

Note: If a new offshore is created, use offshore add to add it. You should keep deleted alliances for deposit tracking purposes

# Enabling member withdrawals

### Set your member role:

`/role setalias locutusrole: MEMBER discordrole: @someRole`

### To allow members to use the offshore command or embed (if enabled)

`/settings_bank_access member_can_withdraw enabled: true`

### To enable a role to withdraw their own funds.
(where someRole is the role needed to withdraw your own funds - you can set this to the member role if you’d like)

`/role setalias locutusrole: ECON_WITHDRAW_SELF discordrole: @someRole`

### To enable that role to withdraw:

| :books:  Whether members can use `/transfer resources` or !grant` to access their own funds (true/false) |
|-|

<details><summary><bold><kbd>/settings_bank_access member_can_withdraw</kbd><br></bold></summary><p>Whether members can use <code>/transfer resources</code> or !grant` to access their own funds (true/false)</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Set the resource withdrawal channel to the current channel... |
|-|

<details><summary><bold><kbd>/settings_bank_access addresourcechannel</kbd><br></bold></summary><p>Set the resource withdrawal channel to the current channel<br />Do not specify an alliance to set the default withdraw channel</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[alliance]</code> - <a href="arguments#dballiance">DBAlliance</a><br />An alliance name id or url</p>

---

</details>

### Allow members to offshore

| :books:  Whether members can use `/offshore send` (true/false) |
|-|

<details><summary><bold><kbd>/settings_bank_offshore member_can_offshore</kbd><br></bold></summary><p>Whether members can use <code>/offshore send</code> (true/false)</p><p><strong>Arguments:</strong></p><p><code>&lt;value&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Send the funds in the alliance bank to an alliance added to the `offshore` coalition in the bot... |
|-|

<details><summary><bold><kbd>/transfer offshore</kbd><br></bold></summary><p>Send the funds in the alliance bank to an alliance added to the <code>offshore</code> coalition in the bot<br />Optionally specify warchest and offshoring account</p><p><strong>Arguments:</strong></p><p><strong>Account Settings:</strong></p><blockquote><p><code>[to]</code> - <a href="arguments#dballiance">DBAlliance</a><br />Specify an alternative Offshore alliance to send funds in-game to<br />Defaults to the currently set offshore coalition<br />(An alliance name id or url)<br /><code>[account]</code> - <a href="arguments#nationorallianceorguild">NationOrAllianceOrGuild</a><br />Specify an alternative account to offshore with<br />Defaults to the sender alliance<br />(A nation or alliance name, url or id, or a guild id)<br /><strong>Resource Amounts:</strong><br /><code>[keepAmount]</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />The amount of resources to keep in the bank<br />Defaults to the <code>OFFSHORE_KEEP_AMOUNT</code> setting, else nothing<br />(A comma separated list of resources and their amounts)<br /><code>[sendAmount]</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />Specify specific resource amounts to offshore<br />Defaults to all resources<br />The send amount is auto capped by the resources available and <code>keepAmount</code><br />(A comma separated list of resources and their amounts)</p></blockquote>

---

</details>

### Optional Settings:

| :books:  Whether members can withdraw during wartime (true/false) |
|-|

<details><summary><bold><kbd>/settings_bank_access member_can_withdraw_wartime</kbd><br></bold></summary><p>Whether members can withdraw during wartime (true/false)</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Whether nations which are a member of the alliance in-game but lack the discord roles can access member withdrawals (if enabled) |
|-|

<details><summary><bold><kbd>/settings_bank_access non_aa_members_can_bank</kbd><br></bold></summary><p>Whether nations which are a member of the alliance in-game but lack the discord roles can access member withdrawals (if enabled)</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

- last one, if their withdrawal limit ignores their grants when calculating total deposits


| :books:  Whether members's withdraw limit ignores their expiring/decaying grants (true/false) |
|-|

<details><summary><bold><kbd>/settings_bank_access withdraw_ignores_expire</kbd><br></bold></summary><p>Whether members's withdraw limit ignores their expiring/decaying grants (true/false)</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

### Enable member grant requests

| :books:  The #channel for users to request grants in. No additional functionality is added, you can setup a ticket bot or an embed there |
|-|

<details><summary><bold><kbd>/settings_bank_grants grant_request_channel</kbd><br></bold></summary><p>The #channel for users to request grants in. No additional functionality is added, you can setup a ticket bot or an embed there</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

The role that gets pinged for grant requests (they must still have econ to approve them)

`/role setalias locutusrole: ECON_GRANT_ALERTS discordrole: @someRole`

**To configure the bank notes and tax account applied to approved grant requests:**

| :books:  A #decay duration to apply to grant requests approved via the grant request channel |
|-|

<details><summary><bold><kbd>/settings_bank_grants grant_request_decay</kbd><br></bold></summary><p>A #decay duration to apply to grant requests approved via the grant request channel</p><p><strong>Arguments:</strong></p><p><code>&lt;expire&gt;</code> - <a href="arguments#longtimediff">long[Timediff]</a><br />A time difference or unix timestamp which will resolve as a difference relative to the current date</p>

---

</details>

| :books:  An #expire duration to apply to grant requests approved via the grant request channel |
|-|

<details><summary><bold><kbd>/settings_bank_grants grant_request_expire</kbd><br></bold></summary><p>An #expire duration to apply to grant requests approved via the grant request channel</p><p><strong>Arguments:</strong></p><p><code>&lt;expire&gt;</code> - <a href="arguments#longtimediff">long[Timediff]</a><br />A time difference or unix timestamp which will resolve as a difference relative to the current date</p>

---

</details>

| :books:  The default note to apply to approved grant requests, such as `#ignore` |
|-|

<details><summary><bold><kbd>/settings_bank_grants grant_request_note</kbd><br></bold></summary><p>The default note to apply to approved grant requests, such as <code>#ignore</code></p><p><strong>Arguments:</strong></p><p><code>&lt;bank_note&gt;</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a></p>

---

</details>

| :books:  Use the tax account of the nation requesting a grant for grants requested via the grant request channel |
|-|

<details><summary><bold><kbd>/settings_bank_grants grant_request_tax_account</kbd><br></bold></summary><p>Use the tax account of the nation requesting a grant for grants requested via the grant request channel</p><p><strong>Arguments:</strong></p><p><code>&lt;value&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

[Locutus/Wiki/Deposits#transfer-notes](../wiki/Deposits#transfer-notes)

# Transfer commands

| :books:  Withdraw from the alliance bank (nation balance) |
|-|

<details><summary><bold><kbd>/transfer self</kbd><br></bold></summary><p>Withdraw from the alliance bank (nation balance)</p><p><strong>Arguments:</strong></p><p><strong>Amount Options:</strong></p><blockquote><p><code>&lt;amount&gt;</code> - <a href="arguments#mapresourcetypedoublenationdepositlimit">Map&lt;ResourceType,Double&gt;[NationDepositLimit]</a><br />Amount to send<br />(A comma separated list of resources and their amounts, which will be restricted by an nations's account balance)<br /><code>[-m only_send_missing]</code> - <a href="arguments#boolean">boolean</a><br />Only send funds the receiver is lacking from the amount<br /><strong>Optional: Bank Note:</strong><br /><code>[bank_note=#deposit]</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />Transfer note<br />(A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br /><code>[-e expire]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer ignored from nation holdings after a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-d decay]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer decrease linearly from balances over a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-c deduct_as_cash]</code> - <a href="arguments#boolean">boolean</a><br />Transfer valued at cash equivalent in nation balance<br /><strong>Specify Offshore/Bank:</strong><br /><code>[-a ingame_bank]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The in-game alliance bank to send from<br />Defaults to the offshore set<br />(An alliance name id or url)<br /><code>[-o offshore_account]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The account with the offshore to use<br />The alliance must be registered to this guild<br />Defaults to all the alliances of this guild<br />(An alliance name id or url)<br /><strong>Optional: Nation Account:</strong><br /><code>[-n nation_account]</code> - <a href="arguments#dbnation">DBNation</a><br />The guild's nation account to use<br />Defaults to your nation<br />(nation id, name or url)<br /><code>[-em escrow_mode]</code> - <a href="arguments#escrowmode">EscrowMode</a><br />How to handle the transfer if the receiver is blockaded<br />Defaults to never escrow<br />(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br /><strong>Optional: Tax Bracket Account (pick either or none):</strong><br /><code>[-t tax_account]</code> - <a href="arguments#taxbracket">TaxBracket</a><br />The guild's tax account to deduct from<br />Defaults to None<br />(A tax id or url)<br /><code>[-ta use_receiver_tax_account]</code> - <a href="arguments#boolean">boolean</a><br />OR deduct from the receiver's tax bracket account<br />Defaults to false<br /><code>[-b bypass_checks]</code> - <a href="arguments#boolean">boolean</a><br />Skip checking receiver activity, blockade, VM etc.</p></blockquote><p><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Transfer the resources specified to a desired nation or alliance |
|-|

<details><summary><bold><kbd>/transfer resources</kbd><br></bold></summary><p>Transfer the resources specified to a desired nation or alliance</p><p><strong>Arguments:</strong></p><p><strong>Transfer Details:</strong></p><blockquote><p><code>&lt;receiver&gt;</code> - <a href="arguments#nationoralliance">NationOrAlliance</a><br />The nation or alliance to receive the transfer<br />(A nation or alliance name, url or id. Prefix with <code>AA:</code> or <code>nation:</code> to avoid ambiguity if there exists both by the same name or id)<br /><code>&lt;transfer&gt;</code> - <a href="arguments#mapresourcetypedoublealliancedepositlimit">Map&lt;ResourceType,Double&gt;[AllianceDepositLimit]</a><br />The resources to transfer<br />(A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance)<br /><code>&lt;bank_note&gt;</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />The note to categorize the transfer<br />(A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br /><strong>Account Options:</strong><br /><code>[-n nation_account]</code> - <a href="arguments#dbnation">DBNation</a><br />The nation account to deduct from<br />(nation id, name or url)<br /><code>[-a ingame_bank]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The alliance bank to send from<br />Defaults to the offshore<br />(An alliance name id or url)<br /><code>[-o offshore_account]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The alliance account to deduct from<br />Alliance must be registered to this guild<br />Defaults to all the alliances of this guild<br />(An alliance name id or url)<br /><code>[-t tax_account]</code> - <a href="arguments#taxbracket">TaxBracket</a><br />The tax account to deduct from<br />(A tax id or url)<br /><code>[-ta use_receiver_tax_account]</code> - <a href="arguments#boolean">boolean</a><br />Deduct from the receiver's tax bracket account<br /><strong>Transfer Note/Behavior:</strong><br /><code>[-m onlyMissingFunds]</code> - <a href="arguments#boolean">boolean</a><br />Only send funds the receiver is lacking from the amount<br /><code>[-e expire]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer ignored from nation holdings after a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-d decay]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer decrease linearly to zero for balances over a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-c deduct_as_cash]</code> - <a href="arguments#boolean">boolean</a><br />Transfer valued at cash equivalent in nation holdings<br /><code>[-em escrow_mode]</code> - <a href="arguments#escrowmode">EscrowMode</a><br />The mode for escrowing funds (e.g. if the receiver is blockaded)<br />Defaults to never<br />(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)</p></blockquote><p><code>[-b bypass_checks]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-p ping_when_sent]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-cmd calling_command]</code> - <a href="arguments#jsonobject">JSONObject</a></p>

---

</details>

| :books:  Send multiple transfers to nations/alliances according to a sheet... |
|-|

<details><summary><bold><kbd>/transfer bulk</kbd><br></bold></summary><p>Send multiple transfers to nations/alliances according to a sheet<br />The transfer sheet columns must be <code>nations</code> (which has the nations or alliance name/id/url)<br />and then there must be a column named for each resource type you wish to transfer<br />OR use a column called <code>resources</code> which has a resource list (e.g. a json object of the resources)</p><p><strong>Arguments:</strong></p><p><strong>Transfer Details:</strong></p><blockquote><p><code>[-s sheet]</code> - <a href="arguments#transfersheet">TransferSheet</a><br />The transfer sheet to use<br />Expects a <code>nation</code> or <code>leader</code> column and either columns for each resource name or <code>resources</code><br />(A google spreadsheet id or url. Must have a <code>nation</code> or <code>leader</code> column as well as the names of each resource)<br /><code>[-bn bank_note]</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />The deposit type to use for the transfer<br />Defaults to <code>#deposit</code><br />(A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br /><strong>Account Options:</strong><br /><code>[-n nation_account]</code> - <a href="arguments#dbnation">DBNation</a><br />The nation account to deduct from<br />(nation id, name or url)<br /><code>[-a ingame_bank]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The alliance bank to send from<br />Defaults to the offshore<br />(An alliance name id or url)<br /><code>[-o offshore_account]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The alliance account to deduct from<br />Alliance must be registered to this guild<br />Defaults to all the alliances of this guild<br />(An alliance name id or url)<br /><code>[-t tax_account]</code> - <a href="arguments#taxbracket">TaxBracket</a><br />The tax account to deduct from<br />(A tax id or url)<br /><code>[-ta use_receiver_tax_account]</code> - <a href="arguments#boolean">boolean</a><br />Deduct from the receiver's tax bracket account<br /><strong>Transfer Note/Behavior:</strong><br /><code>[-e expire]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer ignored from nation holdings after a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-d decay]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer decrease linearly over a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-m deduct_as_cash]</code> - <a href="arguments#boolean">boolean</a><br />Transfer valued at cash equivalent in nation holdings<br /><code>[-em escrow_mode]</code> - <a href="arguments#escrowmode">EscrowMode</a><br />The mode for escrowing funds (e.g. if the receiver is blockaded)<br />Defaults to never<br />(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)</p></blockquote><p><code>[-b bypass_checks]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-k key]</code> - <a href="arguments#uuid">UUID</a><br />Universally Unique IDentifier</p>

---

</details>

| :books:  Disburse raw resources needed to operate cities |
|-|

<details><summary><bold><kbd>/transfer raws</kbd><br></bold></summary><p>Disburse raw resources needed to operate cities</p><p><strong>Arguments:</strong></p><p><code>&lt;nationList&gt;</code> - <a href="arguments#nationlist">NationList</a><br />The nations to send to<br />(A comma separated list of nations, alliances and filters)<br /><strong>Amount Options:</strong></p><blockquote><p><code>&lt;days&gt;</code> - <a href="arguments#double">double</a><br />Days of operation to send<br />(A decimal number)<br /><code>[-dc no_daily_cash]</code> - <a href="arguments#boolean">boolean</a><br />Do not send money below the daily login bonus<br /><code>[-c no_cash]</code> - <a href="arguments#boolean">boolean</a><br />Do not send ANY money<br /><strong>Optional: Bank Note:</strong><br /><code>[bank_note=#tax]</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />Transfer note<br />Use <code>#IGNORE</code> to not deduct from deposits<br />(A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br /><code>[-e expire]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer ignored from nation holdings after a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-d decay]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer decrease linearly from balances over a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-m deduct_as_cash]</code> - <a href="arguments#boolean">boolean</a><br />Have the transfer valued as cash in nation holdings<br /><strong>Optional: Nation Account:</strong><br /><code>[-n nation_account]</code> - <a href="arguments#dbnation">DBNation</a><br />The guild's nation account to deduct from<br />Defaults to None if bulk disburse, else the receivers account<br />(nation id, name or url)<br /><code>[-em escrow_mode]</code> - <a href="arguments#escrowmode">EscrowMode</a><br />How to handle the transfer if the receiver is blockaded<br />Defaults to never escrow<br />(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br /><strong>Optional: Specify Offshore/Bank:</strong><br /><code>[-a ingame_bank]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The in-game alliance bank to send from<br />Defaults to the offshore set<br />(An alliance name id or url)<br /><code>[-o offshore_account]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The account with the offshore to use<br />The alliance must be registered to this guild<br />Defaults to all the alliances of this guild<br />(An alliance name id or url)<br /><strong>Optional: Tax Bracket Account (pick either or none):</strong><br /><code>[-t tax_account]</code> - <a href="arguments#taxbracket">TaxBracket</a><br />The tax account to deduct from<br />(A tax id or url)<br /><code>[-ta use_receiver_tax_account]</code> - <a href="arguments#boolean">boolean</a><br />Deduct from the receiver's tax bracket account<br /><code>[-b bypass_checks]</code> - <a href="arguments#boolean">boolean</a><br />Skip checking receiver activity, blockade, VM etc.</p></blockquote><p><code>[-p ping_when_sent]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-pr ping_role]</code> - <a href="arguments#roles">Roles</a><br />A discord role name, mention or id<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Transfer the missing resource amounts per city to a list of nations |
|-|

<details><summary><bold><kbd>/transfer warchest</kbd><br></bold></summary><p>Transfer the missing resource amounts per city to a list of nations</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#nationlist">NationList</a><br />A comma separated list of nations, alliances and filters<br /><strong>Resource Details:</strong></p><blockquote><p><code>&lt;resourcesPerCity&gt;</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />The resources each nation needs for each city<br />Only resources they are missing is sent<br />(A comma separated list of resources and their amounts)<br /><code>[bank_note]</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />The transfer note to use<br />Defaults to <code>#WARCHEST</code><br />(A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a>)<br /><strong>Transfer Options:</strong><br /><code>[-s skipStockpile]</code> - <a href="arguments#boolean">boolean</a><br />Do not check nation stockpile<br />Sends the full amount of resources to each nation<br /><strong>Source Accounts:</strong><br /><code>[-n nation_account]</code> - <a href="arguments#dbnation">DBNation</a><br />The nation account to deduct from<br />(nation id, name or url)<br /><code>[-a ingame_bank]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The alliance bank to send from<br />Defaults to the offshore<br />(An alliance name id or url)<br /><code>[-o offshore_account]</code> - <a href="arguments#dballiance">DBAlliance</a><br />The alliance account to deduct from<br />Alliance must be registered to this guild<br />Defaults to all the alliances of this guild<br />(An alliance name id or url)<br /><code>[-t tax_account]</code> - <a href="arguments#taxbracket">TaxBracket</a><br />The tax account to deduct from<br />(A tax id or url)<br /><code>[-ta use_receiver_tax_account]</code> - <a href="arguments#boolean">boolean</a><br />Deduct from the receiver's tax bracket account<br /><strong>Transfer Options:</strong><br /><code>[-e expire]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer ignored from nation holdings after a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-d decay]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />Have the transfer decay linearly in balances over a timeframe<br />(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br /><code>[-m deduct_as_cash]</code> - <a href="arguments#boolean">boolean</a><br />Have the transfer valued as cash in nation holdings<br /><code>[-em escrow_mode]</code> - <a href="arguments#escrowmode">EscrowMode</a><br />The mode for escrowing funds (e.g. if the receiver is blockaded)<br />Defaults to never<br />(The mode for escrowing funds for a transfer, such as when a receiver is blockaded)<br /><strong>Miscellaneous:</strong><br /><code>[-p ping_when_sent]</code> - <a href="arguments#boolean">boolean</a><br />Ping the user when the transfer is sent<br /><code>[-b bypass_checks]</code> - <a href="arguments#boolean">boolean</a><br />Bypass validation checks<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a><br />Force the transfer even if conditions are not met</p></blockquote>

---

</details>

# Transfer limits

Set how much a banker can withdraw by default each interval (default 1 day)

| :books:  The daily withdraw limit (from the offshore) of non admins |
|-|

<details><summary><bold><kbd>/settings_bank_access banker_withdraw_limit</kbd><br></bold></summary><p>The daily withdraw limit (from the offshore) of non admins</p><p><strong>Arguments:</strong></p><p><code>&lt;amount&gt;</code> - <a href="arguments#long">long</a><br />A whole number</p>

---

</details>

Override the default and set how much a nation can withdraw each interval

| :books:  Set the withdrawal limit (per interval) of a banker |
|-|

<details><summary><bold><kbd>/bank limits settransferlimit</kbd><br></bold></summary><p>Set the withdrawal limit (per interval) of a banker</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters<br /><code>&lt;limit&gt;</code> - <a href="arguments#double">double</a><br />A decimal number</p>

---

</details>

Note: It is recommended to set the global `BANKER_WITHDRAW_LIMIT` to a low value so that users who have no individual limit set do not have unwarranted access to funds
Set the interval the limit applies to (e.g. 1h)

| :books:  The time period the withdraw limit applies to (defaults to 1 day) |
|-|

<details><summary><bold><kbd>/settings_bank_access banker_withdraw_limit_interval</kbd><br></bold></summary><p>The time period the withdraw limit applies to (defaults to 1 day)</p><p><strong>Arguments:</strong></p><p><code>&lt;timediff&gt;</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />A time difference or unix timestamp which will resolve as a difference relative to the current date</p>

---

</details>

# Route Withdrawals via Alliance Bank

| :books:  If true, all transfers from the offshore will send via the alliance bank |
|-|

<details><summary><bold><kbd>/settings_bank_offshore route_alliance_bank</kbd><br></bold></summary><p>If true, all transfers from the offshore will send via the alliance bank</p><p><strong>Arguments:</strong></p><p><code>&lt;value&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Offshore browser addon

Userscript browser addon to more easily select / offshore the funds that you need.

1\. Install TamperMonkey/GreaseMonkey add-in into your browser <https://www.tampermonkey.net/>

2\. Click on the addon in your toolbar and select "Create new script"

![](https://github.com/xdnw/locutus/blob/master/src/main/resources/img/create_script.png?raw=true)

More info: <https://hibbard.eu/tampermonkey-tutorial/>

3\. Copy the script from <https://gist.github.com/xdnw/59dfa64f2b7c22340647485d384a992b>

and paste it in the Tampermonkey website and click File and Save.

How to use the extension

1.  Click the "Set Warchest" button to set the alliance warchest (i.e. funds that you don't want to offshore)

![](https://github.com/xdnw/locutus/blob/master/src/main/resources/img/aawarchest.png?raw=true)

1.  Enter the alliance to offshore to (and change Nation to Alliance)

2.  Click the select all button

3.  Click withdraw

![](https://github.com/xdnw/locutus/blob/master/src/main/resources/img/selectall.png?raw=true)