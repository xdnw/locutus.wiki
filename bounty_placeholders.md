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


## \#getAmount - [long](arguments#long)
`This command is public`

The amount of the bounty

`This command has no arguments`


---

## \#getDate - [long](arguments#long)
`This command is public`

Get the date this bounty was posted (epoch milliseconds)

`This command has no arguments`


---

## \#getId - [int](arguments#int)
`This command is public`

Get the id of this bounty

`This command has no arguments`


---

## \#getNation - [DBNation](arguments#DBNation)
`This command is public`

Get the nation this bounty is for

`This command has no arguments`


---

## \#getNationId - [int](arguments#int)
`This command is public`

Get the nation id of the bounty

`This command has no arguments`


---

## \#getPostedBy - [int](arguments#int)
`This command is public`

The nation id posting the bounty (if any)

`This command has no arguments`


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

## \#getType - [WarType](arguments#WarType)
`This command is public`

The type of bounty

`This command has no arguments`


---

## \#toLineString - [String](arguments#String)
`This command is public`

String of the bounty type and amount

`This command has no arguments`


---