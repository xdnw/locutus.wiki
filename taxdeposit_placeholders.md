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


## \#getAlliance - [DBAlliance](arguments#DBAlliance)
`This command is public`

The alliance class for this tax record

`This command has no arguments`


---

## \#getAllianceId - [int](arguments#int)
`This command is public`

The alliance id of the tax deposit

`This command has no arguments`


---

## \#getAllianceInfo - [String](arguments#String)
`This command is public`

Get an attribute for the alliance of this tax record

**Arguments:**

`<allianceFunction>` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)

> <https://github.com/xdnw/locutus/wiki/alliance_placeholders>


---

## \#getAmount - [double](arguments#double)
`This command is public`

Get the amount of a resource for this tax record

**Arguments:**

`<type>` - [ResourceType](arguments#resourcetype)

> The name of a resource


---

## \#getDateMs - [long](arguments#long)
`This command is public`

Get the date as unix timestamp in milliseconds

`This command has no arguments`


---

## \#getDateStr - [String](arguments#String)
`This command is public`

Get the date formatted as dd/mm/yyyy hh

`This command has no arguments`


---

## \#getId - [int](arguments#int)
`This command is public`

Get id of the tax record

`This command has no arguments`


---

## \#getInternalMoneyRate - [int](arguments#int)
`This command is public`

Get the internal money rate

`This command has no arguments`


---

## \#getInternalResourceRate - [int](arguments#int)
`This command is public`

Get the internal resource rate

`This command has no arguments`


---

## \#getMarketValue - [double](arguments#double)
`This command is public`

Get market value of tax record

`This command has no arguments`


---

## \#getMoneyRate - [int](arguments#int)
`This command is public`

Get the money rate

`This command has no arguments`


---

## \#getNation - [DBNation](arguments#DBNation)
`This command is public`

The nation class for this tax record

`This command has no arguments`


---

## \#getNationId - [int](arguments#int)
`This command is public`

Get the nation ID

`This command has no arguments`


---

## \#getNationInfo - [String](arguments#String)
`This command is public`

Get an attribute for the nation of this tax record

**Arguments:**

`<nationFunction>` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)

> `/help find_nation_placeholder`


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

## \#getResourceRate - [int](arguments#int)
`This command is public`

Get the resource rate

`This command has no arguments`


---

## \#getResourceValue - [double](arguments#double)
`This command is public`

Gets the total resource value for a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)

> A comma separated list of resources and their amounts


---

## \#getResourcesArray - [double\[\]](arguments#double\[\])
`This command is public`

Get the resources array

`This command has no arguments`


---

## \#getResourcesJson - [String](arguments#String)
`This command is public`

Get the resources json

`This command has no arguments`


---

## \#getResourcesMap - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Get the resources map

`This command has no arguments`


---

## \#getTaxId - [int](arguments#int)
`This command is public`

Get the tax ID

`This command has no arguments`


---

## \#getTurnsOld - [long](arguments#long)
`This command is public`

The number of turns ago this tax deposit was made

`This command has no arguments`


---