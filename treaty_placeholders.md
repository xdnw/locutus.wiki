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


## \#getDate - [long](arguments#long)
`This command is public`

Date this treaty was signed

`This command has no arguments`


---

## \#getEndTime - [long](arguments#long)
`This command is public`

Timestamp the treaty ends

`This command has no arguments`


---

## \#getFrom - [DBAlliance](arguments#DBAlliance)
`This command is public`

Get the alliance that sent this treaty

`This command has no arguments`


---

## \#getFromId - [int](arguments#int)
`This command is public`

id of the alliance that sent this treaty

`This command has no arguments`


---

## \#getId - [int](arguments#int)
`This command is public`

id of this treaty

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

## \#getTo - [DBAlliance](arguments#DBAlliance)
`This command is public`

Get the alliance that received this treaty

`This command has no arguments`


---

## \#getToId - [int](arguments#int)
`This command is public`

id of the alliance that received this treaty

`This command has no arguments`


---

## \#getTurnEnds - [long](arguments#long)
`This command is public`

Absolute turns (since unix epoch) this treaty ends

`This command has no arguments`


---

## \#getTurnsRemaining - [int](arguments#int)
`This command is public`

Number of turns until this treaty ends

`This command has no arguments`


---

## \#getType - [TreatyType](arguments#TreatyType)
`This command is public`

Type of this treaty

`This command has no arguments`


---

## \#isAlliance - [boolean](arguments#boolean)
`This command is public`

If this treaty is between the given alliances

**Arguments:**

`<fromOrTo>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

---

## \#isPending - [boolean](arguments#boolean)
`This command is public`

If this treaty is pending approval

`This command has no arguments`


---

## \#toLineString - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---