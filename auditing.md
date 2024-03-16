- Generate and send out audit reports
- Create sheets of nation info you can review
- Bans, multis, player reports
- Timers and slots
- And more!

# Auditing MMR

| :books:  Set the required MMR based on nation criteria... |
|-|

<details><summary><bold><kbd>/settings_audit required_mmr</kbd><br></bold></summary><p>Set the required MMR based on nation criteria<br>See: <br>Accepts a list of filters to the required MMR.<br>In the form:<br><code><br>#cities&lt;10:505X<br>#cities&gt;=10:0250<br></code><br>Use <code>*</code> as the filter to match all nations.</p><p><strong>Arguments:</strong></p><p><code>&lt;mmrMap&gt;</code> - [Map](arguments#mapnationfilter-mmrmatcher)</p><blockquote>A map of nation filters to MMR<br>Use X for any military building<br>All nation filters are supported (e.g. roles)<br>Priority is first to last (so put defaults at the bottom)<br></blockquote>

---

</details>

| :books:  Set the required MMR based on nation criteria... |
|-|

<details><summary><bold><kbd>/settings_audit addrequiredmmr</kbd><br></bold></summary><p>Set the required MMR based on nation criteria<br>See: <br>Accepts a list of filters to the required MMR.<br>In the form:<br><code><br>#cities&lt;10:505X<br>#cities&gt;=10:0250<br></code><br>Use <code>*</code> as the filter to match all nations.</p><p><strong>Arguments:</strong></p><p><code>&lt;filter&gt;</code> - [NationFilter](arguments#nationfilter)</p><blockquote>A comma separated list of filters (can include nations and alliances)<br></blockquote><p><code>&lt;mmr&gt;</code> - [MMRMatcher](arguments#mmrmatcher)</p><blockquote>An string matching for a nation&apos;s military buildings (MMR)<br>In the form `505X` where `X` is any military building<br></blockquote>

---

</details>

| :books:  Generate a sheet of alliance/nation/city military unit and building counts (MMR) |
|-|

