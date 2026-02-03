This page contains a list of functions that can be used as PLACEHOLDERS and FILTERS

### About Arguments
Some functions here may accept an argument. The brackets imply argument type, you do NOT include them when using the function.
 - `<arg>` - A required parameter
 - `[arg]` - An optional parameter
 - `<arg1|arg2>` - Multiple parameters options
 - `<arg=value>` - Default or suggested value
 - `[-f flag]` - A optional command argument flag

### About Placeholders
Placeholders in a text, such as in a spreadsheet or message, are replaced with actual values.

#### Examples:
- `{myFunction}`
- `{functionWithArgs(123)}`
- `{withNamedArgs(myArg: 123 otherArg: 456)}`
- `({conditional}?{ifTrue}:{ifFalse})`
- `9-({numericalFunction}+5)*3`

### About filters
Filters are used to modify a selection. i.e. When you are choosing which things to act upon or display, you use filters to narrow down the selection to ones that meet a certain requirement.
When the return type is a string, the filter can be compared using regex to the value.
When the return type is boolean (true/false), it will be resolved to either 1 or 0

#### Examples:
- `#myBoolean,#myOtherTrueFalseFunction`
- `(#myFunction=5||#myOtherFunction<10)`
- `#textFunction=abc123,#regexFunction=efg.*`
- `(#myFunction<(#myOtherFunction+5)`


### Operators
- TERNARY: `?`
- GREATER_EQUAL: `>=`
- GREATER: `>`
- LESS_EQUAL: `<=`
- LESS: `<`
- NOT_EQUAL: `!=`
- EQUAL: `=`
- PLUS: `+`
- MINUS: `-`
- MULTIPLY: `*`
- DIVIDE: `/`
- POWER: `^`

### nation Selectors
- `nation:NATION_NAME`: A qualified nation name
Example: `nation:Borg`
- `leader:NATION_NAME`: A qualified leader name
Example: `leader:Danzek`
- `aa:ALLIANCE_NAME`: A qualified alliance name
Example: `aa:Rose`
- `alliance:ALLIANCE_NAME`: A qualified alliance name
Example: `alliance:Eclipse`
- `nation/id=NATION_ID`: A nation url
Example: `nation/id=6`
- `alliance/id=ALLIANCE_ID`: An alliance url
Example: `alliance/id=790`
- `coalition:COALITION`: A qualified coalition name
Example: `coalition:allies`
- `~COALITION`: A coalition name
Example: `~enemies`
- `NATION_NAME`: An unqualified nation name
Example: `Borg`
- `LEADER_NAME`: An unqualified leader name
Example: `Danzek`
- `NATION_ID`: A nation id
Example: `189573`
- `ALLIANCE_ID`: An alliance id
Example: `790`
- `@ROLE_MENTION`: A discord role mention or name
Example: `@Member`
- `ROLE_ID`: A discord role id
Example: `123456789012345678`
- `@USER_MENTION`: A discord user mention or name
Example: `@xdnw`
- `USER_ID`: A discord user id
Example: `123456789012345678`
- `https://politicsandwar.com/index.php?id=15&tax_id=TAX_ID`: A full tax url
Example: `https://politicsandwar.com/index.php?id=15&tax_id=1234`
- `TAX_ID`: A tax bracket id or url
Example: `tax_id=1234`
- `*`: All nations
- `nation(<timestamp>,<includeVM:bool>):SELECTOR`: As a sheet tab name; a snapshot selector, with optional timestamp and includeVM
Example: `nation(5d,true):*`


### Sheet Columns
A google sheet url with one of the following columns is accepted: `nation`, `leader`, `{id}`, `{nation}`, `{leader}`

---

# Placeholders

---


## \#allianceSeniority - [double](arguments#double)
`This command is public`

Days since joining the alliance

`This command has no arguments`


---

## \#allianceSeniorityApplicant - [double](arguments#double)
`This command is public`

Days since joining the alliance

`This command has no arguments`


---

## \#allianceSeniorityApplicantMs - [long](arguments#long)
`This command is public`

Milliseconds since joining the alliance

`This command has no arguments`


---

## \#allianceSeniorityMs - [long](arguments#long)
`This command is public`

Milliseconds since joining the alliance

`This command has no arguments`


---

## \#allianceSeniorityNoneMs - [long](arguments#long)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#attritionBountyValue - [double](arguments#double)
`This command is public`

Sum of all attrition bounties placed on them

`This command has no arguments`


---

## \#avg_daily_login - [double](arguments#double)
`This command is public`

Decimal pct of days they login

`This command has no arguments`


---

## \#avg_daily_login_turns - [double](arguments#double)
`This command is public`

Decimal pct of turns they login

`This command has no arguments`


---

## \#avg_daily_login_week - [double](arguments#double)
`This command is public`

Decimal pct of days they login in the past week

`This command has no arguments`


---

## \#buildingValue - [double](arguments#double)
`This command is public`

Value of the buildings this nation has
Cost reduction policies are not included

`This command has no arguments`


---

## \#canBeDeclaredOnByScore - [boolean](arguments#boolean)
`This command is public`

Can be declared on by a nation of score

**Arguments:**

