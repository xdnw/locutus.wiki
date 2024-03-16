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

> Military unit name

`<attacker>` - [DBNation](arguments#dbnation)

> nation id, name or url

`<defender>` - [DBNation](arguments#dbnation)

`[victory=IMMENSE_TRIUMPH]` - [SuccessType](arguments#successtype)

> The success type of an attack

`[warType=raid]` - [WarType](arguments#wartype)

> A war declaration type

`[defAirControl=false]` - [boolean](arguments#boolean)

`[attAirControl=false]` - [boolean](arguments#boolean)

`[defFortified=false]` - [boolean](arguments#boolean)

`[equipAttackerSoldiers=true]` - [boolean](arguments#boolean)

`[equipDefenderSoldiers=true]` - [boolean](arguments#boolean)


---

## \#getAttackerMaxCasualties - [int](arguments#int)
`This command is public`

Get the maximum unit casualties for the attacker.

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)

> Military unit name

`<attacker>` - [DBNation](arguments#dbnation)

> nation id, name or url

`<defender>` - [DBNation](arguments#dbnation)

`[victory=IMMENSE_TRIUMPH]` - [SuccessType](arguments#successtype)

> The success type of an attack

`[warType=raid]` - [WarType](arguments#wartype)

> A war declaration type

`[defAirControl=false]` - [boolean](arguments#boolean)

`[attAirControl=false]` - [boolean](arguments#boolean)

`[defFortified=false]` - [boolean](arguments#boolean)

`[equipAttackerSoldiers=true]` - [boolean](arguments#boolean)

`[equipDefenderSoldiers=true]` - [boolean](arguments#boolean)


---

## \#getAttackerMinCasualties - [int](arguments#int)
`This command is public`

Get the minimum unit casualties for the attacker.

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)

> Military unit name

`<attacker>` - [DBNation](arguments#dbnation)

> nation id, name or url

`<defender>` - [DBNation](arguments#dbnation)

`[victory=IMMENSE_TRIUMPH]` - [SuccessType](arguments#successtype)

> The success type of an attack

`[warType=raid]` - [WarType](arguments#wartype)

> A war declaration type

`[defAirControl=false]` - [boolean](arguments#boolean)

`[attAirControl=false]` - [boolean](arguments#boolean)

`[defFortified=false]` - [boolean](arguments#boolean)

`[equipAttackerSoldiers=true]` - [boolean](arguments#boolean)

`[equipDefenderSoldiers=true]` - [boolean](arguments#boolean)


---

## \#getDefenderAvgCasualties - [int](arguments#int)
`This command is public`

Get the average unit casualties for the defender.

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)

> Military unit name

`<attacker>` - [DBNation](arguments#dbnation)

> nation id, name or url

`<defender>` - [DBNation](arguments#dbnation)

`[victory=IMMENSE_TRIUMPH]` - [SuccessType](arguments#successtype)

> The success type of an attack

`[warType=raid]` - [WarType](arguments#wartype)

> A war declaration type

`[defAirControl=false]` - [boolean](arguments#boolean)

`[attAirControl=false]` - [boolean](arguments#boolean)

`[defFortified=false]` - [boolean](arguments#boolean)

`[equipAttackerSoldiers=true]` - [boolean](arguments#boolean)

`[equipDefenderSoldiers=true]` - [boolean](arguments#boolean)


---

## \#getDefenderMaxCasualties - [int](arguments#int)
`This command is public`

Get the maximum unit casualties for the defender.

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)

> Military unit name

`<attacker>` - [DBNation](arguments#dbnation)

> nation id, name or url

`<defender>` - [DBNation](arguments#dbnation)

`[victory=IMMENSE_TRIUMPH]` - [SuccessType](arguments#successtype)

> The success type of an attack

`[warType=raid]` - [WarType](arguments#wartype)

> A war declaration type

`[defAirControl=false]` - [boolean](arguments#boolean)

`[attAirControl=false]` - [boolean](arguments#boolean)

`[defFortified=false]` - [boolean](arguments#boolean)

`[equipAttackerSoldiers=true]` - [boolean](arguments#boolean)

`[equipDefenderSoldiers=true]` - [boolean](arguments#boolean)


---

## \#getDefenderMinCasualties - [int](arguments#int)
`This command is public`

Get the minimum unit casualties for the defender.

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)

> Military unit name

`<attacker>` - [DBNation](arguments#dbnation)

> nation id, name or url

`<defender>` - [DBNation](arguments#dbnation)

`[victory=IMMENSE_TRIUMPH]` - [SuccessType](arguments#successtype)

> The success type of an attack

`[warType=raid]` - [WarType](arguments#wartype)

> A war declaration type

`[defAirControl=false]` - [boolean](arguments#boolean)

`[attAirControl=false]` - [boolean](arguments#boolean)

`[defFortified=false]` - [boolean](arguments#boolean)

`[equipAttackerSoldiers=true]` - [boolean](arguments#boolean)

`[equipDefenderSoldiers=true]` - [boolean](arguments#boolean)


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

> The success type of an attack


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

## \#getUnitType - [MilitaryUnit](arguments#MilitaryUnit)
`This command is public`

Get the unit type at the given index

**Arguments:**

`<index>` - [int](arguments#int)

> A whole number


---

## \#isVictory - [boolean](arguments#boolean)
`This command is public`

If this attack type is a victory

`This command has no arguments`


---