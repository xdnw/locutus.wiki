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

### iattack Selectors
- `ATTACK_ID`: Attack ID
Example: `123456`
- `WAR_ID`: War ID
Example: `12345`
- `NATION`: Nation name, id, leader, url, user id or mention (see nation type)
Example: `Borg`
- `ALLIANCE`: Alliance id, name, url or mention (see alliance type)
Example: `AA:Rose`
- `*`: All wars


### Sheet Columns
A google sheet url with one of the following columns is accepted: `id`, `war_id`, `nation`, `leader`, `alliance`

---

# Placeholders

---


## \#getAllianceIdLooted - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAttConsumptionValue - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAttLootValue - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAttLossValue - [double](arguments#double)
`This command is public`

`No description provided`

**Arguments:**

`<war>` - [DBWar](arguments#dbwar)
A war id or url

---

## \#getAttUnitLossValue - [double](arguments#double)
`This command is public`

`No description provided`

**Arguments:**

`<war>` - [DBWar](arguments#dbwar)
A war id or url

---

## \#getAttUnitLosses - [int](arguments#int)
`This command is public`

`No description provided`

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name

---

## \#getAtt_gas_used - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAtt_mun_used - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAttack_type - [AttackType](arguments#AttackType)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAttacker_id - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAttcas1 - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAttcas2 - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getCity_id - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getCity_infra_before - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDate - [long](arguments#long)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDefConsumptionValue - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDefLootValue - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDefLossValue - [double](arguments#double)
`This command is public`

`No description provided`

**Arguments:**

`<war>` - [DBWar](arguments#dbwar)
A war id or url

---

## \#getDefUnitLossValue - [double](arguments#double)
`This command is public`

`No description provided`

**Arguments:**

`<war>` - [DBWar](arguments#dbwar)
A war id or url

---

## \#getDefUnitLosses - [int](arguments#int)
`This command is public`

`No description provided`

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name

---

## \#getDef_gas_used - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDef_mun_used - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDefcas1 - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDefcas2 - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDefcas3 - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDefender_id - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getId - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getImprovements_destroyed - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getInfra_destroyed - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getInfra_destroyed_percent - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getInfra_destroyed_value - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getLootPercent - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getMoney_looted - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getResistance - [int](arguments#int)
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

## \#getSuccess - [SuccessType](arguments#SuccessType)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getVictor - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getWar - [DBWar](arguments#DBWar)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getWar_attack_id - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getWar_id - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#isAttackerIdGreater - [boolean](arguments#boolean)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#toUrl - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---