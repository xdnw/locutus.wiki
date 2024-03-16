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


## \#getEmoji - [String](arguments#String)
`This command is public`

Audit emoji

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

Name of the audit

`This command has no arguments`


---

## \#getRequired - [AuditType](arguments#AuditType)
`This command is public`

The required audit, or null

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

## \#getSeverity - [AuditSeverity](arguments#AuditSeverity)
`This command is public`

Audit severity

`This command has no arguments`


---