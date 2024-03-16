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


## \#canBuild - [boolean](arguments#boolean)
`This command is public`

If the given building can be built on this continent

**Arguments:**

`<building>` - [Building](arguments#building)

> A city building type


---

## \#getAverage - [double](arguments#double)
`This command is public`

Returns the total value of the given attribute per nation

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

## \#getBuildings - [Set\<Building\>](arguments#Set\<Building\>)
`This command is public`

Returns the buildings that are available on this continent

`This command has no arguments`


---

## \#getFoodRatio - [double](arguments#double)
`This command is public`

Returns the food production ratio for this continent (0.0 - 1.0)

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

Returns the name of the continent

`This command has no arguments`


---

## \#getNumNations - [int](arguments#int)
`This command is public`

Number of nations on this continent

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#getOrdinal - [int](arguments#int)
`This command is public`

The ordinal of this continent

`This command has no arguments`


---

## \#getRadIndex - [double](arguments#double)
`This command is public`

Returns the radiation index for this continent

`This command has no arguments`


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

## \#getResources - [List\<ResourceType\>](arguments#List\<ResourceType\>)
`This command is public`

The resources that are available on this continent

`This command has no arguments`


---

## \#getSeasonModifier - [double](arguments#double)
`This command is public`

Returns the season modifier for this continent

`This command has no arguments`


---

## \#getSeasonModifierDate - [double](arguments#double)
`This command is public`

Returns the season modifier for this continent at the given date

**Arguments:**

`<date>` - [long\[Timestamp\]](arguments#longtimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## \#getTotal - [double](arguments#double)
`This command is public`

Returns the total value of the given attribute for the nations

**Arguments:**

`<attribute>` - [NationAttributeDouble](arguments#nationattributedouble)

> A completed nation attribute that accepts no arguments and returns a number
> To get the attribute for an attribute with arguments, you must provide a value in brackets
> See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>

`[filter]` - [NationFilter](arguments#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#hasResource - [boolean](arguments#boolean)
`This command is public`

If this continent has the given resource

**Arguments:**

`<type>` - [ResourceType](arguments#resourcetype)

> The name of a resource


---

## \#isNorth - [boolean](arguments#boolean)
`This command is public`

If this continent is in the northern hemisphere

`This command has no arguments`


---