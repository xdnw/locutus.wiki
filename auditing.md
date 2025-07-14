- Generate and send out audit reports
- Create sheets of nation info you can review
- Bans, multis, player reports
- Timers and slots
- And more!

# Auditing MMR

| :books:  Set the required MMR based on nation criteria... |
|-|

<details><summary><bold><kbd>/settings_audit required_mmr</kbd><br></bold></summary><p>Set the required MMR based on nation criteria<br />See: <a href="https://github.com/xdnw/locutus/wiki/nation_placeholders"><a href="https://github.com/xdnw/locutus/wiki/nation_placeholders">https://github.com/xdnw/locutus/wiki/nation_placeholders</a></a><br />Accepts a list of filters to the required MMR.<br />In the form:</p><pre>#cities<10:505X<br>#cities>=10:0250<br></pre><p>Use <code>*</code> as the filter to match all nations.</p><p><strong>Arguments:</strong></p><p><code>&lt;mmrMap&gt;</code> - <a href="arguments#mapnationfiltermmrmatcher">Map&lt;NationFilter,MMRMatcher&gt;</a><br />A map of nation filters to MMR<br />Use X for any military building<br />All nation filters are supported (e.g. roles)<br />Priority is first to last (so put defaults at the bottom)</p>

---

</details>

| :books:  Set the required MMR based on nation criteria... |
|-|

<details><summary><bold><kbd>/settings_audit addrequiredmmr</kbd><br></bold></summary><p>Set the required MMR based on nation criteria<br />See: <a href="https://github.com/xdnw/locutus/wiki/nation_placeholders"><a href="https://github.com/xdnw/locutus/wiki/nation_placeholders">https://github.com/xdnw/locutus/wiki/nation_placeholders</a></a><br />Accepts a list of filters to the required MMR.<br />In the form:</p><pre>#cities<10:505X<br>#cities>=10:0250<br></pre><p>Use <code>*</code> as the filter to match all nations.</p><p><strong>Arguments:</strong></p><p><code>&lt;filter&gt;</code> - <a href="arguments#nationfilter">NationFilter</a><br />A comma separated list of filters (can include nations and alliances)<br /><code>&lt;mmr&gt;</code> - <a href="arguments#mmrmatcher">MMRMatcher</a><br />An string matching for a nation's military buildings (MMR)<br />In the form <code>505X</code> where <code>X</code> is any military building</p>

---

</details>

| :books:  Generate a sheet of alliance/nation/city military unit and building counts (MMR) |
|-|

<details><summary><bold><kbd>/sheets_milcom mmrsheet</kbd><br></bold></summary><p>Generate a sheet of alliance/nation/city military unit and building counts (MMR)</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#nationlist">NationList</a><br />A comma separated list of nations, alliances and filters<br /><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-f forceUpdate]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-c showCities]</code> - <a href="arguments#boolean">boolean</a><br />List the military building count of each city instead of each nation<br /><code>[-t snapshotTime]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date</p>

---

</details>

# Auditing Warchest

| :books:  Amount of warchest to recommend per city in form `{steel=1234,aluminum=5678,gasoline=69,munitions=420}` |
|-|

<details><summary><bold><kbd>/settings_audit warchest_per_city</kbd><br></bold></summary><p>Amount of warchest to recommend per city in form <code>{steel=1234,aluminum=5678,gasoline=69,munitions=420}</code></p><p><strong>Arguments:</strong></p><p><code>&lt;amount&gt;</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />A comma separated list of resources and their amounts</p>

---

</details>

| :books:  Get a sheet of members and their saved up warchest (can include deposits and potential revenue) |
|-|

