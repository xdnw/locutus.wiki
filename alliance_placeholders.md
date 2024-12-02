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

### alliance Selectors
- `aa:ALLIANCE_NAME`: A qualified alliance name
Example: `aa:Rose`
- `alliance:ALLIANCE_NAME`: A qualified alliance name
Example: `alliance:Eclipse`
- `alliance/id=ALLIANCE_ID`: An alliance url
Example: `alliance/id=790`
- `ALLIANCE_ID`: An alliance id
Example: `790`
- `coalition:COALITION`: A qualified coalition name
Example: `coalition:allies`
- `~COALITION`: A coalition name
Example: `~enemies`
- `*`: All alliances


### Sheet Columns
A google sheet url with one of the following columns is accepted: `{getname}`, `{id}`, `alliance`, `{name}`, `{getid}`

---

# Placeholders

---


## \#countMembers - [int](arguments#int)
`This command is public`

Number of members, not including VM

`This command has no arguments`


---

## \#countNations - [int](arguments#int)
`This command is public`

Count of nations in alliance matching a filter

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#exponentialCityStrength - [double](arguments#double)
`This command is public`

`No description provided`

**Arguments:**

`[power]` - [Double](arguments#double)
A decimal number

---

## \#getAcronym - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAlliance_id - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAverage - [double](arguments#double)
`This command is public`

Average of nation attribute for specific nations in alliance

**Arguments:**

`<attribute>` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getAveragePer - [double](arguments#double)
`This command is public`

Returns the average value of the given attribute per another attribute (such as cities)

**Arguments:**

`<attribute>` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
`<per>` - [NationAttributeDouble](arguments#nationattributedouble)
`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getBoughtAssetCount - [int](arguments#int)
`This command is public`

The number of the specified assets bought for members in this alliance over the period, regardless of leaving

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getCities - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getCitySpending - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resources this alliance has spent on member cities over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getCitySpendingValue - [double](arguments#double)
`This command is public`

The value the alliance has spent on member cities over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getColor - [NationColor](arguments#NationColor)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getCumulativeRevenue - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The cumulative revenue members have produced over the period, accounting for joins/leaves, city, building, policy, and project changes

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getCumulativeRevenueValue - [double](arguments#double)
`This command is public`

The cumulative market value (current prices) of revenue members have produced over the period, accounting for joins/leaves, city, building, policy, and project changes

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getDateCreated - [long](arguments#long)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDeleted - [int](arguments#int)
`This command is public`

The number of alliance members who have deleted, regardless of other leave/joins over the period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getDeletedAssetCount - [int](arguments#int)
`This command is public`

The number of the specified assets of the alliance members who have deleted, regardless of other leave/joins over the period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getDeletedCost - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resource cost of the specified assets of the alliance members who have deleted, regardless of other leave/joins over the period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getDeletedCostValue - [double](arguments#double)
`This command is public`

The market value of the specified assets of the alliance members who have deleted, regardless of other leave/joins over the period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getDiscord_link - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getEffectiveBoughtAssetCount - [int](arguments#int)
`This command is public`

The number of the specified assets bought for remaining members in this alliance over the period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getEffectiveCitySpending - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resources this alliance has spent on remaining members' cities over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getEffectiveCitySpendingValue - [double](arguments#double)
`This command is public`

The value the alliance has spent on remaining members' cities over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getEffectiveGrowthSpending - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resources this alliance has spent on remaining members' cities, projects, land and infra over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getEffectiveGrowthSpendingValue - [double](arguments#double)
`This command is public`

The value the alliance has spent on remaining members' cities, projects, land and infra over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getEffectiveInfraSpending - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resources this alliance has spent on remaining members' infra over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getEffectiveInfraSpendingValue - [double](arguments#double)
`This command is public`

The value the alliance has spent on remaining members' infra over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getEffectiveLandSpending - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resources this alliance has spent on remaining members' land over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getEffectiveLandSpendingValue - [double](arguments#double)
`This command is public`

The value the alliance has spent on remaining members' land over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getEffectiveProjectSpending - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resources this alliance has spent on remaining members' projects over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getEffectiveProjectSpendingValue - [double](arguments#double)
`This command is public`

The value the alliance has spent on remaining members' projects over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getFlag - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getForum_link - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getGrowthSpending - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resources this alliance has spent on member cities, projects, land and infra over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getGrowthSpendingValue - [double](arguments#double)
`This command is public`

The value the alliance has spent on member cities, projects, land and infra over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getId - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getInfraSpending - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resources this alliance has spent on member infra over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getInfraSpendingValue - [double](arguments#double)
`This command is public`

The value the alliance has spent on member infra over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getJoins - [int](arguments#int)
`This command is public`

The number of nations which have joined the alliance over the period, regardless of leaving

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getJoinsAssetCount - [int](arguments#int)
`This command is public`

The number of the specified assets of the nations which have joined the alliance over the period, regardless of leaving

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getJoinsCost - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resource cost of the specified assets of the nations which have joined the alliance over the period, regardless of leaving

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getJoinsCostValue - [double](arguments#double)
`This command is public`

The market value of the specified assets of the nations which have joined the alliance over the period, regardless of leaving

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getLandSpending - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resources this alliance has spent on member land over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getLandSpendingValue - [double](arguments#double)
`This command is public`

The value the alliance has spent on member land over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getLeft - [int](arguments#int)
`This command is public`

The number of members which have left the alliance over the period, regardless of rejoining. Does not include VM or deletion

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getLeftAssetCount - [int](arguments#int)
`This command is public`

The number of the specified assets of the members which have left the alliance over the period, regardless of rejoining. Does not include VM or deletion

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getLeftCost - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resource cost of the specified assets of the members which have left the alliance over the period, regardless of rejoining. Does not include VM or deletion

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getLeftCostValue - [double](arguments#double)
`This command is public`

The market value of the specified assets of the members which have left the alliance over the period, regardless of rejoining. Does not include VM or deletion

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getMarkdownUrl - [String](arguments#String)
`This command is public`

Get the markdown url of this alliance

`This command has no arguments`


---

## \#getMetricAt - [double](arguments#double)
`This command is public`

Get value of an alliance metric at a date

**Arguments:**

`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`<date>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## \#getName - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getNetAssetChange - [int](arguments#int)
`This command is public`

The net change in an asset count for members over a period

**Arguments:**

`<asset>` - [GrowthAsset](arguments#growthasset)
A Growth Asset (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getNetAssetValueChange - [double](arguments#double)
`This command is public`

The net change in an asset value for members over a period

**Arguments:**

`<asset>` - [GrowthAsset](arguments#growthasset)
A Growth Asset (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getNetMembersAcquired - [int](arguments#int)
`This command is public`

The number of members which have joined and remained in the alliance over the period (all sources)

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getNumTreasures - [int](arguments#int)
`This command is public`

Number of treasures in the alliance

`This command has no arguments`


---

## \#getNumWarsSince - [int](arguments#int)
`This command is public`

Number of offensive and defensive wars since date

**Arguments:**

`<date>` - [long](arguments#long)
A whole number

---

## \#getPoached - [int](arguments#int)
`This command is public`

The number of non new nations which have joined this alliance, regardless of leaving

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getPoachedAssetCount - [int](arguments#int)
`This command is public`

The number of the specified assets of the non new nations (>7d) which have joined this alliance over the period, regardless of leaving

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getPoachedCost - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resource cost of the specified assets of the non new nations (>7d) which have joined this alliance over the period, regardless of leaving

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getPoachedCostValue - [double](arguments#double)
`This command is public`

The market value of the specified assets of the non new nations (>7d) which have joined this alliance over the period, regardless of leaving

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getProjectSpending - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resources this alliance has spent on member projects over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getProjectSpendingValue - [double](arguments#double)
`This command is public`

The value the alliance has spent on member projects over a period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getRank - [int](arguments#int)
`This command is public`

Rank by score

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getRecruited - [int](arguments#int)
`This command is public`

The number of new nations (<7d) which have joined the alliance over the period, regardless of leaving

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getRecruitedAssetCount - [int](arguments#int)
`This command is public`

The number of the specified assets of the new nations (<7d) which have joined the alliance over the period, regardless of leaving

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getRecruitedCost - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resource cost of the specified assets of the new nations (<7d) which have joined the alliance over the period, regardless of leaving

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getRecruitedCostValue - [double](arguments#double)
`This command is public`

The market value of the specified assets of the new nations (<7d) which have joined the alliance over the period, regardless of leaving

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getResource - [double](arguments#double)
`This command is public`

Gets a resource amount from a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)
A comma separated list of resources and their amounts
`<resource>` - [ResourceType](arguments#resourcetype)
The name of a resource

---

## \#getResourceValue - [double](arguments#double)
`This command is public`

Gets the total resource value for a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)
A comma separated list of resources and their amounts

---

## \#getRevenue - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Revenue of taxable alliance members

`This command has no arguments`


---

## \#getRevenueConverted - [double](arguments#double)
`This command is public`

Market value of alliance revenue of taxable member nations

`This command has no arguments`


---

## \#getScore - [double](arguments#double)
`This command is public`

`No description provided`

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getTotal - [double](arguments#double)
`This command is public`

Sum of nation attribute for specific nations in alliance

**Arguments:**

`<attribute>` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>
`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getTreasureBonus - [double](arguments#double)
`This command is public`

Treasure bonus (decimal percent between 0-1)

`This command has no arguments`


---

## \#getTreatiedAllies - [Set\<DBAlliance\>](arguments#Set\<DBAlliance\>)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getTreatyOrdinal - [int](arguments#int)
`This command is public`

Get the treaty level number with another alliance
0 = No Treaty1 = PIAT2 = NAP3 = NPT4 = ODP5 = ODOAP6 = PROTECTORATE7 = MDP8 = MDOAP

**Arguments:**

`<alliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url

---

## \#getTreatyType - [TreatyType](arguments#TreatyType)
`This command is public`

Get the treaty type with another alliance

**Arguments:**

`<alliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url

---

## \#getUrl - [String](arguments#String)
`This command is public`

Get the alliance's in-game link

`This command has no arguments`


---

## \#getVmEnded - [int](arguments#int)
`This command is public`

The number of alliance members who have ended their VM, regardless of other leave/joins over the period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getVm_EndedAssetCount - [int](arguments#int)
`This command is public`

The number of the specified assets of the alliance members who have ended their VM, regardless of other leave/joins over the period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getVm_EndedCost - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resource cost of the specified assets of the alliance members who have ended their VM, regardless of other leave/joins over the period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getVm_EndedCostValue - [double](arguments#double)
`This command is public`

The market value of the specified assets of the alliance members who have ended their VM, regardless of other leave/joins over the period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getVm_Entered - [int](arguments#int)
`This command is public`

The number of alliance members who have entered VM, regardless of other leave/joins over the period

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getVm_EnteredAssetCount - [int](arguments#int)
`This command is public`

The number of the specified assets of the alliance members who have entered VM, regardless of other leave/joins over the period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getVm_EnteredCost - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resource cost of the specified assets of the alliance members who have entered VM, regardless of other leave/joins over the period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getVm_EnteredCostValue - [double](arguments#double)
`This command is public`

The market value of the specified assets of the alliance members who have entered VM, regardless of other leave/joins over the period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getWiki_link - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#hasDefensiveTreaty - [boolean](arguments#boolean)
`This command is public`

Is allied with another alliance

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

---