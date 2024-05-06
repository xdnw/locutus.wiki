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

Count the number of nations in this tax bracket

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getAlliance - [DBAlliance](arguments#DBAlliance)
`This command is public`

The alliance object for this bracket

`This command has no arguments`


---

## \#getAlliance_id - [int](arguments#int)
`This command is public`

The alliance id this bracket belongs to, else 0

`This command has no arguments`


---

## \#getId - [int](arguments#int)
`This command is public`

Id of the tax bracket

`This command has no arguments`


---

## \#getMoneyRate - [int](arguments#int)
`This command is public`

Money tax rate

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

The name of this tax bracket

`This command has no arguments`


---

## \#getNationList - [NationList](arguments#NationList)
`This command is public`

The list of nations currently in this bracket

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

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

## \#getRssRate - [int](arguments#int)
`This command is public`

Resource tax rate

`This command has no arguments`


---

## \#getTaxRate - [TaxRate](arguments#TaxRate)
`This command is public`

Tax rate object

`This command has no arguments`


---

## \#getUrl - [String](arguments#String)
`This command is public`

Url of this tax bracket in-game

`This command has no arguments`


---