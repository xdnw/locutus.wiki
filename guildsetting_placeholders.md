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


## \#getCategory - [GuildSettingCategory](arguments#GuildSettingCategory)
`This command is public`

The setting category

`This command has no arguments`


---

## \#getCommandMention - [String](arguments#String)
`This command is public`

The setting command mention

`This command has no arguments`


---

## \#getKeyName - [String](arguments#String)
`This command is public`

The name of the setting type key

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

The name of the setting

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

## \#getTypeName - [String](arguments#String)
`This command is public`

The simple name of the setting class type

`This command has no arguments`


---

## \#getValue - [T](arguments#T)
The setting value

**Arguments:**

`[-d checkDelegate]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## \#getValueString - [String](arguments#String)
The human readable representation of the value

`This command has no arguments`


**Permission:**
- [Role(ADMIN)](permissions#role)

---

## \#hasInvalidValue - [boolean](arguments#boolean)
If the value is invalid

**Arguments:**

`[-d checkDelegate]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## \#hasValue - [boolean](arguments#boolean)
Does the setting have a value (even if invalid)

**Arguments:**

`[-d checkDelegate]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## \#help - [String](arguments#String)
`This command is public`

The setting usage instructions

`This command has no arguments`


---

## \#isChannelType - [boolean](arguments#boolean)
`This command is public`

Is this a channel setting

`This command has no arguments`


---

## \#name - [String](arguments#String)
`This command is public`

The setting name

`This command has no arguments`


---

## \#toString - [String](arguments#String)
`This command is public`

The setting name and help instructions

`This command has no arguments`


---