<details><summary><bold><kbd>/sheets_econ warchestsheet</kbd><br></bold></summary><p>Get a sheet of members and their saved up warchest (can include deposits and potential revenue)</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters<br /><code>[-c perCityWarchest]</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />The required warchest per city. Else uses the guild default<br />(A comma separated list of resources and their amounts)<br /><code>[-g includeGrants]</code> - <a href="arguments#boolean">boolean</a><br />Count current grants against warchest totals<br /><code>[-n doNotNormalizeDeposits]</code> - <a href="arguments#boolean">boolean</a><br />If negative deposits are NOT normalized (to ignore negatives)<br /><code>[-d ignoreDeposits]</code> - <a href="arguments#boolean">boolean</a><br />If deposits are NOT included in warchest totals<br /><code>[-e ignoreStockpileInExcess]</code> - <a href="arguments#boolean">boolean</a><br />Do not count resources above the required amount toward total warchest value<br /><code>[-r includeRevenueDays]</code> - <a href="arguments#integer">Integer</a><br />Include days of potential revenue toward warchest resources<br />(A whole number)<br /><code>[-f forceUpdate]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Join Leave Alerts

| :books:  The channel to receive alerts when a member leaves |
|-|

<details><summary><bold><kbd>/settings_audit member_leave_alert_channel</kbd><br></bold></summary><p>The channel to receive alerts when a member leaves</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

# Automatic Attack Audits

Set an opt out role on discord

`/role setalias locutusrole: AUDIT_ALERT_OPT_OUT discordrole: @audit_opt_out`

| :books:  The #channel to ping members about audits |
|-|

<details><summary><bold><kbd>/settings_audit member_audit_alerts</kbd><br></bold></summary><p>The #channel to ping members about audits</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

| :books:  Toggle your opt out of audit alerts |
|-|

<details><summary><bold><kbd>/alerts audit optout</kbd><br></bold></summary><p>Toggle your opt out of audit alerts</p><p><code>This command has no arguments</code></p>

---

</details>

# Create or send audit reports

## List of Audit Types

<details><summary>CLick to show</summary>

- [WARNING] CHECK_RANK: Not a member of the alliance in-game
- [DANGER] INACTIVE: Two or more days inactive
- [WARNING] FINISH_OBJECTIVES: Has one city in-game
- [WARNING] FIX_COLOR: Not on the alliance color or beige
- [WARNING] CHANGE_CONTINENT: Not in a continent that can build uranium (needed for self sufficient city power)
- [WARNING] FIX_WAR_POLICY: War policy must be either fortress if no wars, or pirate
- [WARNING] RAID: Must have at least 4 raids going, or no suitable nations in range
- [WARNING] UNUSED_MAP: Has 12 MAP in raids against inactives
- [WARNING] BARRACKS: Has <5 barracks and is either below city 10, or is fighting an active nation
- [WARNING] INCORRECT_MMR: Does not match the REQUIRED_MMR set by the guild
- [WARNING] BUY_SOLDIERS: Has barracks, but has not bought soldiers OR has not bought barracks and the alliance is at war
- [WARNING] BUY_HANGARS: Nation is c10 or higher, with >1.7k infra, at peace, and has <5 avg. hangars
- [WARNING] BUY_PLANES: Nation is c10 or higher, with >1.7k infra, at peace, and has not bought planes in its hangars
- [WARNING] BUY_SHIPS: Nation is at war with a pirate (weaker air and <4 ships), and has no ships
- [INFO] BEIGE_LOOT: Has not used the bot to find beige targets to raid
- [INFO] RAID_TURN_CHANGE: Has not declared a war at turn change
- [WARNING] BUY_SPIES: Nation is below spy cap and has not bought in 2 or more days
- [INFO] GATHER_INTEL: Nation has not used the `/spy find intel` command
- [INFO] SPY_COMMAND: Nation has not used the `/nation spies` command
- [INFO] LOOT_COMMAND: Nation has not used the `/nation loot` command
- [WARNING] DAILY_SPYOPS: Nation has not done a spy op in 3 days nor pinged the bot with a spy report (if no api tracking is available)
- [WARNING] DEPOSIT_RESOURCES: Nation has NEVER deposited resources into the alliance bank
- [INFO] CHECK_DEPOSITS: Nation has NEVER checked their balance using the command
- [INFO] WITHDRAW_DEPOSITS: Nation has never received funds from the alliance
- [DANGER] OBTAIN_RESOURCES: Missing resources for nation upkeep
- [WARNING] SAFEKEEP: Exceeds 3x alliance warchest, and 7d of nation upkeep
- [WARNING] OBTAIN_WARCHEST: C10+, Has >80% planes and has below the warchest requirements
- [INFO] BUY_CITY: Nation is c10+ or has raided $200M, is at peace, and has no city timer
- [INFO] BUY_PROJECT: Nation has no project timer and free project slots
- [WARNING] ACTIVITY_CENTER: Nation is above AC city cutoff OR nation has not purchased activity center and has free project slots and no timer
- [WARNING] BUY_INFRA: Nation has less than 1.2k infra worth of buildings in their cities (bot does not recommend rebuilding damaged infra)
- [WARNING] BUY_LAND: Nation has below 800 land, or >33% less land than infra in their cities and less than 2k land
- [DANGER] UNPOWERED: Nation has unpowered cities
- [DANGER] OVERPOWERED: Nation has cities with excess power plants
- [WARNING] NOT_NUCLEAR: Nation has cities with no nuclear power plants
- [DANGER] FREE_SLOTS: Nation has cities with free building slots
- [DANGER] NEGATIVE_REVENUE: Nation has cities with negative revenue
- [WARNING] MISSING_PRODUCTION_BONUS: Nation has cities with two or more resources missing production bonus
- [WARNING] EXCESS_HOSPITAL: Nation has cities with excess hospitals
- [WARNING] EXCESS_POLICE: Nation has cities with excess police stations
- [WARNING] EXCESS_RECYCLING: Nation has cities with excess recycling centers
- [INFO] GENERATE_CITY_BUILDS: Nation has not used the bot to generate city builds
- [WARNING] BLOCKADED: Nation is blockaded by other nations</details>

