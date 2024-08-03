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


## \#getNotifcationChannel - [TextChannel](arguments#TextChannel)
`This command is public`

`No description provided`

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