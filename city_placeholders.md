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


## \#getAgeDays - [int](arguments#int)
`This command is public`

Get city age in days

`This command has no arguments`


---

## \#getAgeMillis - [long](arguments#long)
`This command is public`

Get city age in milliseconds

`This command has no arguments`


---

## \#getBuilding - [int](arguments#int)
`This command is public`

Get building amount

**Arguments:**

`<building>` - [Building](arguments#building)
A city building type

---

## \#getBuildingCost - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Get the resource cost of buildings in the city

`This command has no arguments`


---

## \#getBuildingMarketCost - [double](arguments#double)
`This command is public`

Get the market cost of buildings in the city

`This command has no arguments`


---

## \#getCommerce - [int](arguments#int)
`This command is public`

Get city commerce

`This command has no arguments`


---

## \#getCreatedMillis - [long](arguments#long)
`This command is public`

Get city created date

`This command has no arguments`


---

## \#getCrime - [double](arguments#double)
`This command is public`

Get the crime in the city

`This command has no arguments`


---

## \#getDisease - [double](arguments#double)
`This command is public`

Get the disease in the city

`This command has no arguments`


---

## \#getFreeInfra - [double](arguments#double)
`This command is public`

Get the number of free infrastructure points in the city

`This command has no arguments`


---

## \#getFreeSlots - [int](arguments#int)
`This command is public`

Get the number of free building slots in the city

`This command has no arguments`


---

## \#getId - [int](arguments#int)
`This command is public`

Get city ID

`This command has no arguments`


---

## \#getInfra - [double](arguments#double)
`This command is public`

Get city infrastructure

`This command has no arguments`


---

## \#getLand - [double](arguments#double)
`This command is public`

Get city land

`This command has no arguments`


---

## \#getMMR - [String](arguments#String)
`This command is public`

Get city mmr

`This command has no arguments`


---

## \#getNation - [DBNation](arguments#DBNation)
`This command is public`

Get nation of this city

`This command has no arguments`


---

## \#getNationId - [int](arguments#int)
`This command is public`

Get nation id of this city

`This command has no arguments`


---

## \#getNukeTurn - [int](arguments#int)
`This command is public`

Get the turns since last nuked, or 0

`This command has no arguments`


---

## \#getNukeTurnEpoch - [int](arguments#int)
`This command is public`

The turns since epoch this city was last nuked, or 0

`This command has no arguments`


---

## \#getNumBuildings - [int](arguments#int)
`This command is public`

Number of buildings in this city

`This command has no arguments`


---

## \#getPollution - [int](arguments#int)
`This command is public`

Get city pollution

`This command has no arguments`


---

## \#getPopulation - [int](arguments#int)
`This command is public`

Get the population of the city

`This command has no arguments`


---

## \#getPowered - [Boolean](arguments#Boolean)
`This command is public`

Is city powered

`This command has no arguments`


---

## \#getPoweredInfra - [int](arguments#int)
`This command is public`

Get the amount of infrastructure powered by buildings

`This command has no arguments`


---

## \#getRequiredInfra - [int](arguments#int)
`This command is public`

Get the required infrastructure level for the number of buildings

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

## \#getRevenue - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Get the profit of the city

`This command has no arguments`


---

## \#getRevenueValue - [double](arguments#double)
`This command is public`

Get the monetary value of the cities income

`This command has no arguments`


---

## \#getUrl - [String](arguments#String)
`This command is public`

Url of this city

`This command has no arguments`


---