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

Date of ban

`This command has no arguments`


---

## \#getDiscordId - [long](arguments#long)
`This command is public`

Discord ID banned

`This command has no arguments`


---

## \#getEndDate - [long](arguments#long)
`This command is public`

Get the date this ban expires (epoch milliseconds)

`This command has no arguments`


---

## \#getExistingNation - [DBNation](arguments#DBNation)
`This command is public`

The existing nation (if any) that corresponds to this ban

`This command has no arguments`


---

## \#getNation_id - [int](arguments#int)
`This command is public`

Nation ID banned

`This command has no arguments`


---

## \#getReason - [String](arguments#String)
`This command is public`

Reason for ban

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

## \#getTimeRemaining - [long](arguments#long)
`This command is public`

Get time remaining on this ban (in milliseconds)

`This command has no arguments`


---

## \#hasExistingNation - [boolean](arguments#boolean)
`This command is public`

Nation or discord corresponds to existing nation

`This command has no arguments`


---

## \#isExpired - [boolean](arguments#boolean)
`This command is public`

Is this ban expired

`This command has no arguments`


---