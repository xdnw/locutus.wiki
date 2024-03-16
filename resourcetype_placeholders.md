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


## \#canProduceInAny - [boolean](arguments#boolean)
`This command is public`

If this resource is on the given continent

**Arguments:**

`<continents>` - [Set&lt;Continent&gt;](arguments#setcontinent)

> A comma separated list of continents, or `*`


---

## \#getBaseInput - [int](arguments#int)
`This command is public`

The base input for this resource (if manufactured)

`This command has no arguments`


---

## \#getBoostFactor - [double](arguments#double)
`This command is public`

The project boost factor for this resource's production (if any)

`This command has no arguments`


---

## \#getBuilding - [Building](arguments#Building)
`This command is public`

The building corresponding to this resource (if any)

`This command has no arguments`


---

## \#getCap - [int](arguments#int)
`This command is public`

The building cap for this resource's production

`This command has no arguments`


---

## \#getContinents - [Set\<Continent\>](arguments#Set\<Continent\>)
`This command is public`

Continents of this resource (if any)

`This command has no arguments`


---

## \#getGraphId - [int](arguments#int)
`This command is public`

The id of this resource on the graph

`This command has no arguments`


---

## \#getInputList - [List\<ResourceType\>](arguments#List\<ResourceType\>)
`This command is public`

The input resources for this resource (if manufactured)

`This command has no arguments`


---

## \#getManufacturingMultiplier - [double](arguments#double)
`This command is public`

The input output ratio for this resource (if manufactured)

`This command has no arguments`


---

## \#getMarketValue - [double](arguments#double)
`This command is public`

The market value of this resource (weekly average)

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

The name of this resource

`This command has no arguments`


---

## \#getPollution - [int](arguments#int)
`This command is public`

The pollution modifier for this resource's production

`This command has no arguments`


---

## \#getProduction - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

The total production of resources for nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)

> A comma separated list of nations, alliances and filters

`<includeNegatives>` - [boolean](arguments#boolean)


---

## \#getProject - [Project](arguments#Project)
`This command is public`

The project required to boost this resource's production (if any)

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

## \#getUpkeep - [int](arguments#int)
`This command is public`

The upkeep modifier for this resource's production

`This command has no arguments`


---

## \#hasBuilding - [boolean](arguments#boolean)
`This command is public`

If this resource has a corresponding building

`This command has no arguments`


---

## \#isManufactured - [boolean](arguments#boolean)
`This command is public`

If this is a manufactured resource

`This command has no arguments`


---

## \#isRaw - [boolean](arguments#boolean)
`This command is public`

If this is a raw resource

`This command has no arguments`


---