Run audits on a nation, multiple nations, and optionally mail results

| :books:  Generate an audit report of a list of nations |
|-|

<details><summary><bold><kbd>/audit run</kbd><br></bold></summary><p>Generate an audit report of a list of nations</p><p><strong>Arguments:</strong></p><p><code>&lt;nationList&gt;</code> - <a href="arguments#nationlist">NationList</a><br />Nations to audit<br />(A comma separated list of nations, alliances and filters)<br /><code>[audits]</code> - <a href="arguments#setaudittype">Set<AuditType></a><br />Only perform these audits (default: all)<br />(A comma separated list of audit types)<br /><code>[-u pingUser]</code> - <a href="arguments#boolean">boolean</a><br />Ping the user on discord with their audit<br /><code>[-m mailResults]</code> - <a href="arguments#boolean">boolean</a><br />Mail the audit to each nation in-game<br /><code>[-c postInInterviewChannels]</code> - <a href="arguments#boolean">boolean</a><br />Post the audit in the interview channels (if exists)<br /><code>[-s skipUpdate]</code> - <a href="arguments#boolean">boolean</a><br />Skip updating nation info from the game</p>

---

</details>

| :books:  A comma separated list of audit types to ignore:... |
|-|

<details><summary><bold><kbd>/settings_audit disabled_member_audits</kbd><br></bold></summary><p>A comma separated list of audit types to ignore:<br />{ GRAY,HIGH_INFRA,UNPROFITABLE_FARMS,UNEVEN_INFRA,WIND_POWER,WAR_TYPE_NOT_RAID,WAR_POLICY,INACTIVE,WRONG_COLOR }</p><p><strong>Arguments:</strong></p><p><code>&lt;audits&gt;</code> - <a href="arguments#setautoaudittype">Set<AutoAuditType></a><br />A comma separated list of auto audit types</p>

---

</details>

| :books:  The channel to receive alerts when a member buys infra |
|-|

<details><summary><bold><kbd>/settings_audit member_rebuy_infra_alert</kbd><br></bold></summary><p>The channel to receive alerts when a member buys infra</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

## Audit sheet

| :books:  Run audits on member nations and generate a google sheet of the results |
|-|

