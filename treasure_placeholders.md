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


## \#getBonus - [int](arguments#int)
`This command is public`

Revenue bonus of this treasure (1% = 1)

`This command has no arguments`


---

## \#getColor - [NationColor](arguments#NationColor)
`This command is public`

Color of this treasure (if any)

`This command has no arguments`


---

## \#getContinent - [Continent](arguments#Continent)
`This command is public`

Continent of this treasure (if any)

`This command has no arguments`


---

## \#getDaysRemaining - [long](arguments#long)
`This command is public`

Days remaining until this treasure respawns

`This command has no arguments`


---

## \#getId - [int](arguments#int)
`This command is public`

ID of this treasure

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

Name of this treasure

`This command has no arguments`


---

## \#getNation - [DBNation](arguments#DBNation)
`This command is public`

The nation holding this treasure

`This command has no arguments`


---

## \#getNation_id - [int](arguments#int)
`This command is public`

Id of nation holding this treasure

`This command has no arguments`


---

## \#getNationsInRange - [Set\<DBNation\>](arguments#Set\<DBNation\>)
`This command is public`

Get the nations that are in range of this treasure

**Arguments:**

`<maxNationScore>` - [double](arguments#double)
A decimal number

---

## \#getNumNationsInRange - [int](arguments#int)
`This command is public`

Get the number of nations that are in range of this treasure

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

## \#getSpawnDate - [long](arguments#long)
`This command is public`

Date this treasure spawned (epoch milliseconds)

`This command has no arguments`


---

## \#getTimeUntilNextSpawn - [long](arguments#long)
`This command is public`

Time in milliseconds until this treasure respawns

`This command has no arguments`


---