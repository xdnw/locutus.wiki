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

### attacktype Selectors
- `ATTACKTYPE`: One of the entity values
Example: `GROUND`, `VICTORY`, `FORTIFY`, `A_LOOT`, `AIRSTRIKE_INFRA`, `AIRSTRIKE_SOLDIER`, `AIRSTRIKE_TANK`, `AIRSTRIKE_MONEY`, `AIRSTRIKE_SHIP`, `AIRSTRIKE_AIRCRAFT`, `NAVAL`, `PEACE`, `MISSILE`, `NUKE`, `NAVAL_INFRA`, `NAVAL_AIR`, `NAVAL_GROUND`


### Sheet Columns
A google sheet url with one of the following columns is accepted: `attack_type`

---

# Placeholders

---


## \#canDamage - [boolean](arguments#boolean)
`This command is public`

If this attack is one that can damage the enemy

`This command has no arguments`


---

## \#getAttackerAvgCasualties - [int](arguments#int)
`This command is public`

Get the average unit casualties for the attacker.

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name
`<attacker>` - [DBNation](arguments#dbnation)
nation id, name or url
`<defender>` - [DBNation](arguments#dbnation)
`[victory=IMMENSE_TRIUMPH]` - [SuccessType](arguments#successtype)
The success type of an attack
`[warType=raid]` - [WarType](arguments#wartype)
A war declaration type
`[defAirControl=false]` - [boolean](arguments#boolean)
`[attAirControl=false]` - [boolean](arguments#boolean)
`[defFortified=false]` - [boolean](arguments#boolean)
`[equipAttackerSoldiers=true]` - [boolean](arguments#boolean)
`[equipDefenderSoldiers=true]` - [boolean](arguments#boolean)
`[attGroundControl=false]` - [boolean](arguments#boolean)

---

## \#getAttackerMaxCasualties - [int](arguments#int)
`This command is public`

Get the maximum unit casualties for the attacker.

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name
`<attacker>` - [DBNation](arguments#dbnation)
nation id, name or url
`<defender>` - [DBNation](arguments#dbnation)
`[victory=IMMENSE_TRIUMPH]` - [SuccessType](arguments#successtype)
The success type of an attack
`[warType=raid]` - [WarType](arguments#wartype)
A war declaration type
`[defAirControl=false]` - [boolean](arguments#boolean)
`[attAirControl=false]` - [boolean](arguments#boolean)
`[defFortified=false]` - [boolean](arguments#boolean)
`[equipAttackerSoldiers=true]` - [boolean](arguments#boolean)
`[equipDefenderSoldiers=true]` - [boolean](arguments#boolean)
`[attGroundControl=false]` - [boolean](arguments#boolean)

---

## \#getAttackerMinCasualties - [int](arguments#int)
`This command is public`

Get the minimum unit casualties for the attacker.

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name
`<attacker>` - [DBNation](arguments#dbnation)
nation id, name or url
`<defender>` - [DBNation](arguments#dbnation)
`[victory=IMMENSE_TRIUMPH]` - [SuccessType](arguments#successtype)
The success type of an attack
`[warType=raid]` - [WarType](arguments#wartype)
A war declaration type
`[defAirControl=false]` - [boolean](arguments#boolean)
`[attAirControl=false]` - [boolean](arguments#boolean)
`[defFortified=false]` - [boolean](arguments#boolean)
`[equipAttackerSoldiers=true]` - [boolean](arguments#boolean)
`[equipDefenderSoldiers=true]` - [boolean](arguments#boolean)
`[attGroundControl=false]` - [boolean](arguments#boolean)

---

## \#getDefenderAvgCasualties - [int](arguments#int)
`This command is public`

Get the average unit casualties for the defender.

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name
`<attacker>` - [DBNation](arguments#dbnation)
nation id, name or url
`<defender>` - [DBNation](arguments#dbnation)
`[victory=IMMENSE_TRIUMPH]` - [SuccessType](arguments#successtype)
The success type of an attack
`[warType=raid]` - [WarType](arguments#wartype)
A war declaration type
`[defAirControl=false]` - [boolean](arguments#boolean)
`[attAirControl=false]` - [boolean](arguments#boolean)
`[defFortified=false]` - [boolean](arguments#boolean)
`[equipAttackerSoldiers=true]` - [boolean](arguments#boolean)
`[equipDefenderSoldiers=true]` - [boolean](arguments#boolean)
`[attGroundControl=false]` - [boolean](arguments#boolean)

---

## \#getDefenderMaxCasualties - [int](arguments#int)
`This command is public`

Get the maximum unit casualties for the defender.

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name
`<attacker>` - [DBNation](arguments#dbnation)
nation id, name or url
`<defender>` - [DBNation](arguments#dbnation)
`[victory=IMMENSE_TRIUMPH]` - [SuccessType](arguments#successtype)
The success type of an attack
`[warType=raid]` - [WarType](arguments#wartype)
A war declaration type
`[defAirControl=false]` - [boolean](arguments#boolean)
`[attAirControl=false]` - [boolean](arguments#boolean)
`[defFortified=false]` - [boolean](arguments#boolean)
`[equipAttackerSoldiers=true]` - [boolean](arguments#boolean)
`[equipDefenderSoldiers=true]` - [boolean](arguments#boolean)
`[attGroundControl=false]` - [boolean](arguments#boolean)

---

## \#getDefenderMinCasualties - [int](arguments#int)
`This command is public`

Get the minimum unit casualties for the defender.

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name
`<attacker>` - [DBNation](arguments#dbnation)
nation id, name or url
`<defender>` - [DBNation](arguments#dbnation)
`[victory=IMMENSE_TRIUMPH]` - [SuccessType](arguments#successtype)
The success type of an attack
`[warType=raid]` - [WarType](arguments#wartype)
A war declaration type
`[defAirControl=false]` - [boolean](arguments#boolean)
`[attAirControl=false]` - [boolean](arguments#boolean)
`[defFortified=false]` - [boolean](arguments#boolean)
`[equipAttackerSoldiers=true]` - [boolean](arguments#boolean)
`[equipDefenderSoldiers=true]` - [boolean](arguments#boolean)
`[attGroundControl=false]` - [boolean](arguments#boolean)

---

## \#getMapUsed - [int](arguments#int)
`This command is public`

The Military Action Points (MAP) used for this attack type

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

The name of this attack type

`This command has no arguments`


---

## \#getResistance - [int](arguments#int)
`This command is public`

Resistance points dealt for an attack with the given success types

**Arguments:**

`<success>` - [SuccessType](arguments#successtype)
The success type of an attack

---

## \#getResistanceIT - [int](arguments#int)
`This command is public`

Resistance points dealt for a successful attack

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

## \#getUnitType - [MilitaryUnit](arguments#MilitaryUnit)
`This command is public`

Get the unit type at the given index

**Arguments:**

`<index>` - [int](arguments#int)
A whole number

---

## \#isVictory - [boolean](arguments#boolean)
`This command is public`

If this attack type is a victory

`This command has no arguments`


---