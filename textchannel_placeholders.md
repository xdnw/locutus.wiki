This page contains a list of functions that can be used as PLACEHOLDERS and FILTERS

### About Arguments
Some functions here may accept an argument. The brackets imply argument type, you do NOT include them when using the function.
 - `<arg>` - A required parameter
 - `[arg]` - An optional parameter
 - `<arg1|arg2>` - Multiple parameters options
 - `<arg=value>` - Default or suggested value
 - `[-f flag]` - A optional command argument flag

### About Placeholders
Placeholders in a text, such as in a spreadsheet or message, are replaced with actual values.

#### Examples:
- `{myFunction}`
- `{functionWithArgs(123)}`
- `{withNamedArgs(myArg: 123 otherArg: 456)}`
- `({conditional}?{ifTrue}:{ifFalse})`
- `9-({numericalFunction}+5)*3`

### About filters
Filters are used to modify a selection. i.e. When you are choosing which things to act upon or display, you use filters to narrow down the selection to ones that meet a certain requirement.
When the return type is a string, the filter can be compared using regex to the value.
When the return type is boolean (true/false), it will be resolved to either 1 or 0

#### Examples:
- `#myBoolean,#myOtherTrueFalseFunction`
- `(#myFunction=5||#myOtherFunction<10)`
- `#textFunction=abc123,#regexFunction=efg.*`
- `(#myFunction<(#myOtherFunction+5)`


### Operators
- TERNARY: `?`
- GREATER_EQUAL: `>=`
- GREATER: `>`
- LESS_EQUAL: `<=`
- LESS: `<`
- NOT_EQUAL: `!=`
- EQUAL: `=`
- PLUS: `+`
- MINUS: `-`
- MULTIPLY: `*`
- DIVIDE: `/`
- POWER: `^`

### textchannel Selectors
- `#CHANNEL`: Discord channel name
Example: `#general`
- `CHANNEL_ID`: Discord channel id
Example: `123456789012345678`
- `*`: All guild channels


### Sheet Columns
A google sheet url with one of the following columns is accepted: `channel`

---

# Placeholders

---


## \#canBotTalk - [boolean](arguments#boolean)
`No description provided`

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## \#canTalk - [boolean](arguments#boolean)
`No description provided`

**Arguments:**

`<user>` - [User](arguments#user)
A discord user mention, or if a nation name, id or url if they are registered

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## \#getCategoryPosition - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getGuild - [GuildDB](arguments#GuildDB)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getId - [long](arguments#long)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getJumpUrl - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getMembers - [Set\<UserWrapper\>](arguments#Set\<UserWrapper\>)
`No description provided`

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## \#getMention - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getPermission - [Boolean](arguments#Boolean)
`No description provided`

**Arguments:**

`<user>` - [User](arguments#user)
A discord user mention, or if a nation name, id or url if they are registered
`<permission>` - [Permission](arguments#permission)
A discord role permission

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## \#getPosition - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getRawPosition - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getResource - [double](arguments#double)
`This command is public`

Gets a resource amount from a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts
`<resource>` - [ResourceType](arguments#resourcetype)
The name of a resource

---

## \#getResourceValue - [double](arguments#double)
`This command is public`

Gets the total resource value for a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType,Double&gt;](arguments#mapresourcetypedouble)
A comma separated list of resources and their amounts

---

## \#getTopic - [String](arguments#String)
`No description provided`

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## \#isNSFW - [boolean](arguments#boolean)
`This command is public`

`No description provided`

`This command has no arguments`


---