<details><summary><bold><kbd>/audit sheet</kbd><br></bold></summary><p>Run audits on member nations and generate a google sheet of the results</p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />The nations to audit<br />Must be in your alliance<br />(A comma separated list of nations, alliances and filters)<br /><code>[-i includeAudits]</code> - <a href="arguments#setaudittype">Set<AuditType></a><br />The audits to include in the sheet<br />Defaults to all audits<br />(A comma separated list of audit types)<br /><code>[-e excludeAudits]</code> - <a href="arguments#setaudittype">Set<AuditType></a><br />The audits to exclude from the sheet<br />Defaults to none<br />(A comma separated list of audit types)<br /><code>[-u forceUpdate]</code> - <a href="arguments#boolean">boolean</a><br />Update nation information before running the audit<br />Otherwise the audit will be run on the last fetched info<br /><code>[-v verbose]</code> - <a href="arguments#boolean">boolean</a><br />Include full descriptions in the audit sheet results<br />Otherwise only raw data will be included<br /><code>[-n allowNonAlliance]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-d skipDiscordAudits]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-a skipApiAudits]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-w warningOrHigher]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

# New applicant auditing

| :books:  Show an analysis of a nation's risk factors including: Reports, loans, discord & game bans, money trades and proximity with blacklisted nations, multi info, user account age, inactivity predictors |
|-|

<details><summary><bold><kbd>/report analyze</kbd><br></bold></summary><p>Show an analysis of a nation's risk factors including: Reports, loans, discord &amp; game bans, money trades and proximity with blacklisted nations, multi info, user account age, inactivity predictors</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url</p>

---

</details>

| :books:  List the alliance rank changes of a nation or alliance members |
|-|

<details><summary><bold><kbd>/nation departures</kbd><br></bold></summary><p>List the alliance rank changes of a nation or alliance members</p><p><strong>Arguments:</strong></p><p><code>&lt;nationOrAlliance&gt;</code> - <a href="arguments#nationoralliance">NationOrAlliance</a><br />A nation or alliance name, url or id. Prefix with <code>AA:</code> or <code>nation:</code> to avoid ambiguity if there exists both by the same name or id<br /><code>[time]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />Date to start from<br />(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)<br /><code>[filter]</code> - <a href="arguments#nationlist">NationList</a><br />Only include these nations<br />(A comma separated list of nations, alliances and filters)<br /><code>[-a ignoreInactives]</code> - <a href="arguments#boolean">boolean</a><br />Ignore inactive nations (7 days)<br /><code>[-v ignoreVM]</code> - <a href="arguments#boolean">boolean</a><br />Ignore nations in vacation mode<br /><code>[-m ignoreMembers]</code> - <a href="arguments#boolean">boolean</a><br />Ignore nations currently a member of an alliance<br /><code>[-i listIds]</code> - <a href="arguments#boolean">boolean</a><br />Attach a list of all nation ids found<br /><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

| :books:  View the list of bans for a nation id |
|-|

<details><summary><bold><kbd>/nation list bans</kbd><br></bold></summary><p>View the list of bans for a nation id</p><p><strong>Arguments:</strong></p><p><code>&lt;nationId&gt;</code> - <a href="arguments#int">int</a><br />A whole number</p>

---

</details>

| :books:  Check if a nation shares networks with others... |
|-|

