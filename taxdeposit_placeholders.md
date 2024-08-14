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

### taxdeposit Selectors
- `TAX_ID`: Tax record ID
Example: `12345`
- `TAX_URL`: Tax URL
Example: `/tax/id=12345`
- `NATION`: Nation name, id, leader, url, user id or mention (see nation type) - if in this guild's alliance
Example: `Borg`
- `ALLIANCE`: Alliance id, name, url or mention (see alliance type) - if in this guild
Example: `AA:Rose`
- `*`: All tax records with the guild


### Sheet Columns
A google sheet url with one of the following columns is accepted: `id`, `tax_id`, `nation`

---

# Placeholders

---


## \#getAlliance - [DBAlliance](arguments#DBAlliance)
`This command is public`

The alliance class for this tax record

`This command has no arguments`


---

## \#getAllianceId - [int](arguments#int)
`This command is public`

The alliance id of the tax deposit

`This command has no arguments`


---

## \#getAllianceInfo - [String](arguments#String)
`This command is public`

Get an attribute for the alliance of this tax record

**Arguments:**

`<allianceFunction>` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
<https://github.com/xdnw/locutus/wiki/alliance_placeholders>

---

## \#getAmount - [double](arguments#double)
`This command is public`

Get the amount of a resource for this tax record

**Arguments:**

`<type>` - [ResourceType](arguments#resourcetype)
The name of a resource

---

## \#getDateMs - [long](arguments#long)
`This command is public`

Get the date as unix timestamp in milliseconds

`This command has no arguments`


---

## \#getDateStr - [String](arguments#String)
`This command is public`

Get the date formatted as dd/mm/yyyy hh

`This command has no arguments`


---

## \#getId - [int](arguments#int)
`This command is public`

Get id of the tax record

`This command has no arguments`


---

## \#getInternalMoneyRate - [int](arguments#int)
`This command is public`

Get the internal money rate

`This command has no arguments`


---

## \#getInternalResourceRate - [int](arguments#int)
`This command is public`

Get the internal resource rate

`This command has no arguments`


---

## \#getMarketValue - [double](arguments#double)
`This command is public`

Get market value of tax record

`This command has no arguments`


---

## \#getMoneyRate - [int](arguments#int)
`This command is public`

Get the money rate

`This command has no arguments`


---

## \#getNation - [DBNation](arguments#DBNation)
`This command is public`

The nation class for this tax record

`This command has no arguments`


---

## \#getNationId - [int](arguments#int)
`This command is public`

Get the nation ID

`This command has no arguments`


---

## \#getNationInfo - [String](arguments#String)
`This command is public`

Get an attribute for the nation of this tax record

**Arguments:**

`<nationFunction>` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`/help find_nation_placeholder`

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

## \#getResourceRate - [int](arguments#int)
`This command is public`

Get the resource rate

`This command has no arguments`


---

## \#getResourceValue - [double](arguments#double)
`This command is public`

Gets the total resource value for a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)
A comma separated list of resources and their amounts

---

## \#getResourcesArray - [double\[\]](arguments#double\[\])
`This command is public`

Get the resources array

`This command has no arguments`


---

## \#getResourcesJson - [String](arguments#String)
`This command is public`

Get the resources json

`This command has no arguments`


---

## \#getResourcesMap - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Get the resources map

`This command has no arguments`


---

## \#getTaxId - [int](arguments#int)
`This command is public`

Get the tax ID

`This command has no arguments`


---

## \#getTurnsOld - [long](arguments#long)
`This command is public`

The number of turns ago this tax deposit was made

`This command has no arguments`


---