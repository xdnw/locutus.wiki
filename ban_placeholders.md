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

### ban Selectors
- `BAN`: Ban ID
Example: `1234`
- `NATION`: Nation id, name, leader, url, user id or mention (see nation type)
Example: `189573`
- `*`: All bans


### Sheet Columns
A google sheet url with one of the following columns is accepted: `bans`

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