<details><summary><bold><kbd>/sheets_milcom mmrsheet</kbd><br></bold></summary><p>Generate a sheet of alliance/nation/city military unit and building counts (MMR)</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [NationList](arguments#nationlist)</p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[-s sheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[-f forceUpdate]</code> - [boolean](arguments#boolean)</p><p><code>[-c showCities]</code> - [boolean](arguments#boolean)</p><blockquote>List the military building count of each city instead of each nation<br></blockquote><p><code>[-t snapshotTime]</code> - [Long[Timestamp]](arguments#longtimestamp)</p><blockquote>A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br></blockquote>

---

</details>

# Auditing Warchest

| :books:  Amount of warchest to recommend per city in form `{steel=1234,aluminum=5678,gasoline=69,munitions=420}` |
|-|

<details><summary><bold><kbd>/settings_audit warchest_per_city</kbd><br></bold></summary><p>Amount of warchest to recommend per city in form <code>{steel=1234,aluminum=5678,gasoline=69,munitions=420}</code></p><p><strong>Arguments:</strong></p><p><code>&lt;amount&gt;</code> - [Map](arguments#mapresourcetype-double)</p><blockquote>A comma separated list of resources and their amounts<br></blockquote>

---

</details>

| :books:  Get a sheet of members and their saved up warchest (can include deposits and potential revenue) |
|-|

<details><summary><bold><kbd>/sheets_econ warchestsheet</kbd><br></bold></summary><p>Get a sheet of members and their saved up warchest (can include deposits and potential revenue)</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [Set](arguments#setdbnation)</p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[-c perCityWarchest]</code> - [Map](arguments#mapresourcetype-double)</p><blockquote>The required warchest per city. Else uses the guild default<br>(A comma separated list of resources and their amounts)<br></blockquote><p><code>[-g includeGrants]</code> - [boolean](arguments#boolean)</p><blockquote>Count current grants against warchest totals<br></blockquote><p><code>[-n doNotNormalizeDeposits]</code> - [boolean](arguments#boolean)</p><blockquote>If negative deposits are NOT normalized (to ignore negatives)<br></blockquote><p><code>[-d ignoreDeposits]</code> - [boolean](arguments#boolean)</p><blockquote>If deposits are NOT included in warchest totals<br></blockquote><p><code>[-e ignoreStockpileInExcess]</code> - [boolean](arguments#boolean)</p><blockquote>Do not count resources above the required amount toward total warchest value<br></blockquote><p><code>[-r includeRevenueDays]</code> - [Integer](arguments#integer)</p><blockquote>Include days of potential revenue toward warchest resources<br>(A whole number)<br></blockquote><p><code>[-f forceUpdate]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Join Leave Alerts

| :books:  The channel to receive alerts when a member leaves |
|-|

<details><summary><bold><kbd>/settings_audit member_leave_alert_channel</kbd><br></bold></summary><p>The channel to receive alerts when a member leaves</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - [MessageChannel](arguments#messagechannel)</p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

# Automatic Attack Audits

Set an opt out role on discord

`/role setalias locutusrole: AUDIT_ALERT_OPT_OUT discordrole: @audit_opt_out`

| :books:  The #channel to ping members about audits |
|-|

<details><summary><bold><kbd>/settings_audit member_audit_alerts</kbd><br></bold></summary><p>The #channel to ping members about audits</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - [MessageChannel](arguments#messagechannel)</p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

| :books:  Opt out of audit alerts |
|-|

<details><summary><bold><kbd>/alerts audit optout</kbd><br></bold></summary><p>Opt out of audit alerts</p><p><code>This command has no arguments</code></p>

---

</details>

# Create or send audit reports

Run audits on a nation, multiple nations, and optionally mail results

| :books:  Generate an audit report of a list of nations |
|-|

<details><summary><bold><kbd>/audit run</kbd><br></bold></summary><p>Generate an audit report of a list of nations</p><p><strong>Arguments:</strong></p><p><code>&lt;nationList&gt;</code> - [NationList](arguments#nationlist)</p><blockquote>Nations to audit<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[audits]</code> - [Set](arguments#setaudittype)</p><blockquote>Only perform these audits (default: all)<br>(A comma separated list of audit types)<br></blockquote><p><code>[-u pingUser]</code> - [boolean](arguments#boolean)</p><blockquote>Ping the user on discord with their audit<br></blockquote><p><code>[-m mailResults]</code> - [boolean](arguments#boolean)</p><blockquote>Mail the audit to each nation in-game<br></blockquote><p><code>[-c postInInterviewChannels]</code> - [boolean](arguments#boolean)</p><blockquote>Post the audit in the interview channels (if exists)<br></blockquote><p><code>[-s skipUpdate]</code> - [boolean](arguments#boolean)</p><blockquote>Skip updating nation info from the game<br></blockquote>

---

</details>

| :books:  A comma separated list of audit types to ignore:... |
|-|

<details><summary><bold><kbd>/settings_audit disabled_member_audits</kbd><br></bold></summary><p>A comma separated list of audit types to ignore:<br>{ GRAY,HIGH_INFRA,UNPROFITABLE_FARMS,UNEVEN_INFRA,WIND_POWER,WAR_TYPE_NOT_RAID,WAR_POLICY,INACTIVE }</p><p><strong>Arguments:</strong></p><p><code>&lt;audits&gt;</code> - [Set](arguments#setautoaudittype)</p><blockquote>A comma separated list of auto audit types<br></blockquote>

---

</details>

| :books:  The channel to receive alerts when a member buys infra |
|-|

<details><summary><bold><kbd>/settings_audit member_rebuy_infra_alert</kbd><br></bold></summary><p>The channel to receive alerts when a member buys infra</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - [MessageChannel](arguments#messagechannel)</p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

## Audit sheet

| :books:  Run audits on member nations and generate a google sheet of the results |
|-|

<details><summary><bold><kbd>/audit sheet</kbd><br></bold></summary><p>Run audits on member nations and generate a google sheet of the results</p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - [Set](arguments#setdbnation)</p><blockquote>The nations to audit<br>Must be in your alliance<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[-i includeAudits]</code> - [Set](arguments#setaudittype)</p><blockquote>The audits to include in the sheet<br>Defaults to all audits<br>(A comma separated list of audit types)<br></blockquote><p><code>[-e excludeAudits]</code> - [Set](arguments#setaudittype)</p><blockquote>The audits to exclude from the sheet<br>Defaults to none<br>(A comma separated list of audit types)<br></blockquote><p><code>[-u forceUpdate]</code> - [boolean](arguments#boolean)</p><blockquote>Update nation information before running the audit<br>Otherwise the audit will be run on the last fetched info<br></blockquote><p><code>[-v verbose]</code> - [boolean](arguments#boolean)</p><blockquote>Include full descriptions in the audit sheet results<br>Otherwise only raw data will be included<br></blockquote><p><code>[-s sheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote>

---

</details>

# New applicant auditing

| :books:  Show an analysis of a nation's risk factors including: Reports, loans, discord & game bans, money trades and proximity with blacklisted nations, multi info, user account age, inactivity predictors |
|-|

<details><summary><bold><kbd>/report analyze</kbd><br></bold></summary><p>Show an analysis of a nation&apos;s risk factors including: Reports, loans, discord &amp; game bans, money trades and proximity with blacklisted nations, multi info, user account age, inactivity predictors</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - [DBNation](arguments#dbnation)</p><blockquote>nation id, name or url<br></blockquote>

---

</details>

| :books:  List the alliance rank changes of a nation or alliance members |
|-|

<details><summary><bold><kbd>/nation departures</kbd><br></bold></summary><p>List the alliance rank changes of a nation or alliance members</p><p><strong>Arguments:</strong></p><p><code>&lt;nationOrAlliance&gt;</code> - [NationOrAlliance](arguments#nationoralliance)</p><blockquote>A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id<br></blockquote><p><code>[time]</code> - [Long[Timestamp]](arguments#longtimestamp)</p><blockquote>Date to start from<br>(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)<br></blockquote><p><code>[filter]</code> - [NationList](arguments#nationlist)</p><blockquote>Only include these nations<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[-a ignoreInactives]</code> - [boolean](arguments#boolean)</p><blockquote>Ignore inactive nations (7 days)<br></blockquote><p><code>[-v ignoreVM]</code> - [boolean](arguments#boolean)</p><blockquote>Ignore nations in vacation mode<br></blockquote><p><code>[-m ignoreMembers]</code> - [boolean](arguments#boolean)</p><blockquote>Ignore nations currently a member of an alliance<br></blockquote><p><code>[-i listIds]</code> - [boolean](arguments#boolean)</p><blockquote>Attach a list of all nation ids found<br></blockquote>

---

</details>

| :books:  View the list of bans for a nation id |
|-|

<details><summary><bold><kbd>/nation list bans</kbd><br></bold></summary><p>View the list of bans for a nation id</p><p><strong>Arguments:</strong></p><p><code>&lt;nationId&gt;</code> - [int](arguments#int)</p><blockquote>A whole number<br></blockquote>

---

</details>

| :books:  Check if a nation shares networks with others... |
|-|

<details><summary><bold><kbd>/nation list multi</kbd><br></bold></summary><p>Check if a nation shares networks with others<br>Notes:<br>- Sharing networks does not mean they are the same person (mobile networks, schools, public wifi, vpns, dynamic ips<br>- A network not shared &apos;concurrently&apos; or within a short timeframe may be a false positive<br>- Having many networks, but only a few shared may be a sign of a VPN being used (there are legitimate reasons for using a VPN)<br>- It is against game rules to use evidence to threaten or coerce others<br>See: <a href="https://politicsandwar.com/rules/">https://politicsandwar.com/rules/</a></p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - [DBNation](arguments#dbnation)</p><blockquote>nation id, name or url<br></blockquote>

---

</details>

# Econ related auditing

| :books:  Get a sheet of members and their revenue (compared to optimal city builds) |
|-|

<details><summary><bold><kbd>/sheets_econ revenuesheet</kbd><br></bold></summary><p>Get a sheet of members and their revenue (compared to optimal city builds)</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [NationList](arguments#nationlist)</p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[-s sheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[-t snapshotTime]</code> - [Long[Timestamp]](arguments#longtimestamp)</p><blockquote>A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br></blockquote>

---

</details>

| :books:  List all nations in the alliance and their in-game resource stockpile |
|-|

<details><summary><bold><kbd>/sheets_econ stockpilesheet</kbd><br></bold></summary><p>List all nations in the alliance and their in-game resource stockpile</p><p><strong>Arguments:</strong></p><p><code>[nationFilter]</code> - [NationList](arguments#nationlist)</p><blockquote>Only include stockpiles from these nations<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[-n normalize]</code> - [boolean](arguments#boolean)</p><blockquote>Divide stockpiles by city count<br></blockquote><p><code>[-e onlyShowExcess]</code> - [boolean](arguments#boolean)</p><blockquote>Only show the resources well above warchest and city operation requirements<br></blockquote><p><code>[-f forceUpdate]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Sheet of projects each nation has |
|-|

<details><summary><bold><kbd>/sheets_econ projectsheet</kbd><br></bold></summary><p>Sheet of projects each nation has</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [NationList](arguments#nationlist)</p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[-s sheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[-t snapshotTime]</code> - [Long[Timestamp]](arguments#longtimestamp)</p><blockquote>A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br></blockquote>

---

</details>

| :books:  Check how many projects slots a nation has |
|-|

<details><summary><bold><kbd>/project slots</kbd><br></bold></summary><p>Check how many projects slots a nation has</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - [DBNation](arguments#dbnation)</p><blockquote>nation id, name or url<br></blockquote>

---

</details>

| :books:  Check how many turns are left in the city/project timer |
|-|

<details><summary><bold><kbd>/nation turntimer</kbd><br></bold></summary><p>Check how many turns are left in the city/project timer</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - [DBNation](arguments#dbnation)</p><blockquote>nation id, name or url<br></blockquote>

---

</details>

| :books:  Print the current city builds being used by a nation |
|-|

<details><summary><bold><kbd>/build get</kbd><br></bold></summary><p>Print the current city builds being used by a nation</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - [DBNation](arguments#dbnation)</p><blockquote>nation id, name or url<br></blockquote>

---

</details>

| :books:  Generate a sheet of member tax brackets and internal tax rates... |
|-|

<details><summary><bold><kbd>/sheets_econ taxbracketsheet</kbd><br></bold></summary><p>Generate a sheet of member tax brackets and internal tax rates<br><code>note: internal tax rate is the TAX_BASE and determines what % of their taxes is excluded from deposits</code></p><p><strong>Arguments:</strong></p><p><code>[-f force]</code> - [boolean](arguments#boolean)</p><p><code>[-a includeApplicants]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Generate an optimal build json for a city |
|-|

<details><summary><bold><kbd>/city optimalbuild</kbd><br></bold></summary><p>Generate an optimal build json for a city</p><p><strong>Arguments:</strong></p><p><code>&lt;build&gt;</code> - [CityBuild](arguments#citybuild)</p><blockquote>A city url or build json to optimize<br>(City build json or url)<br></blockquote><p><code>[days]</code> - [Integer](arguments#integer)</p><blockquote>Set the days the build is expected to last before replacement (or destruction)<br>(A whole number)<br></blockquote><p><code>[-x buildMMR]</code> - [String](arguments#string)</p><blockquote>Set the MMR (military building counts) of the city to optimize<br>(A single line of text)<br></blockquote><p><code>[-a age]</code> - [Integer](arguments#integer)</p><blockquote>Set the age of the city to optimize<br>(A whole number)<br></blockquote><p><code>[-i infra]</code> - [Integer](arguments#integer)</p><blockquote>Set the infrastructure level of buildings in the city to optimize<br>(A whole number)<br></blockquote><p><code>[-b baseReducedInfra]</code> - [Integer](arguments#integer)</p><blockquote>Set the damaged infrastructure level of the city to optimize<br>(A whole number)<br></blockquote><p><code>[-l land]</code> - [Integer](arguments#integer)</p><blockquote>Set the land level of the city to optimize<br>(A whole number)<br></blockquote><p><code>[-d diseaseCap]</code> - [Double](arguments#double)</p><blockquote>Set the maximum disease allowed<br>(A decimal number)<br></blockquote><p><code>[-c crimeCap]</code> - [Double](arguments#double)</p><blockquote>Set the maximum crime allowed<br>(A decimal number)<br></blockquote><p><code>[-p minPopulation]</code> - [Double](arguments#double)</p><blockquote>Set the minimum population allowed<br>(A decimal number)<br></blockquote><p><code>[-r radiation]</code> - [Double](arguments#double)</p><blockquote>Set the radiation level<br>(A decimal number)<br></blockquote><p><code>[-t taxRate]</code> - [TaxRate](arguments#taxrate)</p><blockquote>Maximize untaxed revenue for a tax rate<br>(A tax rate in the form of `money/rss`)<br></blockquote><p><code>[-u useRawsForManu]</code> - [boolean](arguments#boolean)</p><blockquote>Require the city to produce all raw resources it uses for manufacturing<br></blockquote><p><code>[-w writePlaintext]</code> - [boolean](arguments#boolean)</p><blockquote>Return a result on discord in plain text<br></blockquote><p><code>[-n nationalProjects]</code> - [Set](arguments#setproject)</p><blockquote>Set the projects a city has access to<br>(A comma separated list of nation projects)<br></blockquote><p><code>[-m moneyPositive]</code> - [boolean](arguments#boolean)</p><blockquote>Require the city build to be cash positive<br></blockquote><p><code>[-g geographicContinent]</code> - [Continent](arguments#continent)</p><blockquote>Set the continent the city is in<br>(Continent name)<br></blockquote>

---

</details>

# Day change

| :books:  Generate a sheet of nations and their day change... |
|-|

<details><summary><bold><kbd>/sheets_ia daychange</kbd><br></bold></summary><p>Generate a sheet of nations and their day change<br>Nations not in an alliance registered to this guild can only show the public day change estimate based on unit purchases</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [NationList](arguments#nationlist)</p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[-s sheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote>

---

</details>

# Espionage

## Nations not buying spies

| :books:  Returns the audit excerpt and lists nations who have not bought spies |
|-|

<details><summary><bold><kbd>/audit hasnotboughtspies</kbd><br></bold></summary><p>Returns the audit excerpt and lists nations who have not bought spies</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [Set](arguments#setdbnation)</p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote>

---

</details>

## Nations not using spy ops

| :books:  Generate a sheet of guild member nations that have free espionage spy operations... |
|-|

<details><summary><bold><kbd>/spy sheet free_ops</kbd><br></bold></summary><p>Generate a sheet of guild member nations that have free espionage spy operations<br>Useful for finding who can participate in a spy blitz</p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - [NationList](arguments#nationlist)</p><blockquote>Nations to list in the sheet<br>Defaults to the guild alliance<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[addColumns]</code> - [List[TextArea]](arguments#liststringtextarea)</p><blockquote>A space separated list of columns to add to the sheet<br>Can include NationAttribute as placeholders in columns<br>All NationAttribute placeholders must be surrounded by {} e.g. {nation}<br>(Multiple words or text separated by spaces<br>Use quotes for multi-word arguments)<br></blockquote><p><code>[-r requireXFreeOps]</code> - [Integer](arguments#integer)</p><blockquote>Number of free espionage ops required<br>(A whole number)<br></blockquote><p><code>[-s requireSpies]</code> - [Integer](arguments#integer)</p><blockquote>Number of spies required<br>(A whole number)<br></blockquote><p><code>[-sheet sheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote>

---

</details>