`<score>` - [double](arguments#double)
A decimal number

---

## \#canBeSpiedByScore - [boolean](arguments#boolean)
`This command is public`

Can be spied by a nation of score

**Arguments:**

`<score>` - [double](arguments#double)
A decimal number

---

## \#canBuildProject - [boolean](arguments#boolean)
`This command is public`

Can build project (meets requirements, free slot, doesn't have project)

**Arguments:**

`<project>` - [Project](arguments#project)
A project name. Replace spaces with `_`. See: <https://politicsandwar.com/nation/projects/>

---

## \#canDeclareOnScore - [boolean](arguments#boolean)
`This command is public`

Can declare war on a nation of score

**Arguments:**

`<score>` - [double](arguments#double)
A decimal number

---

## \#canSpyOnScore - [boolean](arguments#boolean)
`This command is public`

Can perform a spy attack against a nation of score

**Arguments:**

`<score>` - [double](arguments#double)
A decimal number

---

## \#cellLookup - [String](arguments#String)
Sheet lookup

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`<tabName>` - [String](arguments#string)
A single line of text
`<columnSearch>` - [String](arguments#string)
`<columnOutput>` - [String](arguments#string)
`<search>` - [String](arguments#string)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## \#city - [String](arguments#String)
`This command is public`

Renamed to `cityurl`

**Arguments:**

`<index>` - [int](arguments#int)
A whole number

---

## \#cityUrl - [String](arguments#String)
`This command is public`

Get the city url by index (1-indexed)

**Arguments:**

`<index>` - [int](arguments#int)
A whole number

---

## \#cityValue - [double](arguments#double)
`This command is public`

Value of the cities this nation has
Cost reduction policies are not included

`This command has no arguments`


---

## \#correctAllianceMMR - [boolean](arguments#boolean)
If on the correct MMR for their alliance (if one is set)

`This command has no arguments`


**Permission:**
- [Role(MEMBER)](permissions#role)

---

## \#costConverted - [double](arguments#double)
`This command is public`

The total value of all the assets this nation has
Includes projects, infra, land, cities, buildings, units, and research
Does not factor in cost reduction policies or projects

`This command has no arguments`


---

## \#countCities - [int](arguments#int)
`This command is public`

Count of cities in nation matching a filter

**Arguments:**

`[filter]` - [Predicate&lt;DBCity&gt;](arguments#predicatedbcity)
A city

---

## \#countWars - [int](arguments#int)
`This command is public`

Number of wars matching a filter

**Arguments:**

`<warFilter>` - [Predicate&lt;DBWar&gt;](arguments#predicatedbwar)

---

## \#daysSince3ConsecutiveLogins - [long](arguments#long)
`This command is public`

Days since the last three consecutive daily logins

`This command has no arguments`


---

## \#daysSince4ConsecutiveLogins - [long](arguments#long)
`This command is public`

Days since the last four consecutive daily logins

`This command has no arguments`


---

## \#daysSince5ConsecutiveLogins - [long](arguments#long)
`This command is public`

Days since the last five consecutive daily logins

`This command has no arguments`


---

## \#daysSince6ConsecutiveLogins - [long](arguments#long)
`This command is public`

Days since the last six consecutive daily logins

`This command has no arguments`


---

## \#daysSince7ConsecutiveLogins - [long](arguments#long)
`This command is public`

Days since the last seven consecutive daily logins

`This command has no arguments`


---

## \#daysSinceConsecutiveLogins - [long](arguments#long)
`This command is public`

Days since last specified consecutive daily logins

**Arguments:**

`<checkPastXDays>` - [long](arguments#long)
A whole number
`<sequentialDays>` - [int](arguments#int)

---

## \#daysSinceCreationNotLoggedIn - [int](arguments#int)
`This command is public`

Number of days since creation this nation has not logged in for

`This command has no arguments`


---

## \#daysSinceLastAircraftBuy - [double](arguments#double)
`This command is public`

Days since last aircraft purchase

`This command has no arguments`


---

## \#daysSinceLastBankDeposit - [double](arguments#double)
`This command is public`

Days since last bank deposit

`This command has no arguments`


---

## \#daysSinceLastDefensiveWarLoss - [double](arguments#double)
`This command is public`

Days since last defensive war

`This command has no arguments`


---

## \#daysSinceLastMissileBuy - [double](arguments#double)
`This command is public`

Days since last missile purchase

`This command has no arguments`


---

## \#daysSinceLastNukeBuy - [double](arguments#double)
`This command is public`

Days since last ship purchase

`This command has no arguments`


---

## \#daysSinceLastOffensive - [double](arguments#double)
`This command is public`

Days since their last offensive war

`This command has no arguments`


---

## \#daysSinceLastSelfWithdrawal - [double](arguments#double)
`This command is public`

Days since they last withdrew from their own deposits

`This command has no arguments`


---

## \#daysSinceLastShipBuy - [double](arguments#double)
`This command is public`

Days since last ship purchase

`This command has no arguments`


---

## \#daysSinceLastSoldierBuy - [double](arguments#double)
`This command is public`

Days since last soldier purchase

`This command has no arguments`


---

## \#daysSinceLastSpyBuy - [double](arguments#double)
`This command is public`

Days since last spy purchase

`This command has no arguments`


---

## \#daysSinceLastTankBuy - [double](arguments#double)
`This command is public`

Days since last tank purchase

`This command has no arguments`


---

## \#daysSinceLastWar - [double](arguments#double)
`This command is public`

Days since last war

`This command has no arguments`


---

## \#equilibriumTaxRate - [double](arguments#double)
The alliance tax rate necessary to break even when distributing raw resources

`This command has no arguments`


**Permission:**
- [Role(ECON)](permissions#role)

---

## \#estimateGNI - [double](arguments#double)
`This command is public`

Estimated daily Gross National Income (GNI)

`This command has no arguments`


---

## \#getActiveWarsWith - [int](arguments#int)
`This command is public`

Get the number of wars with nations matching a filter

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getActive_m - [int](arguments#int)
`This command is public`

Minutes since last active in-game

**Arguments:**

`[time]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## \#getAgeDays - [int](arguments#int)
`This command is public`

Days since creation

`This command has no arguments`


---

## \#getAircraft - [int](arguments#int)
`This command is public`

Number of aircraft

`This command has no arguments`


---

## \#getAircraftPct - [double](arguments#double)
`This command is public`

Decimal ratio of aircraft a nation has out of their maximum (between 0 and 1)

`This command has no arguments`


---

## \#getAllTimeDefensiveWars - [int](arguments#int)
`This command is public`

All time defensive wars involved in

`This command has no arguments`


---

## \#getAllTimeOffDefWars - [int\[\]](arguments#int\[\])
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAllTimeOffensiveWars - [int](arguments#int)
`This command is public`

All time offensive wars involved in

`This command has no arguments`


---

## \#getAllTimeWars - [int](arguments#int)
`This command is public`

All time wars involved in

`This command has no arguments`


---

## \#getAlliance - [DBAlliance](arguments#DBAlliance)
`This command is public`

The alliance class

`This command has no arguments`


---

## \#getAllianceName - [String](arguments#String)
`This command is public`

Alliance Name

`This command has no arguments`


---

## \#getAlliancePositionId - [int](arguments#int)
`This command is public`

Globally unique id of the position in the alliance

`This command has no arguments`


---

## \#getAllianceRank - [int](arguments#int)
`This command is public`

Alliance rank by score

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getAllianceUrl - [String](arguments#String)
`This command is public`

Game url for alliance

`This command has no arguments`


---

## \#getAllianceUrlMarkup - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAlliance_id - [int](arguments#int)
`This command is public`

Alliance ID

`This command has no arguments`


---

## \#getAttacking - [int](arguments#int)
`This command is public`

Get the number of active offensive wars with a list of nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## \#getAuditResult - [String](arguments#String)
Get the Audit result raw value

**Arguments:**

`<audit>` - [AuditType](arguments#audittype)
An audit type

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## \#getAuditResultString - [String](arguments#String)
Get the Audit result message

**Arguments:**

`<audit>` - [AuditType](arguments#audittype)
An audit type

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## \#getAverage - [double](arguments#double)
`This command is public`

Average of city attribute for specific cities in nation

**Arguments:**

`<attribute>` - [TypedFunction&lt;DBCity,Double&gt;](arguments#typedfunctiondbcitydouble)
A city
`[filter]` - [Predicate&lt;DBCity&gt;](arguments#predicatedbcity)

---

## \#getAveragePer - [double](arguments#double)
`This command is public`

Returns the average value of the given attribute per another attribute (such as infra)

**Arguments:**

`<attribute>` - [TypedFunction&lt;DBCity,Double&gt;](arguments#typedfunctiondbcitydouble)
A city
`<per>` - [TypedFunction&lt;DBCity,Double&gt;](arguments#typedfunctiondbcitydouble)
`[filter]` - [Predicate&lt;DBCity&gt;](arguments#predicatedbcity)

---

## \#getAvgBarracks - [double](arguments#double)
`This command is public`

Get number of barracks
Shorthand for getAvgBuilding(barracks)

`This command has no arguments`


---

## \#getAvgBuilding - [double](arguments#double)
`This command is public`

Get number of buildings

**Arguments:**

`<building>` - [Building](arguments#building)
A city building type

---

## \#getAvgBuildings - [double](arguments#double)
`This command is public`

Number of buildings per city

**Arguments:**

`[buildings]` - [Set&lt;Building&gt;](arguments#setbuilding)
A comma separated list of building types

---

## \#getAvgDrydocks - [double](arguments#double)
`This command is public`

Get number of drydocks
Shorthand for getAvgBuilding(drydock)

`This command has no arguments`


---

## \#getAvgFactories - [double](arguments#double)
`This command is public`

Get number of factories
Shorthand for getAvgBuilding(factory)

`This command has no arguments`


---

## \#getAvgHangars - [double](arguments#double)
`This command is public`

Get number of hangars
Shorthand for getAvgBuilding(hangar)

`This command has no arguments`


---

## \#getAvgLand - [double](arguments#double)
`This command is public`

Average land per city

`This command has no arguments`


---

## \#getAvg_infra - [double](arguments#double)
`This command is public`

average infrastructure in cities

`This command has no arguments`


---

## \#getBeigeAbsoluteTurn - [long](arguments#long)
`This command is public`

The absolute turn of leaving beige

`This command has no arguments`


---

## \#getBeigeDamageFactor - [double](arguments#double)
`This command is public`

The modifier for beige nation damage taken

`This command has no arguments`


---

## \#getBeigeLootTotal - [double](arguments#double)
`This command is public`

Total stockpile value based on last war loss or espionage

`This command has no arguments`


---

## \#getBeigeTurns - [int](arguments#int)
`This command is public`

Game turns left on the beige color bloc

`This command has no arguments`


---

## \#getBlockadedBy - [Set\<Integer\>](arguments#Set\<Integer\>)
`This command is public`

List of nation ids which are blockading this nation with their navy ships in-game

`This command has no arguments`


---

## \#getBlockading - [Set\<Integer\>](arguments#Set\<Integer\>)
`This command is public`

List of nation ids whuch are blockaded by this nation's navy ships in-game

`This command has no arguments`


---

## \#getBountySums - [Map\<WarType,Long\>](arguments#Map\<WarType,Long\>)
`This command is public`

Get a map of each war type to the total value of bounties for that type that this nation has

`This command has no arguments`


---

## \#getBuildings - [int](arguments#int)
`This command is public`

Number of buildings total

**Arguments:**

`[buildings]` - [Set&lt;Building&gt;](arguments#setbuilding)
A comma separated list of building types

---

## \#getBuyInfraCost - [double](arguments#double)
`This command is public`

Cost of buying up to a certain infra level

**Arguments:**

`<toInfra>` - [double](arguments#double)
A decimal number
`[-u forceUrbanization]` - [boolean](arguments#boolean)
`[-aec forceAEC]` - [boolean](arguments#boolean)
`[-cfce forceCFCE]` - [boolean](arguments#boolean)
`[-gsa forceGSA]` - [boolean](arguments#boolean)
`[-bda forceBDA]` - [boolean](arguments#boolean)

---

## \#getBuyLandCost - [double](arguments#double)
`This command is public`

Cost of buying up to a certain land level

**Arguments:**

`<toLand>` - [double](arguments#double)
A decimal number
`[-ra forceRAPolicy]` - [boolean](arguments#boolean)
`[-aec forceAEC]` - [boolean](arguments#boolean)
`[-ala forceALA]` - [boolean](arguments#boolean)
`[-gsa forceGSA]` - [boolean](arguments#boolean)
`[-bda forceBDA]` - [boolean](arguments#boolean)

---

## \#getCities - [int](arguments#int)
`This command is public`

Number of built cities

`This command has no arguments`


---

## \#getCitiesAt - [int](arguments#int)
`This command is public`

Number of cities at a date

**Arguments:**

`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## \#getCitiesSince - [int](arguments#int)
`This command is public`

Number of cities built since date

**Arguments:**

`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## \#getCity - [DBCity](arguments#DBCity)
`This command is public`

Get a city by its index

**Arguments:**

`<index>` - [int](arguments#int)
A whole number

---

## \#getCityAvg - [double](arguments#double)
`This command is public`

Get the average value of a city attribute for this nation's cities

**Arguments:**

`<attribute>` - [TypedFunction&lt;DBCity,Double&gt;](arguments#typedfunctiondbcitydouble)
A city

---

## \#getCityCostPerCitySince - [double](arguments#double)
`This command is public`

Cost of cities built since a date divided by the current city count

**Arguments:**

`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<allowProjects>` - [boolean](arguments#boolean)

---

## \#getCityCostSince - [double](arguments#double)
`This command is public`

Cost of cities built since a date

**Arguments:**

`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<allowProjects>` - [boolean](arguments#boolean)

---

## \#getCityGroup - [int](arguments#int)
`This command is public`

Get the min city count of the first matching city range
c1-10, c11-15

**Arguments:**

`<ranges>` - [CityRanges](arguments#cityranges)
A range of city counts (inclusive)

---

## \#getCityMax - [double](arguments#double)
`This command is public`

Get the maximum value of a city attribute for this nation's cities

**Arguments:**

`<attribute>` - [TypedFunction&lt;DBCity,Double&gt;](arguments#typedfunctiondbcitydouble)
A city

---

## \#getCityMin - [double](arguments#double)
`This command is public`

Get the minimum value of a city attribute for this nation's cities

**Arguments:**

`<attribute>` - [TypedFunction&lt;DBCity,Double&gt;](arguments#typedfunctiondbcitydouble)
A city

---

## \#getCityRefund - [double](arguments#double)
`This command is public`

City refund from city planning projects

`This command has no arguments`


---

## \#getCityTimerAbsoluteTurn - [long](arguments#long)
`This command is public`

Absolute turn the city time ends before being able to buy a city

`This command has no arguments`


---

## \#getCityTotal - [double](arguments#double)
`This command is public`

Get the summed total of a city attribute for this nation's cities

**Arguments:**

`<attribute>` - [TypedFunction&lt;DBCity,Double&gt;](arguments#typedfunctiondbcitydouble)
A city

---

## \#getCityTurns - [long](arguments#long)
`This command is public`

Turns left on the city timer

`This command has no arguments`


---

## \#getColor - [NationColor](arguments#NationColor)
`This command is public`

Nation color bloc

`This command has no arguments`


---

## \#getColorAbsoluteTurn - [long](arguments#long)
`This command is public`

The absolute turn the color change timer expires

`This command has no arguments`


---

## \#getColorTurns - [long](arguments#long)
`This command is public`

The number of turns until the color timer expires

`This command has no arguments`


---

## \#getContinent - [Continent](arguments#Continent)
`This command is public`

Continent

`This command has no arguments`


---

## \#getDate - [long](arguments#long)
`This command is public`

Unix timestamp of date created

`This command has no arguments`


---

## \#getDaysSinceLastCity - [int](arguments#int)
`This command is public`

Days since last city

`This command has no arguments`


---

## \#getDaysSinceLastSpyReport - [int](arguments#int)
`This command is public`

Days since a nation posted a spy report

`This command has no arguments`


---

## \#getDc_turn - [int](arguments#int)
`This command is public`

The turn of the day (0-11) when their day change (DC) unit rebuy is available

`This command has no arguments`


---

## \#getDef - [int](arguments#int)
`This command is public`

Number of active defensive wars

`This command has no arguments`


---

## \#getDefending - [int](arguments#int)
`This command is public`

Get the number of active defensive wars with a list of nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## \#getDepositValuePerCity - [double](arguments#double)
Net nation deposits with their alliance guild divided by their city count

`This command has no arguments`


**Permission:**
- [Role(ECON)](permissions#role)

---

## \#getDeposits - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
Get nation deposits

**Arguments:**

`[start]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[filter]` - [Predicate&lt;Transaction2&gt;](arguments#predicatetransaction2)
A bank transaction
`[-b ignoreBaseTaxrate]` - [boolean](arguments#boolean)
use 0/0 as the tax base
i.e. All taxes included in deposits
The default internal taxrate is 100/100 (all taxes excluded)
`[-o ignoreOffsets]` - [boolean](arguments#boolean)
Do NOT include any manual deposit offesets
`[-e includeExpired]` - [boolean](arguments#boolean)
`[-i includeIgnored]` - [boolean](arguments#boolean)
`[-d excludeTypes]` - [Set&lt;DepositType&gt;](arguments#setdeposittype)
A comma separated list of deposit types

**Permission:**
- [Role(ECON)](permissions#role)

---

## \#getDiscordString - [String](arguments#String)
`This command is public`

The unverified discord string set in-game (snapshots only)

`This command has no arguments`


---

## \#getDiscordUser - [UserWrapper](arguments#UserWrapper)
`This command is public`

Get the discord user object

`This command has no arguments`


---

## \#getDomesticPolicy - [DomesticPolicy](arguments#DomesticPolicy)
`This command is public`

Domestic policy

`This command has no arguments`


---

## \#getDomesticPolicyAbsoluteTurn - [long](arguments#long)
`This command is public`

The absolute turn the domestic policy change timer expires

`This command has no arguments`


---

## \#getDomesticPolicyTurns - [long](arguments#long)
`This command is public`

The number of turns until the domestic policy timer expires

`This command has no arguments`


---

## \#getEnemies - [Set\<Integer\>](arguments#Set\<Integer\>)
`This command is public`

Set of nation ids fighting this nation

`This command has no arguments`


---

## \#getEnemyStrength - [double](arguments#double)
`This command is public`

Estimated combined strength of the enemies its fighting

`This command has no arguments`


---

## \#getEntered_vm - [long](arguments#long)
`This command is public`

Absolute turn number when entering Vacation Mode (VM)

`This command has no arguments`


---

## \#getEspionageFullTurn - [long](arguments#long)
`This command is public`

Absolute turn when full espionage slots will reset

`This command has no arguments`


---

## \#getFighting - [int](arguments#int)
`This command is public`

Get the number of active wars with a list of nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## \#getFlagUrl - [String](arguments#String)
`This command is public`

The flag url set in-game (snapshots only)

`This command has no arguments`


---

## \#getFreeBuildings - [int](arguments#int)
`This command is public`

Get total free building slots in this nations cities

`This command has no arguments`


---

## \#getFreeOffSpyOps - [int](arguments#int)
Get free offensive spy ops available
-1 = No data available

`This command has no arguments`


**Permission:**
- [Role(MILCOM)](permissions#role)

---

## \#getFreeOffensiveSlots - [int](arguments#int)
`This command is public`

Free offensive war slots

`This command has no arguments`


---

## \#getFreeProjectSlots - [int](arguments#int)
`This command is public`

Number of free project slots

`This command has no arguments`


---

## \#getGNI - [double](arguments#double)
`This command is public`

Their gross income (GNI)

`This command has no arguments`


---

## \#getGroundStrength - [double](arguments#double)
`This command is public`

Effective ground strength with munitions, enemy air control, and daily rebuy

**Arguments:**

`<munitions>` - [boolean](arguments#boolean)
`<enemyAc>` - [boolean](arguments#boolean)
`[includeRebuy]` - [Double](arguments#double)
A decimal number

---

## \#getId - [int](arguments#int)
`This command is public`

The nation id

`This command has no arguments`


---

## \#getInactiveTurns - [long](arguments#long)
`This command is public`

Number of turns this nation has been inactive for

`This command has no arguments`


---

## \#getInfra - [double](arguments#double)
`This command is public`

Total infra in all cities

`This command has no arguments`


---

## \#getLastUnitBuy - [Long](arguments#Long)
Get unix timestamp of when a unit was purchased last

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## \#getLatestUid - [BigInteger](arguments#BigInteger)
`This command is public`

The unique network id of this nation

**Arguments:**

`[do_not_fetch]` - [boolean](arguments#boolean)

---

## \#getLeader - [String](arguments#String)
`This command is public`

Leader name

`This command has no arguments`


---

## \#getLeaving_vm - [long](arguments#long)
`This command is public`

Absolute turn number when leaving Vacation Mode (VM)

`This command has no arguments`


---

## \#getLootRevenueConverted - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getLootRevenueTotal - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getMMR - [String](arguments#String)
`This command is public`

Average military building capacity used (unit mmr) in all cities as a whole number
soldiers tanks aircraft ships
Maximum is: 5553

`This command has no arguments`


---

## \#getMMRBuildingDecimal - [String](arguments#String)
`This command is public`

The average military buildings (building mmr) in all cities as a decimal
barracks/factories/hangars/drydocks]
e.g. 4.9/4.8/4.3/2.5

`This command has no arguments`


---

## \#getMMRBuildingStr - [String](arguments#String)
`This command is public`

The average military buildings (building mmr) in all cities as a whole number
barracks factories hangars drydocks
Maximum is: 5553

`This command has no arguments`


---

## \#getMMRUnitDecimal - [String](arguments#String)
`This command is public`

Average military building capacity used (unit mmr) in all cities as a decimal
soldiers/tanks/aircraft/ships
e.g. 4.9/4.8/4.3/2.5

`This command has no arguments`


---

## \#getMarkdownUrl - [String](arguments#String)
`This command is public`

Markdown url for the nation

`This command has no arguments`


---

## \#getMaxOff - [int](arguments#int)
`This command is public`

Maximum offensive war slots

`This command has no arguments`


---

## \#getMissiles - [int](arguments#int)
`This command is public`

Number of missiles

`This command has no arguments`


---

## \#getMoneyLooted - [double](arguments#double)
Total money looted

`This command has no arguments`


**Permission:**
- [Role(MILCOM)](permissions#role)

---

## \#getName - [String](arguments#String)
`This command is public`

The nation name

`This command has no arguments`


---

## \#getNation - [String](arguments#String)
`This command is public`

Nation Name

`This command has no arguments`


---

## \#getNation_id - [int](arguments#int)
`This command is public`

Nation ID

`This command has no arguments`


---

## \#getNations - [int](arguments#int)
`This command is public`

Number of nations

`This command has no arguments`


---

## \#getNetDepositsConverted - [double](arguments#double)
`No description provided`

`This command has no arguments`


**Permission:**
- [Role(ECON_STAFF)](permissions#role)

---

## \#getNextCityCost - [double](arguments#double)
`This command is public`

Cost of the next city, optionally accounting for cost reduction policies

**Arguments:**

`[costReduction]` - [Boolean](arguments#boolean)

---

## \#getNukes - [int](arguments#int)
`This command is public`

Number of nuclear weapons (nukes)

`This command has no arguments`


---

## \#getNumDefWarsSince - [int](arguments#int)
`This command is public`

Number of defensive wars since date

**Arguments:**

`<date>` - [long](arguments#long)
A whole number

---

## \#getNumOffWarsSince - [int](arguments#int)
`This command is public`

Number of offensive wars since date

**Arguments:**

`<date>` - [long](arguments#long)
A whole number

---

## \#getNumProjects - [int](arguments#int)
`This command is public`

Number of built projects

`This command has no arguments`


---

## \#getNumReports - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getNumResearch - [int](arguments#int)
`This command is public`

The number of research this nation has

`This command has no arguments`


---

## \#getNumTreasures - [int](arguments#int)
`This command is public`

Get the number of treasures in this nation

`This command has no arguments`


---

## \#getNumWars - [int](arguments#int)
`This command is public`

Number of active offensive and defensive wars

`This command has no arguments`


---

## \#getNumWarsAgainstActives - [int](arguments#int)
`This command is public`

All time wars against active nations

`This command has no arguments`


---

## \#getNumWarsSince - [int](arguments#int)
`This command is public`

Number of offensive and defensive wars since date

**Arguments:**

`<date>` - [long](arguments#long)
A whole number

---

## \#getOff - [int](arguments#int)
`This command is public`

Number of active offensive wars

`This command has no arguments`


---

## \#getOffSpySlots - [int](arguments#int)
`This command is public`

Total offensive espionage spy slots

`This command has no arguments`


---

## \#getOnlineStatus - [OnlineStatus](arguments#OnlineStatus)
`This command is public`

Discord online status

`This command has no arguments`


---

## \#getPopulation - [int](arguments#int)
`This command is public`

Total population in all cities

`This command has no arguments`


---

## \#getPosition - [int](arguments#int)
`This command is public`

Raw positional value (0 = remove, 1 = app, 2 = member, 3 = officer 4 = heir, 5 = leader)

`This command has no arguments`


---

## \#getPositionEnum - [Rank](arguments#Rank)
`This command is public`

Alliance position enum id
0 = None or Removed
1 = Applicant
2 = Member
3 = Officer
4 = Heir
5 = Leader

`This command has no arguments`


---

## \#getPositionLevel - [int](arguments#int)
`This command is public`

Alliance unique id of the position level
As shown in the position edit page

`This command has no arguments`


---

## \#getProjectAbsoluteTurn - [Long](arguments#Long)
`This command is public`

Turn epoch when project timer expires

`This command has no arguments`


---

## \#getProjectBitMask - [long](arguments#long)
`This command is public`

The projects built as a bitmask

`This command has no arguments`


---

## \#getProjectTurns - [long](arguments#long)
`This command is public`

Turns left on the project timer before being able to buy a project

`This command has no arguments`


---

## \#getProjects - [Set\<Project\>](arguments#Set\<Project\>)
`This command is public`

Set of projects this nation has

`This command has no arguments`


---

## \#getRads - [double](arguments#double)
`This command is public`

The radiation level of the nation

`This command has no arguments`


---

## \#getRelativeStrength - [double](arguments#double)
`This command is public`

Relative strength compared to enemies its fighting (1 = equal)

`This command has no arguments`


---

## \#getRemainingUnitBuy - [int](arguments#int)
`This command is public`

`No description provided`

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name
`[timeSince]` - [Long](arguments#long)
A whole number

---

## \#getResearch - [int](arguments#int)
`This command is public`

The level this nation has for a specified research

**Arguments:**

`<research>` - [Research](arguments#research)
A military research

---

## \#getResearchBits - [int](arguments#int)
`This command is public`

The raw data of all the research levels this nation has

`This command has no arguments`


---

## \#getResearchCost - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Resource cost of all research this nation has

`This command has no arguments`


---

## \#getResearchCostFactor - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getResearchLevels - [Map\<Research,Integer\>](arguments#Map\<Research,Integer\>)
`This command is public`

The research levels this nation has

`This command has no arguments`


---

## \#getResearchValue - [double](arguments#double)
`This command is public`

Market value of all the research this nation has

`This command has no arguments`


---

## \#getResource - [double](arguments#double)
`This command is public`

Gets a resource amount from a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts
`<resource>` - [ResourceType](arguments#resourcetype)
The name of a resource

---

## \#getResourceValue - [double](arguments#double)
`This command is public`

Gets the total resource value for a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts

---

## \#getRevenueConverted - [double](arguments#double)
`This command is public`

Daily revenue value of nation

`This command has no arguments`


---

## \#getRevenuePerCityConverted - [double](arguments#double)
`This command is public`

Daily revenue value of nation per city

`This command has no arguments`


---

## \#getScore - [double](arguments#double)
`This command is public`

Nation Score (ns)

`This command has no arguments`


---

## \#getSheetUrl - [String](arguments#String)
`This command is public`

Google sheet named url

`This command has no arguments`


---

## \#getShipPct - [double](arguments#double)
`This command is public`

Decimal ratio of ships a nation has out of their maximum (between 0 and 1)

`This command has no arguments`


---

## \#getShips - [int](arguments#int)
`This command is public`

Number of navy ships

`This command has no arguments`


---

## \#getSoldierPct - [double](arguments#double)
`This command is public`

Decimal ratio of soldiers a nation has out of their maximum (between 0 and 1)

`This command has no arguments`


---

## \#getSoldiers - [int](arguments#int)
`This command is public`

Number of soldiers

`This command has no arguments`


---

## \#getSpies - [int](arguments#int)
`This command is public`

Most recent spy count

`This command has no arguments`


---

## \#getSpyCap - [int](arguments#int)
`This command is public`

Maximum spies a nation can have

`This command has no arguments`


---

## \#getSpyCapLeft - [int](arguments#int)
`This command is public`

Number of spies this nation can buy before reaching cap

`This command has no arguments`


---

## \#getSpyReportsToday - [int](arguments#int)
`This command is public`

How many spy reports they have posted today

`This command has no arguments`


---

## \#getStockpile - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
Get the in-game resources a member nation has

`This command has no arguments`


**Permission:**
- [Role(ECON/INTERNAL_AFFAIRS/ECON_STAFF/MILCOM, any)](permissions#role)

---

## \#getStrength - [double](arguments#double)
`This command is public`

Military strength (1 plane = 1)

`This command has no arguments`


---

## \#getStrengthMMR - [double](arguments#double)
`This command is public`

Military strength (1 plane = 1)

**Arguments:**

`<mmr>` - [MMRDouble](arguments#mmrdouble)
4 decimal numbers representing barracks, factory, hangar, drydock

---

## \#getStrongestEnemy - [double](arguments#double)
`This command is public`

Effective strength of the strongest nation this nation is fighting

`This command has no arguments`


---

## \#getStrongestEnemyOfScore - [double](arguments#double)
`This command is public`

Get the effective military strength of the strongegst nation within the provided score range

**Arguments:**

`<minScore>` - [double](arguments#double)
A decimal number
`<maxScore>` - [double](arguments#double)

---

## \#getStrongestEnemyRelative - [double](arguments#double)
`This command is public`

Relative strength of the strongest nation this nation is fighting (1 = equal)

`This command has no arguments`


---

## \#getStrongestOffEnemyOfScore - [double](arguments#double)
`This command is public`

Effective strength of the strongest nation this nation is attacking (offensive war)

**Arguments:**

`<minScore>` - [double](arguments#double)
A decimal number
`<maxScore>` - [double](arguments#double)

---

## \#getTankPct - [double](arguments#double)
`This command is public`

Decimal ratio of tanks a nation has out of their maximum (between 0 and 1)

`This command has no arguments`


---

## \#getTanks - [int](arguments#int)
`This command is public`

Number of tanks

`This command has no arguments`


---

## \#getTax_id - [int](arguments#int)
`This command is public`

ID of their in-game tax rate bracket

`This command has no arguments`


---

## \#getTotal - [double](arguments#double)
`This command is public`

Sum of city attribute for specific cities this nation has

**Arguments:**

`<attribute>` - [TypedFunction&lt;DBCity,Double&gt;](arguments#typedfunctiondbcitydouble)
A city
`[filter]` - [Predicate&lt;DBCity&gt;](arguments#predicatedbcity)

---

## \#getTotalLand - [double](arguments#double)
`This command is public`

Total land in their cities

`This command has no arguments`


---

## \#getTradeAvgPpu - [long](arguments#long)
`This command is public`

Get resource quantity for this nation

**Arguments:**

`<dateStart>` - [long](arguments#long)
A whole number
`[dateEnd]` - [Long](arguments#long)
`[types]` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
A comma separated list of resource types
`[filter]` - [Predicate&lt;DBTrade&gt;](arguments#predicatedbtrade)
A completed trade

---

## \#getTradeQuantity - [long](arguments#long)
`This command is public`

Get resource quantity for this nation

**Arguments:**

`<dateStart>` - [long](arguments#long)
A whole number
`[dateEnd]` - [Long](arguments#long)
`[types]` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
A comma separated list of resource types
`[filter]` - [Predicate&lt;DBTrade&gt;](arguments#predicatedbtrade)
A completed trade
`[-n net]` - [boolean](arguments#boolean)

---

## \#getTradeValue - [double](arguments#double)
`This command is public`

Get resource quantity for this nation

**Arguments:**

`<dateStart>` - [long](arguments#long)
A whole number
`[dateEnd]` - [Long](arguments#long)
`[types]` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
A comma separated list of resource types
`[filter]` - [Predicate&lt;DBTrade&gt;](arguments#predicatedbtrade)
A completed trade

---

## \#getTreasureBonusPct - [double](arguments#double)
`This command is public`

Treasure bonus decimal percent

`This command has no arguments`


---

## \#getTurnsFromDC - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getTurnsTillDC - [int](arguments#int)
`This command is public`

Turns remaining until their day change (DC)

`This command has no arguments`


---

## \#getUnitCap - [int](arguments#int)
`This command is public`

`No description provided`

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name
`[-c checkBuildingsAndPop]` - [boolean](arguments#boolean)

---

## \#getUnits - [int](arguments#int)
`This command is public`

Get number of a specific military unit

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name

---

## \#getUnitsAt - [int](arguments#int)
Get units at a specific date

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name
`<date>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## \#getUpdateTZ - [double](arguments#double)
Get the update timezone (in hours from UTC)
-1 = No data available

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## \#getUrl - [String](arguments#String)
`This command is public`

Game url for nation

`This command has no arguments`


---

## \#getUserAgeDays - [double](arguments#double)
`This command is public`

Age of discord account in days

`This command has no arguments`


---

## \#getUserAgeMs - [long](arguments#long)
`This command is public`

Age of discord account in milliseconds

`This command has no arguments`


---

## \#getUserDiscriminator - [String](arguments#String)
`This command is public`

The registered discord username and user discriminator

`This command has no arguments`


---

## \#getUserId - [Long](arguments#Long)
`This command is public`

The registered discord user id

`This command has no arguments`


---

## \#getUserMention - [String](arguments#String)
`This command is public`

The registered discord user mention (or null)

`This command has no arguments`


---

## \#getVacationTurnsElapsed - [int](arguments#int)
`This command is public`

Number of turns since entering Vacation Mode (VM)

`This command has no arguments`


---

## \#getVm_turns - [int](arguments#int)
`This command is public`

Number of turns in Vacation Mode (VM)

`This command has no arguments`


---

## \#getWarPolicy - [WarPolicy](arguments#WarPolicy)
`This command is public`

War policy

`This command has no arguments`


---

## \#getWarPolicyAbsoluteTurn - [long](arguments#long)
`This command is public`

The absolute turn the war policy change timer expires

`This command has no arguments`


---

## \#getWarPolicyTurns - [long](arguments#long)
`This command is public`

The number of turns until the war policy timer expires

`This command has no arguments`


---

## \#getWars_lost - [int](arguments#int)
`This command is public`

Total wars lost

`This command has no arguments`


---

## \#getWars_won - [int](arguments#int)
`This command is public`

Total wars won

`This command has no arguments`


---

## \#getWebUrl - [String](arguments#String)
`This command is public`

Markdown url to the bot's web page for the nation (instead of ingame page)

`This command has no arguments`


---

## \#hasAllPermission - [boolean](arguments#boolean)
`This command is public`

Check if the nation has all permissions

**Arguments:**

`<permissions>` - [Set&lt;AlliancePermission&gt;](arguments#setalliancepermission)
A comma separated list of In-game permission in an alliance

---

## \#hasAnyPermission - [boolean](arguments#boolean)
`This command is public`

Check if the nation has any permissions

**Arguments:**

`<permissions>` - [Set&lt;AlliancePermission&gt;](arguments#setalliancepermission)
A comma separated list of In-game permission in an alliance

---

## \#hasBoughtAircraftToday - [boolean](arguments#boolean)
`This command is public`

purchased aircraft today

`This command has no arguments`


---

## \#hasBoughtMissileToday - [boolean](arguments#boolean)
`This command is public`

purchased missiles today

`This command has no arguments`


---

## \#hasBoughtNukeToday - [boolean](arguments#boolean)
`This command is public`

purchased nuclear weapons today

`This command has no arguments`


---

## \#hasBoughtShipsToday - [boolean](arguments#boolean)
`This command is public`

purchased ships today

`This command has no arguments`


---

## \#hasBoughtSoldiersToday - [boolean](arguments#boolean)
`This command is public`

purchased soldiers today

`This command has no arguments`


---

## \#hasBoughtSpiesToday - [boolean](arguments#boolean)
`This command is public`

purchased spies today

`This command has no arguments`


---

## \#hasBoughtTanksToday - [boolean](arguments#boolean)
`This command is public`

purchased tanks today

`This command has no arguments`


---

## \#hasBounty - [boolean](arguments#boolean)
`This command is public`

Has any bounties placed on them to defeat them in war or detonate a nuke

`This command has no arguments`


---

## \#hasNukeBounty - [boolean](arguments#boolean)
`This command is public`

Has any bounties placed on them to detonate a nuke

`This command has no arguments`


---

## \#hasPermission - [boolean](arguments#boolean)
`This command is public`

Check if the nation has a permissions

**Arguments:**

`<permission>` - [AlliancePermission](arguments#alliancepermission)
In-game permission in an alliance

---

## \#hasPriorBan - [boolean](arguments#boolean)
`This command is public`

If this nation has a previous ban attached to their nation or discord id

`This command has no arguments`


---

## \#hasProject - [boolean](arguments#boolean)
`This command is public`

If the nation has a project

**Arguments:**

`<project>` - [Project](arguments#project)
A project name. Replace spaces with `_`. See: <https://politicsandwar.com/nation/projects/>

---

## \#hasProjects - [boolean](arguments#boolean)
`This command is public`

If the nation has all of the specified projects

**Arguments:**

`<projects>` - [Set&lt;Project&gt;](arguments#setproject)
A comma separated list of nation projects
`[any=false]` - [boolean](arguments#boolean)

---

## \#hasProvidedIdentity - [boolean](arguments#boolean)
`This command is public`

If the user has provided IRL identity verification to the game

`This command has no arguments`


---

## \#hasTreasure - [boolean](arguments#boolean)
`This command is public`

If the nation has the treasure

`This command has no arguments`


---

## \#hasUnitBuyToday - [boolean](arguments#boolean)
`This command is public`

If a unit was bought today

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name

---

## \#hasUnsetMil - [boolean](arguments#boolean)
`This command is public`

If they have undefined military values

`This command has no arguments`


---

## \#hasWarBounty - [boolean](arguments#boolean)
`This command is public`

Has any bounties placed on them to defeat them in war

`This command has no arguments`


---

## \#inactivity_streak - [int](arguments#int)
`This command is public`

Number of times since this nation's creation that they have been inactive for a specified number of days

**Arguments:**

`<daysInactive>` - [int](arguments#int)
A whole number
`<checkPastXDays>` - [long](arguments#long)

---

## \#infraAttackModifier - [double](arguments#double)
`This command is public`

The modifier for infra damage

**Arguments:**

`<type>` - [AttackType](arguments#attacktype)
An attack type

---

## \#infraDefendModifier - [double](arguments#double)
`This command is public`

The modifier for infra damage

**Arguments:**

`<type>` - [AttackType](arguments#attacktype)
An attack type

---

## \#infraValue - [double](arguments#double)
`This command is public`

Value of the infrastructure this nation has
Cost reduction policies are not included

`This command has no arguments`


---

## \#isAllianceColor - [boolean](arguments#boolean)
`This command is public`

If nation color matches the alliance color

`This command has no arguments`


---

## \#isAttackingEnemyOfCities - [boolean](arguments#boolean)
`This command is public`

If this nation has an offensive war against an enemy in the provided city range

**Arguments:**

`<minCities>` - [double](arguments#double)
A decimal number
`<maxCities>` - [double](arguments#double)

---

## \#isAttackingEnemyOfScore - [boolean](arguments#boolean)
`This command is public`

If this nation has an offensive war against an enemy in the provided score range

**Arguments:**

`<minScore>` - [double](arguments#double)
A decimal number
`<maxScore>` - [double](arguments#double)

---

## \#isBanEvading - [boolean](arguments#boolean)
`This command is public`

If this nation has a ban attached to their nation or discord id that has not expired

`This command has no arguments`


---

## \#isBeige - [boolean](arguments#boolean)
`This command is public`

If nation color is beige

`This command has no arguments`


---

## \#isBlitzkrieg - [boolean](arguments#boolean)
`This command is public`

Whether their war policy is blitzkrieg and within the first 12 turns of switching to it

`This command has no arguments`


---

## \#isBlockaded - [boolean](arguments#boolean)
`This command is public`

If blockaded by navy ships in-game

`This command has no arguments`


---

## \#isBlockader - [boolean](arguments#boolean)
`This command is public`

If blockading a nation in-game with navy ships

`This command has no arguments`


---

## \#isDefendingEnemyOfCities - [boolean](arguments#boolean)
`This command is public`

If this nation has a defensive war from an enemy in the provided city range

**Arguments:**

`<minCities>` - [double](arguments#double)
A decimal number
`<maxCities>` - [double](arguments#double)

---

## \#isEnemy - [boolean](arguments#boolean)
`This command is public`

If this nation is in the enemies coalition

`This command has no arguments`


---

## \#isEspionageAvailable - [boolean](arguments#boolean)
`This command is public`

If there are remaining espionage slots

`This command has no arguments`


---

## \#isEspionageFull - [boolean](arguments#boolean)
`This command is public`

If espionage slots are full

`This command has no arguments`


---

## \#isFightingActive - [boolean](arguments#boolean)
`This command is public`

If fighting a war against another active nation

`This command has no arguments`


---

## \#isFightingEnemyOfCities - [boolean](arguments#boolean)
`This command is public`

If this nation has an war with an enemy in the provided city range

**Arguments:**

`<minCities>` - [double](arguments#double)
A decimal number
`<maxCities>` - [double](arguments#double)

---

## \#isFightingEnemyOfScore - [boolean](arguments#boolean)
`This command is public`

If this nation has a war with an enemy in the provided score range

**Arguments:**

`<minScore>` - [double](arguments#double)
A decimal number
`<maxScore>` - [double](arguments#double)

---

## \#isGray - [boolean](arguments#boolean)
`This command is public`

If nation color is gray

`This command has no arguments`


---

## \#isIn - [boolean](arguments#boolean)
`This command is public`

If this nation is in a nation list

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## \#isInAllianceGuild - [boolean](arguments#boolean)
`This command is public`

If in the discord guild for their alliance

`This command has no arguments`


---

## \#isInMilcomGuild - [boolean](arguments#boolean)
`This command is public`

If in the milcom discord guild for their alliance

`This command has no arguments`


---

## \#isInSpyRange - [boolean](arguments#boolean)
`This command is public`

If a specified nation is within this nations espionage range

**Arguments:**

`<other>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## \#isInWarRange - [boolean](arguments#boolean)
`This command is public`

If this nation is in war declare range of the current attacking nation

`This command has no arguments`


---

## \#isMember - [boolean](arguments#boolean)
`This command is public`

If the nation is a member or above not in vacation mode

`This command has no arguments`


---

## \#isOnline - [boolean](arguments#boolean)
`This command is public`

If online ingame within 60m or currently online discord
Discord activity requires being registered with the bot

`This command has no arguments`


---

## \#isPowered - [boolean](arguments#boolean)
`This command is public`

Are any cities powered

`This command has no arguments`


---

## \#isReroll - [int](arguments#int)
`This command is public`

Returns self nation ID if the nation is a reroll, otherwise 0

`This command has no arguments`


---

## \#isTaxable - [boolean](arguments#boolean)
`This command is public`

If the nation is taxable

`This command has no arguments`


---

## \#isVerified - [boolean](arguments#boolean)
`This command is public`

If registered with this Bot

`This command has no arguments`


---

## \#landValue - [double](arguments#double)
`This command is public`

Value of the land this nation has
Cost reduction policies are not included

`This command has no arguments`


---

## \#lastActiveMs - [long](arguments#long)
`This command is public`

The time in epoch milliseconds when this nation was last active

`This command has no arguments`


---

## \#lastBankDeposit - [long](arguments#long)
`This command is public`

Unix timestamp when last deposited in a bank

`This command has no arguments`


---

## \#lastSelfWithdrawal - [long](arguments#long)
`This command is public`

Unix timestamp when they last withdrew from their own deposits

`This command has no arguments`


---

## \#login_daychange - [double](arguments#double)
`This command is public`

Decimal pct of times they login during UTC daychange

`This command has no arguments`


---

## \#lootModifier - [double](arguments#double)
`This command is public`

The modifier for loot given when they are defeated in war

`This command has no arguments`


---

## \#lootTotal - [double](arguments#double)
`This command is public`

Estimated loot value including aliance bank loot when defeated in a raid war based on last war loss or espionage

`This command has no arguments`


---

## \#looterModifier - [double](arguments#double)
`This command is public`

The modifier for loot given when they defeat an enemy in war

**Arguments:**

`<isGround>` - [boolean](arguments#boolean)

---

## \#lostInactiveWar - [boolean](arguments#boolean)
`This command is public`

If this nation is not daily active and lost their most recent war

`This command has no arguments`


---

## \#maxBountyValue - [double](arguments#double)
`This command is public`

Maximum total bounty placed on them of any type

`This command has no arguments`


---

## \#maxCityInfra - [double](arguments#double)
`This command is public`

The highest infra level in their cities

`This command has no arguments`


---

## \#maxCityLand - [double](arguments#double)
`This command is public`

The highest land level in their cities

`This command has no arguments`


---

## \#maxWarBountyValue - [double](arguments#double)
`This command is public`

Maximum total bounty placed on them of any war type

`This command has no arguments`


---

## \#militaryValue - [double](arguments#double)
`This command is public`

Total monetary value of military units

`This command has no arguments`


---

## \#minWarResistance - [int](arguments#int)
`This command is public`

Minimum resistance of self in current active wars

`This command has no arguments`


---

## \#minWarResistancePlusMap - [int](arguments#int)
`This command is public`

Minimum resistance of self in current active wars, assuming the enemy translates their MAP into ground/naval with guaranteed IT

`This command has no arguments`


---

## \#nukeBountyValue - [double](arguments#double)
`This command is public`

Sum of all nuke bounties placed on them

`This command has no arguments`


---

## \#ordinaryBountyValue - [double](arguments#double)
`This command is public`

Sum of all ordinary bounties placed on them

`This command has no arguments`


---

## \#passesAudit - [boolean](arguments#boolean)
If the nation passes an audit

**Arguments:**

`<audit>` - [AuditType](arguments#audittype)
An audit type

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## \#projectSlots - [int](arguments#int)
`This command is public`

Total project slots (used + unused)

`This command has no arguments`


---

## \#projectValue - [double](arguments#double)
`This command is public`

Value of the projects this nation has
Cost reduction policies are not included

`This command has no arguments`


---

## \#raidBountyValue - [double](arguments#double)
`This command is public`

Sum of all raid bounties placed on them

`This command has no arguments`


---

## \#revenue - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Daily revenue of a nation

**Arguments:**

`[turns]` - [Integer](arguments#integer)
A whole number
`[-c no_cities]` - [boolean](arguments#boolean)
`[-m no_military]` - [boolean](arguments#boolean)
`[-t no_trade_bonus]` - [boolean](arguments#boolean)
`[-b no_new_bonus]` - [boolean](arguments#boolean)
`[-f no_food]` - [boolean](arguments#boolean)
`[-p no_power]` - [boolean](arguments#boolean)
`[-r treasure_bonus]` - [Double](arguments#double)
A decimal number

---

## \#totalBountyValue - [double](arguments#double)
`This command is public`

Sum of all bounty values placed on them

`This command has no arguments`


---

## \#treasureDays - [long](arguments#long)
`This command is public`

How many days the treasure is in said nation

`This command has no arguments`


---

## \#unitValue - [double](arguments#double)
`This command is public`

Value of the military units this nation has
Cost reduction policies are not included

`This command has no arguments`


---