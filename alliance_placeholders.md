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


## \#countNations
`This command is public`

Count of nations in alliance matching a filter

**Arguments:**

`[filter]` - [NationFilter](https://t.ly/maKT#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#exponentialCityStrength
`This command is public`

`No description provided`

**Arguments:**

`[power]` - [Double](https://t.ly/maKT#double)

> A decimal number


---

## \#getAcronym
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAlliance_id
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAverage
`This command is public`

Average of nation attribute for specific nations in alliance

**Arguments:**

`<attribute>` - [NationAttributeDouble](https://t.ly/maKT#nationattributedouble)

> A completed nation attribute that accepts no arguments and returns a number
> To get the attribute for an attribute with arguments, you must provide a value in brackets
> See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>

`[filter]` - [NationFilter](https://t.ly/maKT#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#getAveragePer
`This command is public`

Returns the average value of the given attribute per another attribute (such as cities)

**Arguments:**

`<attribute>` - [NationAttributeDouble](https://t.ly/maKT#nationattributedouble)

> A completed nation attribute that accepts no arguments and returns a number
> To get the attribute for an attribute with arguments, you must provide a value in brackets
> See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>

`<per>` - [NationAttributeDouble](https://t.ly/maKT#nationattributedouble)

`[filter]` - [NationFilter](https://t.ly/maKT#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#getColor
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDateCreated
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDiscord_link
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getFlag
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getForum_link
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getId
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getName
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getNumTreasures
`This command is public`

Number of treasures in the alliance

`This command has no arguments`


---

## \#getNumWarsSince
`This command is public`

Number of offensive and defensive wars since date

**Arguments:**

`<date>` - [long](https://t.ly/maKT#long)

> A whole number


---

## \#getRank
`This command is public`

Rank by score

**Arguments:**

`[filter]` - [NationFilter](https://t.ly/maKT#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#getResource
`This command is public`

Gets a resource amount from a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](https://t.ly/maKT#mapresourcetype-double)

> A comma separated list of resources and their amounts

`<resource>` - [ResourceType](https://t.ly/maKT#resourcetype)

> The name of a resource


---

## \#getResourceValue
`This command is public`

Gets the total resource value for a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](https://t.ly/maKT#mapresourcetype-double)

> A comma separated list of resources and their amounts


---

## \#getRevenue
`This command is public`

Revenue of taxable alliance members

`This command has no arguments`


---

## \#getScore
`This command is public`

`No description provided`

**Arguments:**

`[filter]` - [NationFilter](https://t.ly/maKT#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#getTotal
`This command is public`

Sum of nation attribute for specific nations in alliance

**Arguments:**

`<attribute>` - [NationAttributeDouble](https://t.ly/maKT#nationattributedouble)

> A completed nation attribute that accepts no arguments and returns a number
> To get the attribute for an attribute with arguments, you must provide a value in brackets
> See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>

`[filter]` - [NationFilter](https://t.ly/maKT#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#getTreasureBonus
`This command is public`

Treasure bonus (decimal percent between 0-1)

`This command has no arguments`


---

## \#getTreatiedAllies
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getTreatyOrdinal
`This command is public`

Get the treaty level number with another alliance
0 = No Treaty1 = PIAT2 = NAP3 = NPT4 = ODP5 = ODOAP6 = PROTECTORATE7 = MDP8 = MDOAP

**Arguments:**

`<alliance>` - [DBAlliance](https://t.ly/maKT#dballiance)

> An alliance name id or url


---

## \#getTreatyType
`This command is public`

Get the treaty type with another alliance

**Arguments:**

`<alliance>` - [DBAlliance](https://t.ly/maKT#dballiance)

> An alliance name id or url


---

## \#getWiki_link
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#hasDefensiveTreaty
`This command is public`

Is allied with another alliance

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](https://t.ly/maKT#setdballiance)

> A comma separated list of alliances


---