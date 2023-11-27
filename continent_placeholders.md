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


## \#canBuild
`This command is public`

If the given building can be built on this continent

**Arguments:**

`<building>` - [Building](https://t.ly/maKT#building)

> A city building type


---

## \#getAverage
`This command is public`

Returns the total value of the given attribute per nation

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

## \#getBuildings
`This command is public`

Returns the buildings that are available on this continent

`This command has no arguments`


---

## \#getFoodRatio
`This command is public`

Returns the food production ratio for this continent (0.0 - 1.0)

`This command has no arguments`


---

## \#getName
`This command is public`

Returns the name of the continent

`This command has no arguments`


---

## \#getNumNations
`This command is public`

Number of nations on this continent

**Arguments:**

`[filter]` - [NationFilter](https://t.ly/maKT#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#getRadIndex
`This command is public`

Returns the radiation index for this continent

`This command has no arguments`


---

## \#getResources
`This command is public`

The resources that are available on this continent

`This command has no arguments`


---

## \#getSeasonModifier
`This command is public`

Returns the season modifier for this continent

`This command has no arguments`


---

## \#getSeasonModifierDate
`This command is public`

Returns the season modifier for this continent at the given date

**Arguments:**

`<date>` - [long\[Timestamp\]](https://t.ly/maKT#longtimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date


---

## \#getTotal
`This command is public`

Returns the total value of the given attribute for the nations

**Arguments:**

`<attribute>` - [NationAttributeDouble](https://t.ly/maKT#nationattributedouble)

> A completed nation attribute that accepts no arguments and returns a number
> To get the attribute for an attribute with arguments, you must provide a value in brackets
> See: <https://github.com/xdnw/locutus/wiki/nation_placeholders>

`[filter]` - [NationFilter](https://t.ly/maKT#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---

## \#hasResource
`This command is public`

If this continent has the given resource

**Arguments:**

`<type>` - [ResourceType](https://t.ly/maKT#resourcetype)

> The name of a resource


---

## \#isNorth
`This command is public`

If this continent is in the northern hemisphere

`This command has no arguments`


---