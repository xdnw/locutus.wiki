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


## \#getName - [String](arguments#String)
`This command is public`

Get the name of the color.

`This command has no arguments`


---

## \#getNumNations - [int](arguments#int)
`This command is public`

Get the number of nations on this color.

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

## \#getTurnBonus - [int](arguments#int)
`This command is public`

Get the bonus turn income for nations on this color.

`This command has no arguments`


---

## \#getVotedName - [String](arguments#String)
`This command is public`

Get the name of the color that was voted by nations.

`This command has no arguments`


---

## \#isTaxable - [boolean](arguments#boolean)
`This command is public`

If this is a taxable color

`This command has no arguments`


---