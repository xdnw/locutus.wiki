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


## \#getColor - [String](arguments#String)
`This command is public`

Hex Color of treaty

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

Get the name of the treaty.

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

## \#getStrength - [int](arguments#int)
`This command is public`

Get the numeric strength of the treaty

`This command has no arguments`


---

## \#isDefensive - [boolean](arguments#boolean)
`This command is public`

If this is a defensive treaty

`This command has no arguments`


---

## \#isMandatoryDefensive - [boolean](arguments#boolean)
`This command is public`

If this is a defensive treaty

`This command has no arguments`


---

## \#isOffensive - [boolean](arguments#boolean)
`This command is public`

If this is an offensive treaty

`This command has no arguments`


---