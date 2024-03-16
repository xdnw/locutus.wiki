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


## \#getAgeMs - [long](arguments#long)
`This command is public`

Get user age in milliseconds

`This command has no arguments`


---

## \#getAvatarUrl - [String](arguments#String)
`This command is public`

Get user avatar url

`This command has no arguments`


---

## \#getColor - [int](arguments#int)
`This command is public`

Get user color

`This command has no arguments`


---

## \#getColorRaw - [int](arguments#int)
`This command is public`

Get user color raw

`This command has no arguments`


---

## \#getCreatedMs - [long](arguments#long)
`This command is public`

Get user date ceated in milliseconds

`This command has no arguments`


---

## \#getEffectiveAvatarUrl - [String](arguments#String)
`This command is public`

Get user effective avatar url

`This command has no arguments`


---

## \#getEffectiveName - [String](arguments#String)
`This command is public`

Get user effective name

`This command has no arguments`


---

## \#getMention - [String](arguments#String)
`This command is public`

Get user mention

`This command has no arguments`


---

## \#getNation - [DBNation](arguments#DBNation)
`This command is public`

Nation class corresponding to this user
If no nation is found, returns null

`This command has no arguments`


---

## \#getNickname - [String](arguments#String)
`This command is public`

Get user nickname

`This command has no arguments`


---

## \#getOnlineStatus - [OnlineStatus](arguments#OnlineStatus)
`This command is public`

Get user online status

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

## \#getServerAgeMs - [long](arguments#long)
`This command is public`

Get time since user join in milliseconds

`This command has no arguments`


---

## \#getTimeJoinedMs - [long](arguments#long)
`This command is public`

Get user time joined in milliseconds

`This command has no arguments`


---

## \#getUrl - [String](arguments#String)
`This command is public`

Get user url

`This command has no arguments`


---

## \#getUserId - [long](arguments#long)
`This command is public`

Discord user id

`This command has no arguments`


---

## \#getUserName - [String](arguments#String)
`This command is public`

Discord user name

`This command has no arguments`


---

## \#hasAccess - [boolean](arguments#boolean)
`This command is public`

If this member has access to a channel

**Arguments:**

`<channel>` - [TextChannel](arguments#textchannel)

> A discord guild channel name or mention


---

## \#hasAllRoles - [boolean](arguments#boolean)
`This command is public`

If this member has all roles

**Arguments:**

`<roles>` - [Set&lt;Role&gt;](arguments#setrole)

> A comma separated list of discord role names or mentions


---

## \#hasAnyRoles - [boolean](arguments#boolean)
`This command is public`

If this member has any roles

**Arguments:**

`<roles>` - [Set&lt;Role&gt;](arguments#setrole)

> A comma separated list of discord role names or mentions


---

## \#hasPermission - [boolean](arguments#boolean)
`This command is public`

If this member has a permission

**Arguments:**

`<permission>` - [Permission](arguments#permission)

> A discord role permission


---

## \#hasPermissionChannel - [boolean](arguments#boolean)
`This command is public`

If this member has a permission in a channel

**Arguments:**

`<channel>` - [TextChannel](arguments#textchannel)

> A discord guild channel name or mention

`<permission>` - [Permission](arguments#permission)

> A discord role permission


---

## \#hasRole - [boolean](arguments#boolean)
`This command is public`

If this member has a role

**Arguments:**

`<role>` - [Role](arguments#role)

> A discord role name or mention


---

## \#matches - [boolean](arguments#boolean)
`This command is public`

Matches a nation filter
If no nation is found, returns false

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---