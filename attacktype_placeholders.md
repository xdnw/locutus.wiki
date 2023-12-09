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

## \#isVictory - [boolean](arguments#boolean)
`This command is public`

If this attack type is a victory

`This command has no arguments`


---