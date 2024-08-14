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

### building Selectors
- `BUILDING`: One of the entity values
Example: `impCoalpower`, `impOilpower`, `impNuclearpower`, `impWindpower`, `impCoalmine`, `impOilwell`, `impBauxitemine`, `impIronmine`, `impLeadmine`, `impUramine`, `impFarm`, `impGasrefinery`, `impSteelmill`, `impAluminumrefinery`, `impMunitionsfactory`, `impSubway`, `impMall`, `impStadium`, `impBank`, `impSupermarket`, `impPolicestation`, `impHospital`, `impRecyclingcenter`, `impBarracks`, `impFactory`, `impHangars`, `impDrydock`


### Sheet Columns
A google sheet url with one of the following columns is accepted: `building`

---

# Placeholders

---


## \#canBuild - [boolean](arguments#boolean)
`This command is public`

If this building can be built in a specific continent

**Arguments:**

`<continent>` - [Continent](arguments#continent)
Continent name

---

## \#cost - [double](arguments#double)
`This command is public`

Get the cost of this building for a specific resource

**Arguments:**

`<type>` - [ResourceType](arguments#resourcetype)
The name of a resource

---

## \#countCanBuild - [int](arguments#int)
`This command is public`

Get the number of nations that can build this building

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## \#getAverage - [int](arguments#int)
`This command is public`

Get the average number of this building across the specified nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## \#getBaseProduction - [int](arguments#int)
`This command is public`

The base production of this building
Only applies to resource buildings, else 0

`This command has no arguments`


---

## \#getCap - [int](arguments#int)
`This command is public`

Get max number of this building that can be built (per city)

**Arguments:**

`[hasProject]` - [Predicate&lt;Project&gt;](arguments#predicateproject)
A project

---

## \#getCommerce - [int](arguments#int)
`This command is public`

Get the commerce from this building
Only applies to commerce buildings, else 0

`This command has no arguments`


---

## \#getContinents - [Set\<Continent\>](arguments#Set\<Continent\>)
`This command is public`

Get the continents this building can be built on

`This command has no arguments`


---

## \#getCostMap - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Get the resource costs of this building

`This command has no arguments`


---

## \#getInfraBase - [int](arguments#int)
`This command is public`

The base infrastructure powered
Only applies to power buildings, else 0

`This command has no arguments`


---

## \#getInfraMax - [int](arguments#int)
`This command is public`

The max infrastructure powered
Only applies to power buildings, else 0

`This command has no arguments`


---

## \#getMarketCost - [double](arguments#double)
`This command is public`

Get the market cost of this building

`This command has no arguments`


---

## \#getMilitaryUnit - [MilitaryUnit](arguments#MilitaryUnit)
`This command is public`

Get the military unit this building produces
Only applies to military buildings, else null

`This command has no arguments`


---

## \#getNMarketCost - [double](arguments#double)
`This command is public`

Get the market cost of N of this building

**Arguments:**

`<num>` - [double](arguments#double)
A decimal number

---

## \#getPollution - [int](arguments#int)
`This command is public`

Get the pollution created by this building

**Arguments:**

`[hasProject]` - [Predicate&lt;Project&gt;](arguments#predicateproject)
A project

---

## \#getPowerResource - [ResourceType](arguments#ResourceType)
`This command is public`

The resource consumed by this building for generating power
Only applies to power buildings, else null

`This command has no arguments`


---

## \#getPowerResourceConsumed - [double](arguments#double)
`This command is public`

The amount of the resource consumed by this building for generating power
Only applies to power buildings, else 0

**Arguments:**

`<infra>` - [int](arguments#int)
A whole number

---

## \#getRequiredCitizens - [double](arguments#double)
`This command is public`

Get the number of citizens required to produce a military unit
Only applies to military buildings, else 0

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

## \#getResourceProduced - [ResourceType](arguments#ResourceType)
`This command is public`

The resource produced by this building
Only applies to resource buildings, else null

`This command has no arguments`


---

## \#getResourceTypesConsumed - [List\<ResourceType\>](arguments#List\<ResourceType\>)
`This command is public`

The resources consumed by this building
Only applies to resource buildings, else empty list

`This command has no arguments`


---

## \#getResourceValue - [double](arguments#double)
`This command is public`

Gets the total resource value for a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)
A comma separated list of resources and their amounts

---

## \#getTotal - [int](arguments#int)
`This command is public`

Get the total number of this building across the specified nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## \#getType - [BuildingType](arguments#BuildingType)
`This command is public`

The building type (power, raw, manufacturing, civil, commerce, military)

`This command has no arguments`


---

## \#getUnitCap - [int](arguments#int)
`This command is public`

Get the maximum units that this building can hold
Only applies to military buildings, else 0

`This command has no arguments`


---

## \#getUnitDailyBuy - [int](arguments#int)
`This command is public`

Get the number of units that this building can produce per day
Only applies to military buildings, else 0

`This command has no arguments`


---

## \#getUpkeep - [double](arguments#double)
`This command is public`

Get the upkeep of this building for a specific resource

**Arguments:**

`<type>` - [ResourceType](arguments#resourcetype)
The name of a resource
`[hasProject]` - [Predicate&lt;Project&gt;](arguments#predicateproject)
A project

---

## \#getUpkeepMap - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Get the upkeep resources of this building

**Arguments:**

`[hasProject]` - [Predicate&lt;Project&gt;](arguments#predicateproject)
A project

---

## \#name - [String](arguments#String)
`This command is public`

Get the name of this building

`This command has no arguments`


---

## \#nameSnakeCase - [String](arguments#String)
`This command is public`

Get the name of this building in snake case

`This command has no arguments`


---

## \#ordinal - [int](arguments#int)
`This command is public`

Get the numeric id of this building

`This command has no arguments`


---