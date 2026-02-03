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
A google sheet url with one of the following columns is accepted: `alliance`, `{id}`, `{name}`, `{getname}`, `{getid}`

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

## \#getAgeDays - [double](arguments#double)
`This command is public`

Days since the alliance was created (decimal)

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

## \#getAverageMMR - [double\[\]](arguments#double\[\])
`This command is public`

`No description provided`

**Arguments:**

`[update]` - [Boolean](arguments#boolean)

---

## \#getAverageMMRUnit - [double\[\]](arguments#double\[\])
`This command is public`

`No description provided`

`This command has no arguments`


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

## \#getColor - [NationColor](arguments#NationColor)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getCostConverted - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getCumulativeRevenue - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The cumulative revenue members have produced over the period, accounting for joins/leaves, radiation, city, building, policy, and project changes

**Arguments:**

`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getCumulativeRevenueValue - [double](arguments#double)
`This command is public`

The cumulative market value (current prices) of revenue members have produced over the period, accounting for joins/leaves, radiation, city, building, policy, and project changes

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

## \#getEffectiveSpending - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resources this alliance has spent on remaining members' cities over a period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getEffectiveSpendingValue - [double](arguments#double)
`This command is public`

The value the alliance has spent on remaining members' cities over a period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getEstimatedStockpile - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Estimated stockpile based on last loot info

`This command has no arguments`


---

## \#getEstimatedStockpileValue - [double](arguments#double)
`This command is public`

Estimated stockpile value based on last loot info

`This command has no arguments`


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

## \#getId - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getLoot - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Loot resources for a specific score

**Arguments:**

`<score>` - [double](arguments#double)
A decimal number

---

## \#getLootValue - [double](arguments#double)
`This command is public`

Loot value for a specific score

**Arguments:**

`<score>` - [double](arguments#double)
A decimal number

---

## \#getMarkdownUrl - [String](arguments#String)
`This command is public`

Get the markdown url of this alliance

`This command has no arguments`


---

## \#getMembershipChangeAssetCount - [int](arguments#int)
`This command is public`

The number of membership changes by reason
Nations can have multiple membership changes over a duration
- RECRUITED: 7d or less nation becomes member
- JOINED: Nation >7d becomes member
- LEFT: Nation is set to applicant, none, or leaves the alliance (does not include delete/vm)
- DELETED: nation deletes
- VM_LEFT: Nation goes into VM
- VM_RETURNED: Nation leaves VM

**Arguments:**

`<reasons>` - [Set&lt;MembershipChangeReason&gt;](arguments#setmembershipchangereason)
A comma separated list of alliance membership change reasons
`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getMembershipChangeAssetRss - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resource value of the specified assets associated with the provided membership change reasons
Nations can have multiple membership changes over a duration
- RECRUITED: 7d or less nation becomes member
- JOINED: Nation >7d becomes member
- LEFT: Nation is set to applicant, none, or leaves the alliance (does not include delete/vm)
- DELETED: nation deletes
- VM_LEFT: Nation goes into VM
- VM_RETURNED: Nation leaves VM

**Arguments:**

`<reasons>` - [Set&lt;MembershipChangeReason&gt;](arguments#setmembershipchangereason)
A comma separated list of alliance membership change reasons
`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getMembershipChangeAssetValue - [double](arguments#double)
`This command is public`

The market value of the specified assets associated with the provided membership change reasons
Nations can have multiple membership changes over a duration
- RECRUITED: 7d or less nation becomes member
- JOINED: Nation >7d becomes member
- LEFT: Nation is set to applicant, none, or leaves the alliance (does not include delete/vm)
- DELETED: nation deletes
- VM_LEFT: Nation goes into VM
- VM_RETURNED: Nation leaves VM

**Arguments:**

`<reasons>` - [Set&lt;MembershipChangeReason&gt;](arguments#setmembershipchangereason)
A comma separated list of alliance membership change reasons
`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getMembershipChangesByReason - [int](arguments#int)
`This command is public`

The number of membership changes by reason
Nations can have multiple membership changes over a duration
- RECRUITED: 7d or less nation becomes member
- JOINED: Nation >7d becomes member
- LEFT: Nation is set to applicant, none, or leaves the alliance (does not include delete/vm)
- DELETED: nation deletes
- VM_LEFT: Nation goes into VM
- VM_RETURNED: Nation leaves VM

**Arguments:**

`<reasons>` - [Set&lt;MembershipChangeReason&gt;](arguments#setmembershipchangereason)
A comma separated list of alliance membership change reasons
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getMetricAt - [double](arguments#double)
`This command is public`

Get value of an alliance metric at a date

**Arguments:**

`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`[date]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## \#getMetricsGraph - [Map\<String,Object\>](arguments#Map\<String,Object\>)
`This command is public`

`No description provided`

**Arguments:**

`<metrics>` - [Set&lt;AllianceMetric&gt;](arguments#setalliancemetric)
A comma separated list of alliance metrics
`[start]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getMilitarizationGraph - [Map\<String,Object\>](arguments#Map\<String,Object\>)
`This command is public`

`No description provided`

**Arguments:**

`[start]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getName - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getNetAsset - [int](arguments#int)
`This command is public`

The net change in an asset count for members over a period

**Arguments:**

`<asset>` - [GrowthAsset](arguments#growthasset)
A Growth Asset (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getNetAssetValue - [double](arguments#double)
`This command is public`

The net change in an asset value for members over a period

**Arguments:**

`<asset>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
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

## \#getRank - [int](arguments#int)
`This command is public`

Rank by score

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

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

## \#getSheetUrl - [String](arguments#String)
`This command is public`

Google sheet named url

`This command has no arguments`


---

## \#getSpending - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The resources this alliance has spent on member cities over a period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

---

## \#getSpendingValue - [double](arguments#double)
`This command is public`

The value the alliance has spent on member cities over a period

**Arguments:**

`<assets>` - [Set&lt;GrowthAsset&gt;](arguments#setgrowthasset)
A comma separated list of Growth Assets (cities, projects, infra, land)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)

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

## \#getWebUrl - [String](arguments#String)
`This command is public`

Markdown url to the bot's web page for the nation (instead of ingame page)

`This command has no arguments`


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