<details><summary><bold><kbd>/nation list multi</kbd><br></bold></summary><p>Check if a nation shares networks with others<br />Notes:</p><ul><li>Sharing networks does not mean they are the same person (mobile networks, schools, public wifi, vpns, dynamic ips</li><li>A network not shared 'concurrently' or within a short timeframe may be a false positive</li><li>Having many networks, but only a few shared may be a sign of a VPN being used (there are legitimate reasons for using a VPN)</li><li>It is against game rules to use evidence to threaten or coerce others<br />See: <a href="https://politicsandwar.com/rules/">https://politicsandwar.com/rules/</a></li></ul><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url</p>

---

</details>

# Econ related auditing

| :books:  Get a sheet of nations and their revenue (compared to optimal city builds) |
|-|

<details><summary><bold><kbd>/sheets_econ revenuesheet</kbd><br></bold></summary><p>Get a sheet of nations and their revenue (compared to optimal city builds)</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#nationlist">NationList</a><br />A comma separated list of nations, alliances and filters<br /><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-i include_untaxable]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-t snapshotTime]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date</p>

---

</details>

| :books:  List all nations in the alliance and their in-game resource stockpile |
|-|

<details><summary><bold><kbd>/sheets_econ stockpilesheet</kbd><br></bold></summary><p>List all nations in the alliance and their in-game resource stockpile</p><p><strong>Arguments:</strong></p><p><strong>Optional: Specify Nations:</strong></p><blockquote><p><code>[nationFilter]</code> - <a href="arguments#nationlist">NationList</a><br />Only include stockpiles from these nations<br />(A comma separated list of nations, alliances and filters)<br /><strong>Display Options:</strong><br /><code>[-n normalize]</code> - <a href="arguments#boolean">boolean</a><br />Divide stockpiles by city count<br /><code>[-e onlyShowExcess]</code> - <a href="arguments#boolean">boolean</a><br />Only show the resources well above warchest and city operation requirements</p></blockquote><p><code>[-f forceUpdate]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Sheet of projects each nation has |
|-|

<details><summary><bold><kbd>/sheets_econ projectsheet</kbd><br></bold></summary><p>Sheet of projects each nation has</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#nationlist">NationList</a><br />A comma separated list of nations, alliances and filters<br /><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-t snapshotTime]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date</p>

---

</details>

| :books:  Check how many projects slots a nation has |
|-|

<details><summary><bold><kbd>/project slots</kbd><br></bold></summary><p>Check how many projects slots a nation has</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url</p>

---

</details>

| :books:  Check how many turns are left in the city/project timer |
|-|

<details><summary><bold><kbd>/nation turntimer</kbd><br></bold></summary><p>Check how many turns are left in the city/project timer</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url</p>

---

</details>

| :books:  Print the current city builds being used by a nation |
|-|

<details><summary><bold><kbd>/build get</kbd><br></bold></summary><p>Print the current city builds being used by a nation</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url</p>

---

</details>

| :books:  Generate a sheet of member tax brackets and internal tax rates... |
|-|

<details><summary><bold><kbd>/sheets_econ taxbracketsheet</kbd><br></bold></summary><p>Generate a sheet of member tax brackets and internal tax rates<br /><code>note: internal tax rate is the TAX_BASE and determines what % of their taxes is excluded from deposits</code></p><p><strong>Arguments:</strong></p><p><code>[-f force]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-a includeApplicants]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Generate an optimal build json for a city |
|-|

