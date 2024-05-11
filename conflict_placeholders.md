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


## \#getActiveWars - [int](arguments#int)
`This command is public`

The number of active wars in the conflict

`This command has no arguments`


---

## \#getAllianceList - [AllianceList](arguments#AllianceList)
`This command is public`

The alliance list for ALL participants

`This command has no arguments`


---

## \#getCasusBelli - [String](arguments#String)
`This command is public`

The casus belli of the conflict

`This command has no arguments`


---

## \#getCategory - [ConflictCategory](arguments#ConflictCategory)
`This command is public`

The conflict category

`This command has no arguments`


---

## \#getCol1List - [AllianceList](arguments#AllianceList)
`This command is public`

The alliance list of for the first coalition

`This command has no arguments`


---

## \#getCol2List - [AllianceList](arguments#AllianceList)
`This command is public`

The alliance list of for the second coalition

`This command has no arguments`


---

## \#getDamageConverted - [double](arguments#double)
`This command is public`

The current damage dealt between the conflict's participants, using market prices

**Arguments:**

`<isPrimary>` - [boolean](arguments#boolean)

---

## \#getEndMS - [long](arguments#long)
`This command is public`

The end turn of the conflict in milliseconds since unix epoch

`This command has no arguments`


---

## \#getEndTurn - [long](arguments#long)
`This command is public`

The turn the conflict ends
Measured in 2h turns from unix epoch
If the conflict is ongoing, this will be Long.MAX_VALUE

`This command has no arguments`


---

## \#getGuild - [GuildDB](arguments#GuildDB)
`This command is public`

The discord guild that created this conflict (or null)

`This command has no arguments`


---

## \#getGuildId - [long](arguments#long)
`This command is public`

The id of the discord guild that created this conflict

`This command has no arguments`


---

## \#getId - [int](arguments#int)
`This command is public`

The id of the conflict in the database and website url

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

The name of the conflict

`This command has no arguments`


---

## \#getOrdinal - [int](arguments#int)
`This command is public`

The ordinal of the conflict (load order)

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

## \#getSide - [int](arguments#int)
`This command is public`

A number representing the side an alliance is on in the conflict
0 = No side, 1 = Primary/Coalition 1, 2 = Secondary/Coalition 2

**Arguments:**

`<alliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url

---

## \#getStartMS - [long](arguments#long)
`This command is public`

The start turn of the conflict in milliseconds since unix epoch

`This command has no arguments`


---

## \#getStartTurn - [long](arguments#long)
`This command is public`

The turn the conflict started
Measured in 2h turns from unix epoch

`This command has no arguments`


---

## \#getStatusDesc - [String](arguments#String)
`This command is public`

The status of the conflict

`This command has no arguments`


---

## \#getTotalWars - [int](arguments#int)
`This command is public`

The number of total wars in the conflict

`This command has no arguments`


---

## \#getUrl - [String](arguments#String)
`This command is public`

The url of this conflict (if pushed live)

`This command has no arguments`


---

## \#getWiki - [String](arguments#String)
`This command is public`

The wiki link for this conflict (or null)

`This command has no arguments`


---

## \#isDirty - [boolean](arguments#boolean)
`This command is public`

If the conflict has been updated since the last push

`This command has no arguments`


---

## \#isParticipant - [boolean](arguments#boolean)
`This command is public`

If an alliance is a participant in the conflict

**Arguments:**

`<alliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url

---