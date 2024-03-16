## Placeholder Syntax

 - `<arg>` - A required parameter

 - `[arg]` - An optional parameter

 - `<arg1|arg2>` - Multiple parameters options

 - `<arg=value>` - Default or suggested value

 - `[-f flag]` - A optional command argument flag


## Example discord usage

For placeholders `{getLand}`

For filters `#getLand>30`

Use round brackets for arguments `#myFunction(123)`

---

# Placeholders

---


## \#countNations - [int](arguments#int)
`This command is public`

Count of nations in alliance matching a filter

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#exponentialCityStrength - [double](arguments#double)
`This command is public`

`No description provided`

**Arguments:**

`[power]` - [Double](arguments#double)

> A decimal number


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

> A completed nation attribute that accepts no arguments and returns a number
> To get the attribute for an attribute with arguments, you must provide a value in brackets
> See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>

`[filter]` - [NationFilter](arguments#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#getAveragePer - [double](arguments#double)
`This command is public`

Returns the average value of the given attribute per another attribute (such as cities)

**Arguments:**

`<attribute>` - [NationAttributeDouble](arguments#nationattributedouble)

> A completed nation attribute that accepts no arguments and returns a number
> To get the attribute for an attribute with arguments, you must provide a value in brackets
> See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>

`<per>` - [NationAttributeDouble](arguments#nationattributedouble)

`[filter]` - [NationFilter](arguments#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#getColor - [NationColor](arguments#NationColor)
`This command is public`

`No description provided`

`This command has no arguments`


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

## \#getName - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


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

> A whole number


---

## \#getRank - [int](arguments#int)
`This command is public`

Rank by score

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#getResource - [double](arguments#double)
`This command is public`

Gets a resource amount from a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)

> A comma separated list of resources and their amounts

`<resource>` - [ResourceType](arguments#resourcetype)

> The name of a resource


---

## \#getResourceValue - [double](arguments#double)
`This command is public`

Gets the total resource value for a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)

> A comma separated list of resources and their amounts


---

## \#getRevenue - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Revenue of taxable alliance members

`This command has no arguments`


---

## \#getScore - [double](arguments#double)
`This command is public`

`No description provided`

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#getTotal - [double](arguments#double)
`This command is public`

Sum of nation attribute for specific nations in alliance

**Arguments:**

`<attribute>` - [NationAttributeDouble](arguments#nationattributedouble)

> A completed nation attribute that accepts no arguments and returns a number
> To get the attribute for an attribute with arguments, you must provide a value in brackets
> See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>

`[filter]` - [NationFilter](arguments#nationfilter)

> A comma separated list of filters (can include nations and alliances)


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

> An alliance name id or url


---

## \#getTreatyType - [TreatyType](arguments#TreatyType)
`This command is public`

Get the treaty type with another alliance

**Arguments:**

`<alliance>` - [DBAlliance](arguments#dballiance)

> An alliance name id or url


---

## \#getUrl - [String](arguments#String)
`This command is public`

Get the alliance's in-game link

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

> A comma separated list of alliances


---