<details><summary><bold><kbd>/city optimalbuild</kbd><br></bold></summary><p>Generate an optimal build json for a city</p><p><strong>Arguments:</strong></p><p><code>&lt;build&gt;</code> - <a href="arguments#citybuild">CityBuild</a><br />A city url or build json to optimize<br />(City build json or url)<br /><strong>Optional: City Build Parameters:</strong></p><blockquote><p><code>[days]</code> - <a href="arguments#integer">Integer</a><br />Set the days the build is expected to last before replacement (or destruction)<br />This factors in the cost to switch builds<br />Defaults to None<br />(A whole number)<br /><code>[-x buildMMR]</code> - <a href="arguments#string">String</a><br />Set the MMR (military building counts) of the city to optimize<br />Defaults to the current MMR of the build provided, else <code>0000</code><br />(A single line of text)<br /><code>[-a age]</code> - <a href="arguments#integer">Integer</a><br />Set the age of the city to optimize<br />Defaults to the current city age, else <code>0</code><br />You can also specify <code>age: 1234</code> in the city json<br />(A whole number)<br /><code>[-i infra]</code> - <a href="arguments#integer">Integer</a><br />Set the infrastructure level of buildings in the city to optimize<br />Defaults to the current infrastructure level<br />You can also specify <code>infra:1234</code> in the city json<br />(A whole number)<br /><code>[-b baseReducedInfra]</code> - <a href="arguments#integer">Integer</a><br />Set the damaged infrastructure level of the city to optimize<br />i.e. To simulate a city with a infra level required for its buildings<br />Defaults to the infra level<br />(A whole number)<br /><code>[-l land]</code> - <a href="arguments#integer">Integer</a><br />Set the land level of the city to optimize<br />Defaults to the current land level, else the infra level<br />You can specify <code>land: 1234</code> in the city json<br />(A whole number)<br /><code>[-r radiation]</code> - <a href="arguments#double">Double</a><br />Set the radiation level<br />Defaults to the cities current radiation, or your nation's radiation level<br />(A decimal number)<br /><strong>Optional: Optimization restrictions:</strong><br /><code>[-d diseaseCap]</code> - <a href="arguments#double">Double</a><br />Set the maximum disease allowed<br />(A decimal number)<br /><code>[-c crimeCap]</code> - <a href="arguments#double">Double</a><br />Set the maximum crime allowed<br />(A decimal number)<br /><code>[-p minPopulation]</code> - <a href="arguments#double">Double</a><br />Set the minimum population allowed<br />(A decimal number)<br /><code>[-u useRawsForManu]</code> - <a href="arguments#boolean">boolean</a><br />Require the city to produce all raw resources it uses for manufacturing<br /><code>[-m moneyPositive]</code> - <a href="arguments#boolean">boolean</a><br />Require the city build to be cash positive<br /><strong>Optional: Nation Setting (Continent, Projects, Tax Rate):</strong><br /><code>[-n nationalProjects]</code> - <a href="arguments#setproject">Set<Project></a><br />Set the projects a city has access to<br />Defaults to the projects of the nation<br />(A comma separated list of nation projects)<br /><code>[-g geographicContinent]</code> - <a href="arguments#continent">Continent</a><br />Set the continent the city is in<br />Defaults the the continent of the nation<br />(Continent name)<br /><code>[-t taxRate]</code> - <a href="arguments#taxrate">TaxRate</a><br />Maximize untaxed revenue for a tax rate<br />Defaults to 0/0<br />(A tax rate in the form of <code>money/rss</code>)<br /><strong>Display Options:</strong><br /><code>[-w writePlaintext]</code> - <a href="arguments#boolean">boolean</a><br />Return a result on discord in plain text</p></blockquote><p><code>[-calc calc_time]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />A time difference or unix timestamp which will resolve as a difference relative to the current date</p>

---

</details>

# Day change

| :books:  Generate a sheet of nations and their day change... |
|-|

<details><summary><bold><kbd>/sheets_ia daychange</kbd><br></bold></summary><p>Generate a sheet of nations and their day change<br />Nations not in an alliance registered to this guild can only show the public day change estimate based on unit purchases</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#nationlist">NationList</a><br />A comma separated list of nations, alliances and filters<br /><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

# Espionage

## Nations not buying spies

| :books:  Returns the audit excerpt and lists nations who have not bought spies |
|-|

<details><summary><bold><kbd>/audit hasnotboughtspies</kbd><br></bold></summary><p>Returns the audit excerpt and lists nations who have not bought spies</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters</p>

---

</details>

## Nations not using spy ops

| :books:  Generate a sheet of guild member nations that have free espionage spy operations... |
|-|

<details><summary><bold><kbd>/spy sheet free_ops</kbd><br></bold></summary><p>Generate a sheet of guild member nations that have free espionage spy operations<br />Useful for finding who can participate in a spy blitz</p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - <a href="arguments#nationlist">NationList</a><br />Nations to list in the sheet<br />Defaults to the guild alliance<br />(A comma separated list of nations, alliances and filters)<br /><code>[addColumns]</code> - <a href="arguments#liststringtextarea">List<String>[TextArea]</a><br />A space separated list of columns to add to the sheet<br />Can include NationAttribute as placeholders in columns<br />All NationAttribute placeholders must be surrounded by {} e.g. {nation}<br />(Multiple words or text separated by spaces<br />Use quotes for multi-word arguments)<br /><code>[-r requireXFreeOps]</code> - <a href="arguments#integer">Integer</a><br />Number of free espionage ops required<br />(A whole number)<br /><code>[-s requireSpies]</code> - <a href="arguments#integer">Integer</a><br />Number of spies required<br />(A whole number)<br /><code>[-sheet sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>